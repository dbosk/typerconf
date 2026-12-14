define find_tests
find ../src -name '*.nw' | xargs grep -Ho '<<test \[\[[^]]*\.py\]\]>>' | \
	sed -En 's/^(.*):<<test \[\[(.*)\]\]>>$$/test_\2:\1/p' | sort -u
endef

define def_target
$(shell echo $1 | cut -d: -f1): $(shell echo $1 | cut -d: -f2)
	notangle ${NOTANGLEFLAGS.py} -R"test [[$$(patsubst test_%,%,$$@)]]" $$^ > $$@
endef

TESTS=	$(shell ${find_tests})

.PHONY: all
all: $(foreach files,${TESTS},$(shell echo ${files} | cut -d: -f1))

$(foreach files,${TESTS},$(eval $(call def_target, ${files})))

.PHONY: test
test: all
	poetry run pytest ${PYTEST_FLAGS}

.PHONY: clean
clean:
	${RM} $(foreach files,${TESTS},$(shell echo ${files} | cut -d: -f1))
	${RM} -Rf __pycache__
	${RM} test_*.py

.PHONY: distclean
distclean:



INCLUDE_MAKEFILES=../makefiles
include ${INCLUDE_MAKEFILES}/noweb.mk
