## Build the driver, libraries and tools
 * Clone git repository with `git clone https://github.com/dokan-dev/dokany.git`
 * Download [Visual Studio 2015](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx) with [SDK 10](https://msdn.microsoft.com/en-us/library/bb166441.aspx) & [WDK 10](https://msdn.microsoft.com/en-us/windows/hardware/dn913721.aspx) then install both, Visual Studio first.
 * Navigate to *dokany* folder and open *dokan.sln* solution file with Visual Studio.
 * If using VS Professional, on VS menu select *BUILD => Batch Build...* then check all Win32/x64 Release configuration and click on *Generate*. Otherwise you can also build all platform by running *build.bat*.
 * All drivers, libraries and tools will be compiled. You can [install them](Installation#manual-installation).

## Build the installer
 * Download and install [NSIS 3.x](http://nsis.sourceforge.net/Download) (Nullsoft Scriptable Install System)
 * Navigate to *dokany\dokan_install* folder and right click on *install.nsi*, then select **Compile NSIS Script**.
 * Install file will be generated to *DokanInstall_x.x.x.exe*.

## Signing
Signing of user mode files is optional and can be done by any code-signing certificate. It is still recommended as few antivirus programs and company security policies will not allow unsigned file deployment.

Signing of kernel mode files (.sys driver files) became mandatory on recent Windows systems and must be done by a kernel code-signing certificate. On development machine, you can disable this driver signing verification by following [this procedure](https://msdn.microsoft.com/en-us/library/windows/hardware/ff547565(v=vs.85).aspx).

If you don't want to purchase a kernel code-signing certificate, you can [download](https://github.com/dokan-dev/dokany/releases) and use released signed binaries version of Dokan.