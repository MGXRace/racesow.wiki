# Release

> zlib> nmake /f win32/Makefile.msc LOC="-DASMV -DASMINF -MT" OBJA="inffas32.obj match686.obj"

> libcurl> nmake /f Makefile.vc9 ZLIB_PATH=../../zlib CFLAGSLIB="/DHTTP_ONLY /DCURL_DISABLE_NTLM" RTLIBCFG=static CFG=release-zlib

# Debug

> zlib> nmake /f win32/Makefile.msc LOC="-DASMV -DASMINF -MT" OBJA="inffas32.obj match686.obj"

> libcurl> nmake /f Makefile.vc9 ZLIB_PATH=../../zlib CFLAGSLIB="/DHTTP_ONLY /DCURL_DISABLE_NTLM" RTLIBCFG=static CFG=debug-zlib