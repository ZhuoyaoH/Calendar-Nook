# 隐私说明 · Privacy
2026-12-12 · Calendar Nook 0.6.0

## 中文

- 「仅月历」不需要日历或提醒事项权限。要显示日程，macOS 会分别询问是否授予完整访问权限。应用只读取事件、未完成提醒、所属日历和清单等信息，不会新建、修改或完成事项。卡片勾选控制显示范围，不会改变系统授权范围。
- 应用不要求注册，不包含广告、统计或上传服务。日程和提醒只在运行期间处理，不写入应用设置。系统账户原有的同步方式不变。桌面卡片可能被旁人或屏幕共享看到。
- 设置、来源标识和选中的图片副本保存在本机的 `~/Library/Application Support/QiriCalendar/`。自定义宠物会保存名称和透明 PNG，背景照片保存为缩小的 JPEG。原图不变。应用不调用在线 AI。使用内置宠物无需上传照片。
- 登录启动默认为关闭，由 macOS 管理。可在「系统设置 → 通用 → 登录项与扩展」管理，在「隐私与安全性」撤回日历或提醒事项权限。
- 如要彻底清除本地状态，请退出应用，移除登录项，在 Finder 按 Shift + Command + G 前往上述路径，确认后移除该应用的数据文件夹。此操作会删除卡片设置和图片副本，不会删除原始照片、系统日历或提醒事项。

## English

- Month only needs no Calendar or Reminders access. To show schedules, macOS asks for full access to each service separately. Calendar Nook reads events, incomplete reminders, calendars and lists. It never creates, edits or completes entries. Card filters control display and do not limit system permissions.
- No account, ads, analytics or upload service is included. Events and reminder contents are processed in memory and are not written to settings. Your existing macOS account sync is unchanged. Desktop cards may be visible to people nearby or during screen sharing.
- Settings, source IDs and local copies of images live in `~/Library/Application Support/QiriCalendar/`. Custom pets use a name and transparent PNG. Backgrounds use a resized JPEG. Originals stay untouched. No online AI service is used.
- Open at Login is off by default. Manage it in System Settings → General → Login Items & Extensions. Revoke calendar or reminder access in Privacy & Security.
- To clear app data, quit the app, remove the login item and use Shift + Command + G in Finder to locate the folder above. Removing that folder deletes settings and image copies, leaving original photos, system calendars and reminders intact.
