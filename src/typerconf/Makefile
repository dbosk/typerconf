MODULES+=	__init__.py

.PHONY: all
all: ${MODULES}

__init__.py: init.nw
	${NOTANGLE.py}


.PHONY: clean
clean:
	${RM} -R ${MODULES} __pycache__
	${RM} *.tex


INCLUDE_MAKEFILES=../../makefiles
include ${INCLUDE_MAKEFILES}/noweb.mk
