The configuration is a JSON structure. We'll use the following for the
coming examples. []{#ConfigStructure label="ConfigStructure"}

``` JSON
{
  "courses": {
    "datintro22": {
      "timesheet": {
        "url": "https://sheets.google..."
      },
      "schedule": {
        "url": "https://timeedit.net/..."
      }
    }
  }
}
```

The format is actually irrelevant to anyone outside of this library,
since it will never be accessed directly anyway. But it will be used to
illustrate the examples.

We can access values by dot-separated addresses. For instance, we can
use `courses.datintro22.schedule.url` to access the TimeEdit URL of the
datintro22 course.

Let's have a look at some usage examples.

### A command-line application

Say we have the program `nytid` that wants to use this config module and
subcommand. We want the CLI command to have the following form when used
with `nytid`.

``` bash
  nytid config courses.datintro22.schedule.url --set https://timeedit.net/...
```

will set the configuration value at the path, whereas

``` bash
  nytid config courses.datintro22.schedule.url
```

will return it. The values given to `--set` are stored as strings; more
than one value (`-s a -s b`) makes a list. To remove the entry, use
`--unset` (`-u`):

``` bash
  nytid config courses.datintro22.schedule.url --unset
```

Up to version 2 an empty string removed the entry; now `-s ""` stores
the empty string. Removing an entry also removes the objects that it
leaves empty along its path, so no `"schedule": {}` is left behind. The
command refuses `--unset` without a path, since that would remove the
whole configuration, and together with `--set`. It refuses `--set`
without a path too, and a path with an empty part, such as `tui.keys.`.
A key that doesn't exist gives a one-line error and exit status 1. A
command line that the command refuses, such as options that exclude each
other or a value that a declared setting does not accept, is a usage
error with exit status 2, as Typer and `argparse` give for their own.

We can do this with both `typer` (and `click`) and `argparse`. With
`typer`:

``` python
import typer
import typerconf as config

cli = typer.Typer()
config.add_config_cmd(cli)
```

With `argparse`:

``` python
import argparse
import typerconf as config
import sys

cli = argparse.ArgumentParser()
subparsers = cli.add_subparsers(dest="subcommand")
config.add_config_cmd(subparsers)

args = cli.parse_args()
if args.subcommand == "config":
  args.func(args)
```

Internally, `nytid`'s different parts can access the config through the
following API.

``` python
import typerconf as config

url = config.get("courses.datintro22.schedule.url")
```

### Where the config file is

By default the config file is `config.json` in the application's config
directory, as `platformdirs` gives it for the program name, for instance
`~/.config/nytid/config.json`{.bash} on Linux. The file is resolved each
time it is read or written, from the first of these that is set:

1.  the file the program gave to `config.set_conf_file`{.python};

2.  the file named by the environment variable `TYPERCONF_FILE`{.bash};

3.  `config.json` in the directory for the program name, or the name the
    program gave to `config.set_app_name`{.python}.

``` python
import typerconf as config

config.set_app_name("nytid")            # not the name of a wrapper script
if args.config_file:                    # the user chose a file
  config.set_conf_file(args.config_file)
```

A program with its own environment variable for the file gives
`set_conf_file`{.python} a function, which is asked each time and
returns `None`{.python} when the user chose nothing:

``` python
config.set_conf_file(lambda: os.environ.get("NYTID_HOME") and
                     os.path.join(os.environ["NYTID_HOME"], "config.json"))
```

Call `set_conf_file`{.python} only for a file the user chose explicitly,
never with a default of the program's own: it wins over the environment
variable, as a command-line option conventionally does, so a default
would stop the environment variable from working. The environment
variable is meant for whoever runs the program, notably a test suite,
which should never touch the user's real file:

``` python
@pytest.fixture(autouse=True)
def isolated_config(tmp_path, monkeypatch):
  monkeypatch.setenv("TYPERCONF_FILE", str(tmp_path / "config.json"))
```

A test run by `pytest` that would still write a file in the user's
config directory gets a `RuntimeError` instead.

An empty or blank file is an empty config; a file that is not JSON,
holds JSON that is not an object, or nests deeper than a hundred levels,
is an error that names the file.

The file is written atomically, so a failed write leaves the old file
intact. A new file is readable only by its owner; an existing one keeps
its mode, and its group when the writer is a member of it, so a file
that a group shares stays shared, unless a secret is written to it
without a keyring, which makes it the owner's alone. Writing back takes
a lock and first merges in what other programs have written, so values
set by two programs at once are both kept (a key that one program
removes can, however, come back from the other's copy). The directory of
the file must be writable, since the lock and the temporary file go
there; the lock file, `.config.json.lock` next to `config.json`, stays,
hidden by its dot (a git repository needs `.*.lock` in its
`.gitignore`), and it may be written by those who may write the file
when the lock is made; after `chmod` on the file, change or remove the
lock too.

### Choosing the config file on the command line

A program can have several config files, for instance one per project
and a global one, and let the command line of `config` say which one it
means. Then `conf_path` is a function that returns the file, and its
parameters, declared as for any `typer` command, become arguments and
options of the `config` command:

``` python
def conf_for(
    project: Annotated[str, typer.Argument(autocompletion=project_names)],
    use_global: Annotated[bool, typer.Option("--global/--local")] = False):
  if use_global:
    return GLOBAL_FILE
  if project not in project_names():
    raise ValueError(f"no such project: {project}")
  return project_dir(project) / "config.json"

config.add_config_cmd(cli, conf_for)
```

``` bash
  prog config web url --set https://...
  prog config web --global editor
```

The arguments come before the path, and completing the path offers what
is in the chosen file. The function is called when the command runs, and
also when the shell completes a path, so it should be quick and print
nothing. It should raise `ValueError` for a file that the user cannot
mean, whose message the command shows, since a file that doesn't exist
is an empty config, which `--set` creates. If it returns
`None`{.python}, the command uses the default file.

With a parameter `ctx: typer.Context`{.python}, the function can use the
options of the program, such as a `--profile` given before `config`, as
`ctx.parent.params["profile"]`{.python}. The values there are as `typer`
parsed them, before the last conversions, so an `Enum` may be its
string. Don't use `ctx.obj`: it is not set when the shell completes,
since the program's callback doesn't run then.

The function cannot have an argument that can be left out, because of a
default or an environment variable, or that takes any number of words,
since it would take the word meant for the path, nor a parameter or an
option that the command already has, such as `path` or `-s`. Both are
errors when the command is added. With `argparse`, the function cannot
have any parameters.

### Declaring settings {#DeclaringSettings}

The `config` command shows what the file holds. To tell users which
settings the program reads, what they mean and where their values come
from, declare each setting once, next to the code that reads it:

``` python
import typerconf as config

MAX_READ = config.setting(
  "max_read", env="SCHOLAR_MAX_READ", type=int,
  default=lambda: 200_000,
  help="characters of a paper a model may read in a turn")
PROXY = config.setting(
  "proxy", env=["SCHOLAR_PROXY", "HTTPS_PROXY"], validate=check_proxy,
  redact=hide_password, help="proxy for every request")
KEYS = config.setting_family(
  "tui.keys", type=key_list, names=binding_ids, validate=check_keys,
  defaults=default_keys, member_help=binding_meanings,
  help="keys of the text interface")

max_read = MAX_READ.get()        # SCHOLAR_MAX_READ, else the file, else 200000
value, source = PROXY.get_with_source()
```

The type is one of `str` (the default), `int`, `float` and `bool` (which
accepts `on`/`off`, `yes`/`no`, `true`/`false` and `1`/`0`), or a
function of the program's, such as `key_list` above, which gets the
value as the source holds it, text or a JSON value, and returns the
value to use, which JSON must be able to store. The function must accept
the values it returns, since the file holds them and they are read
through it again; it may return `None` to say that a value, a blank one
say, is no value, and then the next source is asked. A default can be a
function, which is called only when no other source has a value, and so
can a help text. With several environment variables, the first that is
set wins. A family's `defaults` and `member_help` map its members to
their defaults and meanings, as mappings or functions that return them,
and `KEYS.members()` gives the members the program knows of and those
the file holds. `validate` raises `ValueError` for a value it refuses;
for a family it gets the member's name and the config too. A value that
cannot be used raises `config.SettingError`, whose message names the
setting and where the value came from, and so does a default file that
cannot be read, whose message names the file; a program that would
rather warn and go on reads `PROXY.get_or_default()`, which logs the
error once and gives the default.

An option given once for the whole program, which code deep down reads
through the setting, overrides it until it is cleared:

``` python
@cli.callback()
def main(proxy: Annotated[Optional[str], typer.Option()] = None):
  try:
    PROXY.override(proxy, "--proxy")    # None clears the override
  except config.SettingError as err:
    raise typer.BadParameter(str(err))
```

Then `PROXY.get_with_source()` gives the value and the source `--proxy`.

Settings declared in modules that the program imports only when needed
are still listed and checked if the program names the modules:
`config.declared_in("scholar.snowball")` imports them when the settings
are first listed or searched, and leaves out a module whose own
dependency is missing, an optional package say. A module that is slow to
import can come with the names it declares, a family's prefix ending in
a dot:

``` python
config.declared_in("scholar.llmtools", names=["max_read"])
config.declared_in("scholar.tui", names=["tui.keys."])
```

Then completion and the refusals know the names without importing it,
looking up a setting imports only its module, and only a full listing
imports them all. Importing such a module checks that it declares what
it names, and nothing else, so the program's tests catch a list that has
drifted.

A program that renames its settings, as when a command is renamed, says
so, and the old names keep applying until they are set again:

``` python
config.renamed("todo.ls", "todo.list")  # and everything under it
```

A setting reads its new name, else its old one; setting or removing the
new name removes the old entry, and setting an old name is refused.

The `config` command then lists the declared settings:

``` text
$ scholar config --settings
Configuration file: /home/user/.config/scholar/config.json
max_read = 300000 (from max_read in /home/user/.config/scholar/config.json)
    characters of a paper a model may read in a turn
proxy is not set (SCHOLAR_PROXY or HTTPS_PROXY, or proxy in the file)
    proxy for every request
tui.keys.<...>: keys of the text interface
tui.keys.keep = s (default)
    keep the paper
tui.keys.quit = x (from tui.keys.quit in /home/user/.config/scholar/config.json)
    leave the text interface
```

`scholar config tui.keys --settings` lists only the settings at or under
`tui.keys`. Printing a declared setting that the file lacks still fails
with status 1, since the file has no value, but says what the setting
reads instead:

``` text
$ scholar config tui.keys.keep
config: tui.keys.keep is not set in the file; tui.keys.keep = s (default)
$ scholar config proxy
config: proxy is not set (SCHOLAR_PROXY or HTTPS_PROXY, or proxy in the file)
```

A path with declared settings under it and nothing stored there points
to `config PATH --settings`; a path that declares nothing, or an old
name of a renamed setting, is "no such key". Completing a path offers
the declared settings with what they mean, which shells such as `zsh`
show next to them; a family is offered as its prefix, `tui.keys.`, and
its members once the prefix is typed.

A setting whose values the program knows can complete them after `-s`,
as in `config cursor.shape -s b` and a TAB:

``` python
FONT = config.setting("font", complete=installed_fonts,
                      help="the font of the terminal")
SHAPE = config.setting("cursor.shape", complete=lambda typed: [
  "block", "ibeam", "underline"])
```

The function gets what the user has typed of the value and returns the
values to offer, each a string or a tuple of a value and what it means;
only those that start with the typed text are offered, so a short list
can be returned whole. A family's function completes all its members. A
function that fails offers nothing, so test it in the program's tests; a
list given instead of a function is refused when the setting is
declared. In bash, a value with spaces, quotes or other characters of
the shell is completed with them escaped,
`Bitstream\ Vera\ Sans\ Mono\ 10`. When several values share a prefix
with such a character in it, start with a quote, `-s "Bit`: bash then
completes them step by step and closes the quote, while after an escaped
character it completes no further. The same goes for a value with `:` or
`=`, `Mono:size=10`, where bash breaks its words. When nothing is
offered, bash completes a file name instead.

A value set with `--set` for a declared setting is converted and checked
before anything is written, and stored as its type:
`config max_read -s 5` stores the number 5. Paths that are not declared
still store strings. With `config.add_config_cmd(cli, strict=True)`, the
command also refuses to set a path that is not declared, and suggests
the closest declared names; leave it off when the config also holds
values the program does not read. A change to a member of a family that
makes another member unusable, by a check that compares them, is made
with a warning that names that member. A program can also keep
credentials out of the file: after `config.protect_credentials()`, a
path that no setting declares and whose name looks like a credential
(`scopus.api_key`, `token`, `dbpassword`, but not `monkey`) is refused
by `--set`, with advice to use the environment, and hidden when the
config is shown, as is a list that holds such a name. Its arguments give
the program's own refusal, hidden text and rule. A password or token
that the program needs is better declared as a secret:

``` python
PASSWORD = config.setting("credentials.password", env="KTH_PASSWD",
                          secret=True, help="KTH password")
```

Then `config credentials.password -s ...` (or `PASSWORD.set(...)`)
stores the value in the user's keyring, with the application's name (see
`config.set_app_name`{.python} above) as the service and the path as the
user name, and only a mark in the file. The listings show that it is in
the keyring, never the value, and `--unset`, of the secret or of a path
above it, removes both. A value that is not text is kept in the keyring
as its JSON. Reading goes the environment variable, the keyring, then a
plain value an earlier version left in the file, which `--settings`
points out, then the default. A mark counts only at its own secret's
path and under the application's own name, so a copied or edited file
cannot make the program read or delete another entry; a program that
changes its name has its users set their secrets again. This needs the
extra `typerconf[keyring]`. Without it, without a keyring backend, or
with a disabled keyring, the value is stored in the file, which only the
user can read, with a warning that tells how to remove it from there
and, if the setting has an environment variable, recommends that
instead. A keyring that refuses the secret, a locked one say, is an
error. A family can be secret too,
`setting_family("tokens", secret=True)`.

The command uses the settings declared when it runs, so modules can
declare theirs after the command is added; `settings=` gives it a
registry of its own (`config.Settings()`). The settings read the default
config file (see above), so a program whose settings are in another file
chooses it with `config.set_conf_file`: the `conf_path` of
`add_config_cmd`, a function too, changes only the file of the command.

A command-line option can fall back to a setting, so its help text,
environment variable and default are written once. With `typer`, the
function gets the final value and needs no default of its own:

``` python
@cli.command()
def ask(max_read: Annotated[int, typer.Option(**MAX_READ.opt_kwargs())]):
  ...
```

A value in the file or the variable that the setting cannot use is a
usage error of that option (exit status 2). A default file that cannot
be read is not the option's fault: the command prints the file's error
and exits with status 1, and a program that reads settings itself can
tell it apart, as `config.ConfigFileError`, a kind of
`config.SettingError`.

With `argparse`, the option's value is `None` when it is not given, and
`resolve` looks up the rest:

``` python
parser.add_argument("--max-read", **MAX_READ.opt_kwargs(config.ARGPARSE))
args = parser.parse_args()
max_read = MAX_READ.resolve(args.max_read)
```

### Without the CLI {#ConfigUsage}

We can also use it without the CLI and application features. Then it's
the `typerconf.Config` class that is of interest.

Let's assume that we have the structure from above
([\[ConfigStructure\]](#ConfigStructure){reference-type="ref+label"
reference="ConfigStructure"}) in the file `~/.config/app.config`{.bash}.
Python does not expand the `~`, so we do. Consider the following code.

```python mathescape=""
defaults = {
  "courses": {
    "datintro22": {
      "root": "/afs/kth.se/..."
    }
  }
}

conf_file = os.path.expanduser("~/.config/app.config")
conf = Config(json_data=defaults, conf_file=conf_file)

print(f"datintro22 root directory = {conf.get('courses.datintro22.root')}")
print(f"datintro22 schedule = {conf.get('courses.datintro22.schedule')}")
```

When we construct `conf`{.python} above, we merge the default config
with the values set in the config file that was loaded.

We note that the construction of `conf`{.python} above, can be replaced
by the equivalent

```python linenos="false"
conf = Config(defaults)
conf.read_config(conf_file, writeback=True)
```

The meaning of `writeback`{.python} is that whenever we change the
config, it will automatically be written back to the file from which it
was read. Writeback is enabled by default when supplying the file to the
constructor. It's disabled by default for the method
`conf.read_config`{.python}, but we can turn it on by passing the
`writeback=True`{.python}.

We can change the config by using the `conf.set`{.python} method.

```python startFrom="14"
conf.set("courses.datintro22.root", "/home/dbosk/...")
```

That would change the root that we got from the default config. Since we
enabled writeback above, this would automatically update the config file
with the new values.
