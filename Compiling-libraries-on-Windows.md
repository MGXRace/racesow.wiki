# Release

> zlib> nmake /f win32/Makefile.msc LOC="-DASMV -DASMINF -MT" OBJA="inffas32.obj match686.obj"

> libcurl> nmake /f Makefile.vc9 ZLIB_PATH=../../zlib CFLAGSLIB="/DCURL_STATICLIB /DCURL_DISABLE_LDAP /DCURL_DISABLE_TELNET /DCURL_DISABLE_TFTP /DCURL_DISABLE_CRYPTO_AUTH" RTLIBCFG=static CFG=release-zlib