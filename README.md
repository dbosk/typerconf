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
the empty string. The command refuses `--unset` without a path, since
that would remove the whole configuration, and together with `--set`. A
key that doesn't exist gives a one-line error and exit status 1.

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

The file is written atomically and readable only by its owner, so a
failed write leaves the old file intact. Writing back takes a lock and
first merges in what other programs have written, so values set by two
programs at once are both kept (a key that one program removes can,
however, come back from the other's copy). The directory of the file
must be writable, since the lock and the temporary file go there.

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
