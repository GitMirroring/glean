# glean --- fast learning tool.         -*- coding: utf-8 -*-
#
# Copyright © 2014 Alex Sassmannshausen <alex.sassmannshausen@gmail.com>
#
# This file is part of Glean.
#
# This program is free software: you can redistribute it and/or modify it
# under the terms of the GNU Affero General Public License as published by
# the Free Software Foundation, either version 3 of the License, or (at your
# option) any later version.
#
# This program is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or
# FITNESS FOR A PARTICULAR PURPOSE.  See the GNU Affero General Public
# License for more details.
#
# You should have received a copy of the GNU Affero General Public License
# along with this program.  If not, see <http://www.gnu.org/licenses/>.

bin_SCRIPTS = scripts/glean

# Handle substitution of fully-expanded Autoconf variables.
do_subst = $(SED)					\
  -e 's,[@]GUILE[@],$(GUILE),g'				\
  -e 's,[@]guilemoduledir[@],$(guilemoduledir),g'	\
  -e 's,[@]guileobjectdir[@],$(guileobjectdir),g'	\
  -e 's,[@]localedir[@],$(localedir),g'

nodist_noinst_SCRIPTS = pre-inst-env

GOBJECTS = $(SOURCES:%.scm=%.go)

moddir=$(prefix)/share/guile/site/$(GUILE_EFFECTIVE_VERSION)
godir=$(libdir)/guile/$(GUILE_EFFECTIVE_VERSION)/site-ccache
ccachedir=$(libdir)/guile/$(GUILE_EFFECTIVE_VERSION)/site-ccache

nobase_mod_DATA = $(SOURCES) $(NOCOMP_SOURCES)
nobase_go_DATA = $(GOBJECTS)

# Make sure source files are installed first, so that the mtime of
# installed compiled files is greater than that of installed source
# files.  See
# <http://lists.gnu.org/archive/html/guile-devel/2010-07/msg00125.html>
# for details.
guile_install_go_files = install-nobase_goDATA
$(guile_install_go_files): install-nobase_modDATA

EXTRA_DIST = $(SOURCES) $(NOCOMP_SOURCES)
GUILE_WARNINGS = -Wunbound-variable -Warity-mismatch -Wformat
SUFFIXES = .scm .go
.scm.go:
	$(AM_V_GEN)$(top_builddir)/pre-inst-env $(GUILE_TOOLS) compile $(GUILE_WARNINGS) -o "$@" "$<"

# rely on artanis
# glean/client/components/web/bootstrap.scm
# glean/client/components/web/web-client-core.scm

SOURCES = glean/client/components/repl-client-core.scm \
          glean/client/monadic-min.scm \
          glean/client/boot.scm \
          glean/common/utils.scm \
          glean/common/monads.scm \
          glean/common/lounge-requests.scm \
          glean/common/library-requests.scm \
          glean/common/hash.scm \
          glean/common/config-utils.scm \
          glean/common/comtools.scm \
          glean/common/components.scm \
          glean/common/base32.scm \
          glean/common/base-server.scm \
          glean/common/base-requests.scm \
          glean/librarian/catalogues.scm \
          glean/librarian/boot.scm \
          glean/library/sets.scm \
          glean/library/set-tools.scm \
          glean/library/set-operations.scm \
          glean/library/server.scm \
          glean/library/library-store.scm \
          glean/library/lexp.scm \
          glean/library/core-templates.scm \
          glean/library/boot.scm \
          glean/lounge/server.scm \
          glean/lounge/scorecards.scm \
          glean/lounge/profiles.scm \
          glean/lounge/lounge-store.scm \
          glean/lounge/lounge-filesystem.scm \
          glean/lounge/boot.scm \
          glean/maker/source.scm \
          glean/maker/engrave.scm \
          glean/maker/boot.scm \
          glean/config.scm \
          glean/boot.scm

TESTS = tests/test-data-root/test-discipline/discipline.scm \
        tests/test-data-root/test-discipline/ancestry.scm \
        tests/utils.scm \
        tests/test-utils.scm \
        tests/sets.scm \
        tests/set-tools.scm \
        tests/set-operations.scm \
        tests/server.scm \
        tests/server-responses.scm \
        tests/scorecards.scm \
        tests/quickcheck-defs.scm \
        tests/monads.scm \
        tests/monadic-min.scm \
        tests/lounge-store.scm \
        tests/lounge-server.scm \
        tests/library-store.scm \
        tests/library-server.scm \
        tests/lexp.scm \
        tests/hash.scm \
        tests/comtools-online.scm \
        tests/comtools-offline.scm \
        tests/clients-min.scm \
        tests/catalogues.scm \
        tests/base32.scm

TEST_EXTENSIONS = .scm

AM_TESTS_ENVIRONMENT = abs_top_srcdir="$(abs_top_srcdir)"

AM_SCM_LOG_FLAGS = --no-auto-compile -L "$(top_srcdir)"
SCM_LOG_COMPILER = $(top_builddir)/test-env $(GUILE)

EXTRA_DIST += \
  artanis \
  www \
  HACKING \
  ROADMAP \
  TODO \
  .dir-locals.el \
  disciplines \
  quickcheck/quickcheck.scm \
  tests/quickcheck-defs.scm \
  tests/test-utils.scm \
  build-aux/config.rpath \
  install-aux/glean.scm \
  Makefile.am \
  configure.ac \
  $(TESTS)

SUBDIRS = po

include doc.am

ACLOCAL_AMFLAGS = -I m4

AM_DISTCHECK_DVI_TARGET = info # Disable DVI as part of distcheck

clean-go:
	-$(RM) $(GOBJECTS)
.PHONY: clean-go

CLEANFILES =					\
  $(GOBJECTS)					\
  $(TESTS:tests/%.scm=%.log)
