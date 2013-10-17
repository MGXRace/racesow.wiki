# Release

> zlib> nmake /f win32/Makefile.msc LOC="-DASMV -DASMINF -MT" OBJA="inffas32.obj match686.obj"

> libcurl> nmake /f Makefile.vc9 ZLIB_PATH=../../zlib CFLAGSLIB="/DHTTP_ONLY /DCURL_DISABLE_NTLM /DUSE_IPV6" RTLIBCFG=static CFG=release-zlib

> libpng> nmake /f scripts/Makefile.vcwin32 CFLAGS="-nologo -DPNG_NO_MMX_CODE -MT -O2 -W3 -I..\zlib"

# Debug

> zlib> nmake /f win32/Makefile.msc LOC="-DASMV -DASMINF -MTd" OBJA="inffas32.obj match686.obj"

> libcurl> nmake /f Makefile.vc9 ZLIB_PATH=../../zlib CFLAGSLIB="/DHTTP_ONLY /DCURL_DISABLE_NTLM /DUSE_IPV6" RTLIBCFG=static CFG=debug-zlib

> libpng> nmake /f scripts/Makefile.vcwin32 CFLAGS="-nologo -DPNG_NO_MMX_CODE -DDEBUG -MTd -W3 -I..\zlib /Zi"
