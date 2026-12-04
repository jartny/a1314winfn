# WinAppleKey

Apple Magic Keyboard driver for Windows 10.

*Please note that this driver **only** works on **Windows 10** and **only** for the models listed under [Supported Keyboards](#supported-keyboards).*

Features: 
- Swaps the Fn-Ctrl keys to align with standard Windows keyboard layouts (fearture not supported by Apple's Bootcamp driver).
- Maps the missing Windows keys such as the Del, Insert, Print Screen, Pause/Break, etc.

### Supported Keyboards

| Apple model | Model number | Product id | Connection |
| ----------- | ------------ | ---------- | ---------- |
| Magic Keyboard (2015) | A1644 | 0x0267 | Bluetooth and Lightning cable |
| Magic Keyboard 1st generation / Aluminum Wireless Keyboard (2011) | A1314 | 0x0255 (ANSI), 0x0256 (ISO), 0x0257 (JIS) | Bluetooth only, 2x AA batteries |

The **A1314** is a Bluetooth-only keyboard, so it is matched on the Bluetooth (BTHENUM) path and never on the USB path. Its Bluetooth vendor id is published by the keyboard firmware either against the Bluetooth SIG vendor id source (`VID&0001004c`) or the USB-IF one (`VID&000205ac`), so both encodings are listed in the INF.

Both models report the same 9-byte Apple keyboard report (modifier byte, a reserved byte, six key slots and a trailing special-keys byte that carries Eject and Fn), so a single report processor is used for both.

#### Testing status

The A1314 support has **not been verified against physical hardware** by the author. The device matching, the report layout and the buffer framing are derived from the published Apple/Linux HID descriptions of the 2011 Aluminum Wireless Keyboard rather than from a captured A1314. If the driver installs but the keys are not remapped on your A1314, please read [FAQ.5](#5-the-driver-installed-on-my-a1314-but-no-keys-are-remapped-what-should-i-check) and open an issue with your findings.

### Technical Details

WinAppleKey is implemented as a HIDCLASS LowerFilter WDM kernel mode driver. 

![keyboard-driver-stack](keyboard-driver-stack.png)

### Installation

**DISCLAIMER:** This driver is signed with a self-signed (test/development) certificate. For that reason, Windows will not allow the driver installation unless running in **TESTSIGNING** mode. Please be aware that permanently running Windows in **TESTSIGNING** mode leaves your system open to potential security risks. Any consequence because of this is solely your own responsibility. WinAppleKey is ***free software*** that you are willing to build and/or use completely ***at your own risk.*** If your system is running a UEFI BIOS with **Secure Boot** enabled, you will need to disable **Secure Boot** in BIOS first before enabling **TESTSIGNING** mode.

To switch to **TESTSIGNING** mode issue the following command (in an Administrative command prompt) and then reboot your PC: 

``` bcdedit.exe -set TESTSIGNING ON ```

You can now run the *Setup.msi* installer.

To uninstall, run the uninstaller from the ```Control Panel``` ```Programs``` and then manually revert TESTSIGNING mode by issuing the following command (in an Administrative command prompt):

``` bcdedit.exe -set TESTSIGNING OFF ```

### Key Mapppings

**WinAppleKey** creates the following key mappings:

  <table>
    <tr>
      <th>Input Key(s)</th>
      <th>Output Key</th>
    </tr>
    <tr>
      <td><kbd>LCtrl</kbd></td><td><kbd>Fn</kbd></td>
    </tr>
    <tr>
      <td><kbd>Fn</kbd></td><td><kbd>Left Ctrl</kbd></td>
    </tr>
    <tr>
      <td><kbd>⏏︎ Eject</kbd></td><td><kbd>Del</kbd></td>
    </tr>
    <tr>
      <td><kbd>⌘ Cmd</kbd></td><td><kbd>Alt</kbd></td>
    </tr>    
    <tr>
      <td><kbd>⌥ Alt</kbd></td><td><kbd>Cmd</kbd></td>
    </tr>       
    <tr>
      <td><kbd>Fn</kbd>+<kbd>[F1]</kbd>...<kbd>[F12]</kbd></td><td><kbd>[F13]</kbd>...<kbd>[F24]</kbd></td>
    </tr>
    <tr>
      <td><kbd>Fn</kbd>+<kbd>LCtrl</kbd></td><td><kbd>Right Ctrl</kbd></td>
    </tr>
    <tr>
      <td><kbd>Fn</kbd>+<kbd>Return</kbd></td><td><kbd>Insert</kbd></td>
    </tr>
    <tr>
      <td><kbd>Fn</kbd>+<kbd>P</kbd></td><td><kbd>Print Screen</kbd></td>
    </tr>
    <tr>
      <td><kbd>Fn</kbd>+<kbd>S</kbd></td><td><kbd>Scroll Lock</kbd></td>
    </tr>
    <tr>
      <td><kbd>Fn</kbd>+<kbd>B</kbd></td><td><kbd>Pause/Break</kbd></td>
    </tr>
    <tr>
      <td><kbd>Fn</kbd>+<kbd>&uarr;</kbd></td><td><kbd>Page Up</kbd></td>
    </tr>
    <tr>
      <td><kbd>Fn</kbd>+<kbd>&darr;</kbd></td><td><kbd>Page Down</kbd></td>
    </tr>
    <tr>
      <td><kbd>Fn</kbd>+<kbd>&larr;</kbd></td><td><kbd>Home</kbd></td>
    </tr>
    <tr>
      <td><kbd>Fn</kbd>+<kbd>&rarr;</kbd></td><td><kbd>End</kbd></td>
    </tr>
  </table>

**Multimedia Keys:**
The multimedia keys are not directly mapped as they correspond to F19-F24 instead but you can easily use this [AutoHotkey script](MapMultimediaKeys.ahk) for that purpose. Please note that this currently works only over the wired connection.

### Driver Settings

You can use regedit.exe to optionally modify certain driver settings.

To enable/disable the **Alt-Cmd key swapping** edit the DWORD key value: **HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\WinAppleKey\SwapAltCmd**. The default value is 0 (off).

To enable/disable the **Fn-Ctrl key swapping** edit the DWORD key value:
**HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\WinAppleKey\SwapFnCtrl**. The default value is 1 (on).

To override where the 9-byte keyboard report starts inside the transfer buffer edit the DWORD key value:
**HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\WinAppleKey\ReportOffset**. The default value is 0xFFFFFFFF (auto), which handles the known Bluetooth and USB transport framings and ignores transfer buffers of any other size. Set it to the number of bytes to skip if the driver attaches to your keyboard but never remaps anything, i.e. because your model prepends a different amount of framing in front of the report.

After changing any of these values, you will need to disconnect/connect your associated Apple keyboard(s) to trigger a driver reload, or alternatively reboot your machine.

### Build Instructions

To build the driver you will need **Visual Studio 2019** along with an installation of the 
  **Windows 10 Driver Kit (WDK)**. For the installer project, you will additionally need to install the **[WiX toolset](http://wixtoolset.org/)**. 

### Frequently Asked Questions

#### 1. Will you ever release a full version (i.e. not self-signed) of the driver that does not require Windows running in TESTSIGNING mode?
Unfortunately, I can't. This is due to Microsoft's enforced restrictions for Windows drivers. To fully release a device driver for Windows 10 (and later) you need to run a registered company and subsequently purchase a quite expensive driver signing certificate for that company. Both cost time and money. This driver is free and open source and I do not make any money from it - so no.

#### 2. How can I get the multimedia keys to work?

Please take a look at paragraph **Multimedia Keys** above.

#### 3. When running in the default fn-ctrl swap mode, the ctrl-lshift-t combination commonly used to reopen a closed browser tab in Chrome does not work.

This is an issue of the Apple keyboard hardware rather than the driver. You can use the ctrl-rshift-t combination instead.

#### 4. I am trying to enable Test Signing mode but I get this error: ```The value is protected by Secure Boot policy and cannot be modified or deleted```.

You must disable Windows **Secure Boot**, please read the *Disclaimer* part.

#### 5. The driver installed on my A1314, but no keys are remapped. What should I check?

First make sure the driver actually attached to your keyboard. Pair the keyboard, open **Device Manager**, expand **Keyboards** (and **Human Interface Devices**), right-click the Apple keyboard, choose **Properties**, open the **Details** tab and select **Hardware Ids**. You should see a hardware id of the form:

```
BTHENUM\{00001124-0000-1000-8000-00805f9b34fb}_VID&000205ac_PID&0255
```

If the product id is not `0255`/`0256`/`0257` (or the vendor id is not `004c`/`05ac`), the INF does not match your keyboard and the driver will not load for it - open an issue with the exact hardware id you see.

If the hardware id *does* match, the report may be framed differently than expected. Install a checked (Debug) build of the driver and watch the `ProcessReportBuffer()` / `ProcessAppleReport()` lines with **DebugView** while typing. If the logged buffer starts with extra bytes in front of the report, set **ReportOffset** to the number of bytes to skip and reconnect the keyboard.









