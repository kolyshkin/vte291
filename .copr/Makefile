# Used by Copr "make_srpm" SCM method; see
# https://docs.pagure.org/copr.copr/user_documentation.html#make-srpm
#
# Expands %autorelease/%autochangelog from git history (rpmautospec),
# adds the .kk release suffix, fetches Source0 and checks it against the
# dist-git "sources" file.
#
# Local use: make -f .copr/Makefile srpm   (result in ./srpm/)

# Not "spec": Copr passes spec=<checkout dir> on the make command line.
specfile := vte291.spec
top := $(abspath $(dir $(lastword $(MAKEFILE_LIST)))..)
outdir ?= $(top)/srpm
work := $(outdir)/work

srpm:
	python3 -c 'from rpmautospec import pkg_history' 2>/dev/null && command -v spectool >/dev/null \
		|| dnf -y install --skip-unavailable python3-rpmautospec rpmdevtools git-core \
			libgit2 'libgit2_1.*[0-9]'
	rm -rf $(work) && mkdir -p $(work)
	cp $(top)/*.patch $(work)/
	cd $(top) && python3 -c 'from rpmautospec.cli import cli; cli()' process-distgit $(specfile) $(work)/$(specfile)
	# Mark the package as patched (N.kk.fcXX). This is done here rather than
	# in the spec so that the Release: line stays identical to Fedora's;
	# otherwise every Fedora Version: bump conflicts with it on merge.
	sed -i 's/^\(Release:[[:space:]]*%autorelease\)[[:space:]]*$$/\1 -e kk/' $(work)/$(specfile)
	grep -q '^Release:[[:space:]]*%autorelease -e kk$$' $(work)/$(specfile)
	spectool -g -C $(work) $(work)/$(specfile)
	cd $(work) && sed 's/^SHA512 (\(.*\)) = \(.*\)/\2  \1/' $(top)/sources | sha512sum -c
	rpmbuild -bs $(work)/$(specfile) \
		--define "_sourcedir $(work)" --define "_srcrpmdir $(outdir)"
	rm -rf $(work)

.PHONY: srpm
