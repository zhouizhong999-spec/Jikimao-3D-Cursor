<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong> · <a href="https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases/download/v0.4.3/Jikimao-0.4.3-windows-x64.zip">Windows x64</a> · <a href="https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases/tag/v0.4.2-mac-preview.42.1">Mac&nbsp;preview</a></p>

<p align="center"><img src="media/cover-en.webp" width="100%" alt="Jikimao, a real-time 3D cursor. Three illustrated looks by JoZzh."></p>

<h1 align="center">Jikimao · Real-time 3D&nbsp;cursor</h1>

<p align="center">Drag a note and she hangs on. Scroll and she rolls.<br>Pause for a moment and she curls up by your pointer.</p>

<p align="center">
  <a href="https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases/download/v0.4.3/Jikimao-0.4.3-windows-x64.zip"><img src="media/download-en.png" width="312" alt="Download Jikimao 0.4.3 for Windows x64 · 17.7 MiB ZIP"></a>
  <a href="https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases/download/v0.4.2-mac-preview.42.1/Jikimao-macOS-universal.zip"><img src="media/mac-preview-en.png" width="312" alt="Download Jikimao 0.4.2 Mac preview · Universal for macOS 14 or later · 13.3 MiB ZIP"></a><br>
  <a href="https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases">All releases</a> · <a href="https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases/download/v0.4.3/SHA256SUMS.txt">Windows SHA-256</a> · <a href="https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases/download/v0.4.2-mac-preview.42.1/SHA256SUMS-macOS.txt">Mac SHA-256</a> · <a href="https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/issues">Issues</a>
</p>

<p align="center"><strong>Mac preview requires macOS 14 or later</strong><br>Untested on Mac hardware. macOS may block this unnotarized build. Updates are manual.<br><a href="https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases/tag/v0.4.2-mac-preview.42.1">Read the Mac preview limitations and setup guide</a></p>

## Get started on Windows

1. Download the [Windows x64 ZIP](https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases/download/v0.4.3/Jikimao-0.4.3-windows-x64.zip) and **extract all three files** into a folder you can write to. No GitHub account required.
2. Run `Jikimao.exe`. The cat appears beside your pointer. Look for the cat icon in the Windows system tray.
3. Right-click the icon and choose **Settings…** (外观与互动设置…). Choose **English** at the bottom. Open **Pointer** to adjust size and distance. Changes save automatically. Press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>J</kbd> to pause or resume.

> For Windows 10 / 11 x64 with the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) and WebGL 2 graphics support.

## Mac preview

**[Download 0.4.2 (build 42.1)](https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases/download/v0.4.2-mac-preview.42.1/Jikimao-macOS-universal.zip)** · macOS 14 or later · Apple silicon and Intel · [Preview notes](https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases/tag/v0.4.2-mac-preview.42.1)

Unzip the original archive in Finder. Move `Jikimao.app` to Applications and open it. Click the cat in the menu bar for settings. Press <kbd>Control</kbd> + <kbd>Option</kbd> + <kbd>Command</kbd> + <kbd>J</kbd> to pause or resume.

- **First launch.** This build was cross-compiled on Windows and has yet to be tested on a Mac. It has only an ad hoc signature, with no Developer ID signature or Apple notarization. If macOS blocks it, keep your security settings in place and wait for a signed release. [Apple’s safety guidance](https://support.apple.com/en-us/102445)
- **Manual updates.** This preview has no live update feed. Download future builds from [Releases](https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases). Windows automatic updates stay on the stable channel.
- **Platform differences.** The system pointer stays visible. Some full-screen apps and protected windows may limit the overlay or input. The Windows game compatibility feature is unavailable on Mac.

## See Jikimao in action on Windows

<p align="center"><img src="media/desktop.gif" width="752" alt="Desktop recording of Jikimao holding on to a moving note and rolling as a web page scrolls"></p>

| Tap and pounce | Try a different look |
| :--- | :--- |
| ![Left and right clicks alternate paws. Pressing both makes Jikimao pounce.](media/paws.gif) | ![Changing eyes, switching from Crayon to Clay, then turning on sound](media/wardrobe.gif) |
| Each mouse button moves a different paw. Press both to pounce. With sound on, middle-click to hear her voice. | Choose **Starry Violet**, **Twin Stars** or **Crimson Plum**. Switch between **3D Crayon** and **3D Clay**. Each look has its own voice. |

| Toss a toy | Study a single frame |
| :--- | :--- |
| ![Jikimao chases a star ball as you drag it in a circle and let go](media/playground.gif) | ![Selecting a run cycle and dragging the stage to see Jikimao from behind](media/animations.gif) |
| Open **Playground** from the tray. Drag the star ball, yarn ball or banana and let go. Press <kbd>Space</kbd> to bring it back. | In **Animations**, choose one of 16 clips. Drag the stage to turn it 360°. Slow the clip to 0.25× or pause and step through it frame by frame. |

## Make room for your work

- **Reading small text?** Turn on **Avoid tooltips** and **Fade on hover**. Jikimao fades after about 0.6 seconds in an app. Keep the pointer still for about 3.5 seconds and she falls asleep. Move it to wake her up.
- **Prefer a familiar pointer?** Choose a dot, the system arrow or no pointer. Adjust opacity under **Pointer**. Use **Interaction** to soften motion, hide the trail or turn off **Scroll to roll**.
- **Try a look first.** In Playground, use <kbd>1</kbd> / <kbd>2</kbd> / <kbd>3</kbd> to switch skins, then choose **Apply to desktop** to keep the one you like. The interface supports English and Simplified Chinese.
- **Need a break?** Pause from the tray, change the shortcut or set Jikimao to start at sign-in under **Interaction**. Optional game compatibility is specific to the Chinese Arknights desktop client. It requests temporary permission and turns off when the game exits.

## Windows updates and common questions

<details>
<summary><strong>How do I move from 0.4.2 on Windows without losing my settings?</strong></summary>

This first upgrade is manual. Quit from the tray, back up the old folder and replace only `Jikimao.exe`, `JikimaoGameInput.exe` and `WebView2Loader.dll` in that folder. Keep `settings.json` and `WebViewData`. A new folder starts with separate preferences.

</details>

<details>
<summary><strong>When does the app update? Can I choose when to restart?</strong></summary>

Starting with 0.4.3, Jikimao checks GitHub for stable releases on launch and every six hours. It downloads updates in the background and verifies the package signature. Choose **Restart and update** or **Later**. Under **Settings → Updates**, you can check manually or switch off automatic checks. The installed version works offline.

<p align="center"><img src="media/updates-en.png" width="300" alt="Updates tab showing the current version, manual check and automatic updates switch"></p>

</details>

<details>
<summary><strong>Which release file should I download?</strong></summary>

Choose [`Jikimao-0.4.3-windows-x64.zip`](https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases/download/v0.4.3/Jikimao-0.4.3-windows-x64.zip). GitHub’s automatic Source code archives contain only documentation and media. The updater uses `latest.json` and `.sig`.

The 0.4.3 executable has no Windows Authenticode signature. Windows may show an unknown publisher warning. Use PowerShell’s `Get-FileHash` to compare the ZIP against [SHA256SUMS.txt](https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/releases/download/v0.4.3/SHA256SUMS.txt). Do not run a mismatched download. Find component licenses in **Settings → Updates → Third-party notices**.

</details>

<details>
<summary><strong>Where is the cat? How do I restore my normal pointer?</strong></summary>

Check the hidden tray icons and make sure Jikimao is running and unpaused. If there is no icon, check that the three files are together in an extracted folder and that WebView2 is installed. Right-click the tray icon and choose **Quit Jikimao** to exit. For help, [open an issue](https://github.com/zhouizhong999-spec/Jikimao-3D-Cursor/issues) with your Windows version, Jikimao version and steps to reproduce. Remove personal information from screenshots.

</details>

---

**Daydream Echo Studio · JoZzh** &nbsp; / &nbsp; Silent clips from the Jikimao product film *指尖有星光*.

This repository distributes the closed-source desktop app, update files and user documentation.
