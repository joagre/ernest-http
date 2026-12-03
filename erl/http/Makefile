# The build of the package's own Erlang, which the top Makefile's make lib
# runs because ERL_DEPS names http: each module under src/ compiled into
# ebin/ by erlc, again only where its source is newer than its .beam.
#
#   make          compiles every src/*.erl into ebin/
#   make clean    removes ebin/

SOURCES = $(wildcard src/*.erl)
BEAMS   = $(patsubst src/%.erl,ebin/%.beam,$(SOURCES))

.PHONY: all clean

all: $(BEAMS)

ebin/%.beam: src/%.erl | ebin
	erlc -o ebin $<

ebin:
	mkdir -p ebin

clean:
	rm -rf ebin
