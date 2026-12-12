# 日历小筑 · Calendar Nook

**[下载 Mac 安装包 · Download for Mac](https://github.com/ZhuoyaoH/Calendar-Nook/releases/download/v0.6.0/Calendar-Nook.dmg)**　·　[版本说明 · Release notes](https://github.com/ZhuoyaoH/Calendar-Nook/releases/tag/v0.6.0)　·　[SHA-256](https://github.com/ZhuoyaoH/Calendar-Nook/releases/download/v0.6.0/SHA256SUMS.txt)

macOS 14+　·　Apple silicon & Intel　·　v0.6.0 Beta　·　14 MB

## 首次安装 · First install

点上方链接下载 **Calendar-Nook.dmg**，无需下载 Source code。双击安装包，把日历小筑拖入「应用程序」。复制完成后推出磁盘映像，从「应用程序」打开。**如果能直接打开，跳过图中第 2、3 步。**

Download **Calendar-Nook.dmg** above and skip the source archives. Open the DMG, drag Calendar Nook to Applications, then eject the disk image. Launch it from Applications. **If it opens normally, skip steps 2 and 3.**

![安装示意图。拖入应用程序。若 Apple 无法验证，点完成。确认来源可信后，在系统设置的隐私与安全性中为日历小筑选择仍要打开。Install in Applications. If Apple cannot verify the app, click Done. Only if trusted, choose Open Anyway in System Settings → Privacy & Security.](Install-guide.png)

> [!IMPORTANT]
> **仅适用于「Apple 无法验证」的提示。** 此免费测试版采用本地临时签名，未经 Apple 公证。确认安装包来自本页、校验值一致且你信任该应用后，再点「完成」→「系统设置」→「隐私与安全性」，向下找到「日历小筑」，点「仍要打开」并确认。若系统提示应用已损坏或含恶意软件，请停止使用。[Apple 安全说明](https://support.apple.com/zh-cn/102445)
>
> **Only for the “Apple could not verify” warning.** This free beta is ad hoc signed and has not been notarized by Apple. Check the download source and SHA-256 above. If you trust the app, click **Done**, go to **System Settings → Privacy & Security**, scroll to **Calendar Nook** and choose **Open Anyway**. Stop if macOS reports damage or malware. [Apple’s guidance](https://support.apple.com/en-us/102445)

<details>
<summary>如何核对安装包？ · How to verify the download</summary>

在「终端」输入 `shasum -a 256`，加一个空格，把下载的 DMG 拖进终端后按回车。将结果与上方 SHA-256 链接里的 64 位校验值逐字比对。不一致时请勿打开。

In Terminal, type `shasum -a 256` followed by a space. Drag the downloaded DMG into Terminal and press Return. Compare the 64 characters with the SHA-256 file linked above. If they differ, do not open the DMG.

</details>

## 本地运行 · Works offline

**无需注册，安装后可离线使用。日历小筑不会上传你的照片、日程或提醒事项。** 只想看日期，首次打开选「显示月历」即可，无需授权。要同时显示日程，点「连接并显示」并按需授权。iCloud、Google 等账户仍按你的系统设置同步，离线时只能看到已同步到 Mac 的内容。[隐私说明](PRIVACY.md)

**No sign-up or internet connection required after installation. Calendar Nook never uploads your photos, events or reminders.** Choose **Show month** to start without granting access. For your schedule, choose **Connect and show** and grant the permissions you need. Services such as iCloud and Google follow your existing sync settings. Offline, you see the data already on your Mac. [Privacy details](PRIVACY.md)

## 桌面预览 · Desktop preview

把日程放在 Mac 桌面上。你可以挑选内容，自选照片做背景，调节透明度和大小，再让喜欢的小猫小狗趴在卡片边缘。

Keep your schedule on your Mac desktop. Choose which calendars to display, use a personal photo as the background, adjust its opacity or size, and place cats or dogs along any edge of the card.

![日历小筑中文界面](中文版预览.png)

[English interface preview](English%20Preview.png) · [仅月历预览 / Month only](仅月历预览.png)

![首次使用 / First launch](首次使用.png)

## 第一次使用 · Getting started

只想看日期？在「内容 → 布局 → 仅月历」中切换。月历会高亮今天，无需授权。每张卡片可以单独选择布局，切回日程时会保留之前的设置。

Choose **Events → Layout → Month only** to see the current month with today highlighted. This layout needs no permissions. Each card has its own layout and keeps your agenda settings when you switch back.

1. 点击「连接日历和提醒事项」，在 macOS 弹窗中分别授权。也可以在「内容」中只连接其中一项。未连接时显示示例数据。  
   Click **Connect Calendar and Reminders** and respond to each macOS permission prompt. You can also connect either service separately under **Events**. Until you connect, the app displays sample data.
2. 在「外观」里分别调整卡片宽度和高度，范围为 60% 至 150%，点回转箭头恢复到 100%。背景、透明度和字号也可以单独调整。在「内容」选择日历和布局。  
   Under **Style**, adjust width and height independently from 60% to 150%. Click the reset arrow to return to 100%. Adjust the background, opacity, and text size independently. Open **Events** to choose calendars and a layout.
3. 在「宠物」里从 20 只猫、18 只狗中挑选，点击加号添加。猫咪里有中华田园猫（狸花）、奶牛猫（话筒斑）、短毛三花和长毛三花。选中一只，在「状态」里切换「醒着」或「睡着」。每只都可以单独换边、拖动、缩放或镜像。  
   In **Pets**, choose from 20 cats and 18 dogs, including a Chinese tabby, a black-and-white cat with a microphone-shaped marking, and both short-haired and long-haired calicos. Click **+** to add a pet. Select it and choose **Awake** or **Asleep** under **State**. Position, resize, or mirror each pet independently.
4. 点击「显示在桌面」。按住桌面卡片中间即可移动，拖动任一角自由调整宽高。按住 Shift 拖角时保持当前比例。卡片大小只影响排版和可见日程数量，文字大小保持不变。轻点卡片可重新打开编辑器，在「外观」里单独调节日程字号，默认 13 pt。  
   Show the card on your desktop. Drag the middle to move the card or a corner to resize freely. Hold Shift while dragging a corner to keep the current proportions. Resizing reflows the layout and changes how many events fit while keeping text size fixed. Click the card to reopen the editor. Adjust **Event text size** under **Style**. The default is 13 pt.
5. 关闭编辑器后，桌面卡片会继续显示。从菜单栏的日历图标可以重新打开编辑器或退出应用。  
   Closing the editor keeps your desktop cards visible. Use the calendar icon in the menu bar to reopen the editor or quit the app.


## 添加自己的宠物 · Add your own pets

打开「宠物」→「添加我的宠物…」，选择一张或多张已抠图的透明 PNG、WebP 或 TIFF。也可以在「宠物」页把文件拖到虚线框或桌面预览区。应用会检查背景透明度、裁去透明留白，并将宠物放到当前卡片上。选中照片后可以换图、换边、调整位置、缩放或镜像。照片保留原姿势，动图和多页图片取第一帧。

In **Pets**, click **Add my pet…** or drop one or more transparent PNG, WebP or TIFF cutouts into the dashed box or the preview. The app checks transparency, trims empty margins and adds the pets to the current card. Select a photo to replace, reposition, resize or mirror it. Imported photos keep their original pose. Animated and multi-page files use the first frame.

图片在 Mac 上处理，应用只保留一份用于显示的透明 PNG 副本。移除宠物不会删除原图。导入不设文件大小或像素上限，实际可读取的尺寸取决于可用内存和系统解码能力。

Photos are processed on your Mac. The app keeps a transparent PNG sized for display. Removing a pet leaves your original file intact. There is no app-imposed file size or resolution limit. Available memory and the system image decoder determine what can be opened.

## 登录启动和更新 · Login and updates

点击 Mac 菜单栏的日历小图标，选择「登录时自动启动」。默认关闭，勾选后下次登录可恢复桌面卡片。如系统要求批准，请在「系统设置 → 通用 → 登录项与扩展」中处理。关闭编辑器会保留卡片，完全退出请使用菜单里的「退出日历小筑」。

更新时先从菜单栏退出，再将新版本拖入「应用程序」替换旧版。设置保存在本机，macOS 可能要求重新授权。只有「应用程序」中的副本需要保留。

Click the calendar icon in the Mac menu bar and choose **Open at Login** to restore your cards when you sign in. It is off by default. Approve it in **System Settings → General → Login Items & Extensions** if prompted. Closing the editor keeps your cards visible. Choose **Quit Calendar Nook** to exit.

To update, quit from the menu bar and replace the app in Applications. Settings stay on your Mac. macOS may request permissions again.

## 使用许可和隐私 · License and privacy

[免费使用许可 / Free use license](LICENSE) · [隐私说明和数据清除 / Privacy and removal](PRIVACY.md)

公开页面提供免费安装包和使用说明。源码、图标和 AI 生成的宠物图未单独开放授权。欢迎分享发布页链接。

This page offers a free download and instructions. The source code, icon and AI-generated pet artwork are not separately licensed for reuse. Feel free to share the release page.
