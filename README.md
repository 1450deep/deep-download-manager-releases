# Deep Download Manager releases

This repository publishes the Windows installers for Deep Download Manager. It holds no source code.

Download the latest installer from [Releases](https://github.com/1450deep/deep-download-manager-releases/releases/latest). Each release includes `SHA256SUMS.txt`; check the installer against it before running it:

```powershell
Get-FileHash .\DeepDownloadManager-<version>-win-x64-setup.exe -Algorithm SHA256
```

Installed copies of Deep Download Manager check this repository from **… > Check for updates…** and verify the same checksum before upgrading.
