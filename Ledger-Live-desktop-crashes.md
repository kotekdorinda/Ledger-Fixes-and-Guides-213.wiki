## Windows users

Affected Windows users should download the [Microsoft Visual C++ redistributable](https://aka.ms/vs/16/release/vc_redist.x64.exe). MacOS and Linux users should update the Ledger Live app. Step-by-step instructions are found below.

<img height="381" width="600" alt="images/360011126800.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_360012598060A?oid=00D06000001SxsQ" />
*This crash screen may be solved by installing the Microsoft Visual C++ redistributable on Windows*



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



####  Windows 7

Please note that Ledger Live is not supported on Windows 7. If the solutions provided below do not solve your problem, we cannot provide any further support unless you try on a supported platform (macOS 10.15 (64-bit), Windows 10 (64-bit) or Linux Ubuntu 20.04).

Ledger Live may crash for some users, showing an error screen at launch. **Do not click the** **Restart** button, as this will cause device connection and synchronization errors.

### Solution

**If you see a red Reset button on the crash screen:** 

1. Close Ledger Live.
2. [Download and install the latest version](https://www.ledger.com/ledger-live) of Ledger Live.
    You can safely ignore the potential antivirus *Trojan* warning. Our app is built with electron-builder 22.4.1, of which a recent *NSIS* version is [falsely detected](https://github.com/electron-userland/electron-builder/issues/4793) by antivirus scanners.

**If you only see one blue button on the crash screen:** 

1. Close Ledger Live.
2. Download the [Microsoft Visual C++ redistributable package](https://aka.ms/vs/16/release/vc_redist.x64.exe).
   Learn more about this on [Microsoft’s website](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads).
3. Open the **vc\_redist.x64.exe** file that you just downloaded**.**
4. The package will install the required components on your computer.
5. You can now use Ledger Live again.

## Linux or macOS

####  macOS 10.13

Ledger Live version 2.33 or higher is not supported on macOS version 10.13. Please note that macOS version 10.13 or below is outdated and no longer supported by Apple. Using outdated macOS versions can lead to potential security risks. We cannot provide any further support unless you update your macOS version to a more recent one.

If you see a crash when starting Ledger Live on macOS or Linux, please install the latest version:

1. You can download from [ledger.com/ledger-live/download](https://ledger.com/ledger-live/download) and optionally verify its signature [here](https://ledger-live-tools.now.sh/lld-signatures).
2. If your password no longer works after the update, please delete the user data folder. The password function is not compatible with the update. Choose your platform below:

### MacOS

1. Copy the following address:`~/Library/Application Support`
2. Open a **Finder** window.
3. On the top menu bar, navigate to **Go > Go to Folder** or press the keyboard shortcut**** ⇧⌘G.
4. Paste the address you copied at step 1 and click on **Go**.
5. Locate the **Ledger Live** folder and delete it (drag to Trash or press ⌘ + delete keys).
6. Start Ledger Live and choose the **Connect a device** option when asked how to set up your device. Then [add your accounts](https://support.ledger.com/article/4404389482641-zd) to restore your portfolio.

### Linux**** 

1. Navigate to the user data folder:`~/.config/Ledger\ Live`
2. Delete all files in the Ledger Live folder.
3. Start Ledger Live and choose the **Connect a device** option when asked how to set up your device. Then [add your accounts](https://support.ledger.com/article/4404389482641-zd) to restore your portfolio.