# Victor apps

Small Windows apps. Download **[VictorInstaller.exe](https://github.com/catalystjezz-commits/victor-apps-/releases/latest/download/VictorInstaller.exe)**, run it, tick the apps you want and click **Install selected**.
Each app is downloaded, checked against its SHA-256 below, and then installs itself for your Windows account (no admin needed,
except VMC, which needs administrator rights to free system memory).

| App | What it does | Status |
|-----|--------------|--------|
| Victor CCP | Cut, copy and paste files in File Explorer: fast, checked, and never loses a file. | Ready |
| Victor Snip | Snip the screen with Ctrl+Shift+S, copy text with Ctrl+Shift+T, mark up, pin and keep a history. | Ready |
| VMC - Victor Memory Cleaner | Frees up memory with one click or by itself. | Ready |
| Victor Binge | | *Pending* |
| Victor Pilot | The downloader. | *Pending* |

**Needs:** Windows 10 or 11 (64-bit). Victor CCP and Victor Snip also need Microsoft's free
[.NET 10 Desktop Runtime](https://aka.ms/dotnet/10.0/windowsdesktop-runtime-win-x64.exe); the installer tells you if it's missing.

**Windows may warn** ("Windows protected your PC") because the apps aren't code-signed. Click *More info* > *Run anyway* if you trust this page.

**Uninstall** any app from Settings > Apps > Installed apps.

**VMC** is based on [WinMemoryCleaner](https://github.com/IgorMundstein/WinMemoryCleaner) by Igor Mundstein and is free software
under the GNU GPL v3.0. Its full source code and licence are attached to each release (VMC-1.3-source.zip, VMC-LICENSE-GPL-3.0.txt).
