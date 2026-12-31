# macOS Essentials

## Table of Contents

1. [Window Management](#window-management)
2. [Display Controls](#display-controls)
3. [Custom](#custom)
   - [Desktop Shortcuts](#desktop-shortcuts)
     - [Setup for a new Mac](#setup-for-a-new-mac)

## Window Management

| App | What it does | Official download |
| --- | --- | --- |
| Rectangle | Snap windows to screen edges or resize them with keyboard shortcuts. | [Download Rectangle](https://rectangleapp.com/) |
| AltTab | Preview and switch between individual windows, including windows of the same app. | [Download AltTab](https://alt-tab.app/) |

## Display Controls

| App | What it does | Official download |
| --- | --- | --- |
| MonitorControl | Adjust brightness and volume on supported external monitors. | [GitHub Releases](https://github.com/MonitorControl/MonitorControl/releases) · Choose the latest `.dmg` file. |
| QuickShade | Dim the screen from the menu bar. | [Mac App Store](https://apps.apple.com/kr/app/quickshade/id931571202) |

## Custom

### Desktop Shortcuts

On a new Mac, use macOS Mission Control to jump directly to five numbered desktops. No extra app is required.

| Shortcut | Mission Control action |
| --- | --- |
| <kbd>Control</kbd> + <kbd>1</kbd> | Switch to Desktop 1 |
| <kbd>Control</kbd> + <kbd>2</kbd> | Switch to Desktop 2 |
| <kbd>Control</kbd> + <kbd>3</kbd> | Switch to Desktop 3 |
| <kbd>Control</kbd> + <kbd>4</kbd> | Switch to Desktop 4 |
| <kbd>Control</kbd> + <kbd>5</kbd> | Switch to Desktop 5 |

#### Setup for a new Mac

1. **Create the desktops first.** On the MacBook display, press **Control + ↑** to open Mission Control. Move the pointer to the top edge and click **+** until Desktop 1 through Desktop 5 exist. On a fresh Mac with one desktop, click four times. Skip any desktops that already exist. Full-screen apps and Split View spaces do not count. Leave extra desktops intact.
2. **Enable the shortcuts.** Open **System Settings → Keyboard → Keyboard Shortcuts → Mission Control**. Expand the **Mission Control** group if collapsed. Check all five “Switch to Desktop” entries in the table. If a key combination differs, double-click the shortcut and press the matching **Control + number** using the top row. Click **Done**.
3. **Verify each destination.** Starting on Desktop 1, press **Control + 5**, then **2**, **4**, **3**, and **1** with Control held for each shortcut. After each jump, open Mission Control and confirm the active desktop number, then press **Esc**. The test should finish on Desktop 1.

**Optional for a fixed order:** In **System Settings → Desktop & Dock → Mission Control**, turn off **Automatically rearrange Spaces based on most recent use** if you want the desktops to stay in the same order.

**Troubleshooting:** If an entry is missing, confirm that the numbered desktop exists, then reopen Keyboard Shortcuts. If a key is already assigned to another action, report the conflict before changing that action.

**For a setup agent:** Preserve unrelated settings. If you cannot control the Mac, walk me through the steps above. Report which shortcuts you verified and which still need testing.

[Apple’s guide to Spaces](https://support.apple.com/guide/mac-help/work-in-multiple-spaces-mh14112/mac) · [Desktop & Dock settings](https://support.apple.com/guide/mac-help/mchlp1119/mac)
