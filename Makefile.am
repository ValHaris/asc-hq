MAINTAINERCLEANFILES	= Makefile.in

SUBDIRS 		= source data doc installer unittester @extradatadir@
EXTRA_DIST 		= asc.kdevelop AUTHORS COPYING ChangeLog INSTALL README TODO asc.lsm bootstrap asc.suse.spec mac_configure
AUTOMAKE_OPTIONS 	= foreign

.PHONY: htmldoc installer tarball pbpinstaller unitguide cvstag SWIG gittag gitpbptag

pkgdata_DATA 		= @PACKAGE@.appdata.xml
pkgdatadir 		= $(datadir)/appdata/


htmldoc:
	cd source && make htmldoc

installer: 
	cd installer && make installer

tarball:
	cd installer && make tarball

pbpinstaller: 
	cd installer && make pbpinstaller 

unitguide:
	cd doc && make unitguide
	
SWIG: 
	cd source/lua && make SWIG	

thoroughcheck:
	cd unittester && ./unittester --valgrind

gittag:
	git tag ASC`scripts/getversion source/strtmesg.cpp | sed s/\\\\./-/g`

gitpbptag:
	git tag -f PBP ASC`scripts/getversion source/strtmesg.cpp | sed s/\\\\./-/g`

dist-hook:
	rm -rf `find $(distdir) -name CVS -o -name "*.ascdat" -o -name asc2_dlg.zip -o -name "*~" -o -name .cvsignore -o -name ".#*"`
	rm -rf `find $(distdir)/data/music -name "*.ogg" `
	chmod ugo-x doc/manpages/*.6 doc/unitguide/output/*.gif doc/unitguide/output/*.html doc/unitguide/output/*.txt

zipwin: 
	scripts/zipwin @inst_win32_build_dir@ @inst_win32_DLL_dir@ `scripts/getversion source/strtmesg.cpp` 
	