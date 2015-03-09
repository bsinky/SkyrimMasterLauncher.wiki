ENBInjector Issues
==================

ENBInjector relies upon an INI file for it's configuration.  This INI file can only be found and used by ENBInjector when it resides in the same directory as the EXE you're using to launch Skyrim - in this case, it must be in the same directory as SkyrimMasterLauncher.exe, or else ENB won't load properly and Skyrim will crash.

The enbinjector.ini is simple enough that SkyrimMasterLauncher could recreate a working copy on the fly, as it just includes the following paths:
- enbseries.dll
- skse_loader.exe
- SkyrimLauncher.exe
- TESV.exe
SkyrimMasterLauncher already gets the path to ENBInjector and Skyrim, adding functionality to recreate enbinjector.ini in the future would be easy enough.

**TL;DR** - For now, put SkyrimMasterLauncher.exe and launcher-config.xml in the same directory as ENBInjector.exe