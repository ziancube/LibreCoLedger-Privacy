# LibreCoLedger 隐私政策 / Privacy Policy

最后更新：2026 年 12 月 29 日 · Last updated: December 29, 2026

LibreCoLedger（以下简称“本 App”）由 Beijing Zian Lifang Information Technology Co,Ltd. 开发。本政策说明本 App 如何处理你的信息。

LibreCoLedger (the "App") is developed by Beijing Zian Lifang Information Technology Co,Ltd. This policy explains how the App handles your information.

## 摘要 / Summary

- 本 App 是本地优先的记账工具，不通过开发者服务器接收或存储你的账本内容。
- 本 App 没有广告、分析或跨 App 追踪 SDK。
- 我们不收集、不出售、不共享你的个人信息。
- 你选择的云存储（GitHub、Gitee、OneDrive 或 WebDAV）由你控制；账本数据在离开设备前会在本机加密。
- The App is a local-first bookkeeping tool. Ledger content is not received or stored on developer-operated servers.
- The App has no advertising, analytics, or cross-app tracking SDKs.
- We do not collect, sell, or share your personal information.
- Cloud storage is chosen by you (GitHub, Gitee, OneDrive, or WebDAV). Ledger data is encrypted on your device before it leaves the device.

## 设备上的数据 / Data stored on your device

- 账本数据、账本配置和 App 设置保存在你设备上的本机存储中。
- 你为 GitHub、Gitee、OneDrive 或 WebDAV 设置的登录令牌、服务器地址和密码保存在设备的系统安全存储（iOS Keychain）中，仅用于连接你选择的存储服务。
- 你可以在 App 中删除本机账本，或删除 App，以删除设备上的相关本地数据。
- Ledger data, ledger configuration, and App settings are stored locally on your device.
- Login tokens, server addresses, and passwords you set for GitHub, Gitee, OneDrive, or WebDAV are stored in the device's secure storage (iOS Keychain) and are used only to connect to the storage service you choose.
- You can delete local ledger data from the App, or delete the App, to remove the related local data from your device.

## 你选择的云端存储 / Cloud storage you choose

- 当你选择 GitHub、Gitee、OneDrive 或 WebDAV 时，账本文件会直接发送并保存到你自己的账号或服务器中，不经过我们运营的服务器。
- 账本内容在上传前会在设备本地加密（AES-256-GCM，密钥由你的账本口令经 PBKDF2-HMAC-SHA256 派生）。
- 使用 GitHub / Gitee / OneDrive 时，你会在该服务商的页面完成 OAuth 授权。授权范围分别为 GitHub `repo read:user`、Gitee `projects`、OneDrive `User.Read Files.ReadWrite.All offline_access`。本 App 只访问你选择用于账本的仓库或文件夹；这些服务商按其自己的隐私政策处理数据。
- 使用 WebDAV 时，你填写的服务器地址、用户名和密码只保存在设备安全存储中，并只发送给你指定的服务器。
- When you choose GitHub, Gitee, OneDrive, or WebDAV, ledger files are sent directly to and stored in your own account or server, not on developer-operated servers.
- Ledger content is encrypted on your device before upload (AES-256-GCM; the key is derived from your ledger passphrase with PBKDF2-HMAC-SHA256).
- For GitHub, Gitee, and OneDrive, OAuth authorization is completed on the provider's own pages. The authorization scopes are GitHub `repo read:user`, Gitee `projects`, and OneDrive `User.Read Files.ReadWrite.All offline_access`. The App only accesses the repository or folder you select for your ledger. The providers process data under their own privacy policies.
- For WebDAV, the server address, username, and password you enter are stored only in the device's secure storage and are sent only to the server you specify.

## 权限的使用 / Permissions

- 相机：仅用于扫描账本邀请二维码；不会保存或上传照片或视频。
- 面容 ID / Touch ID：仅用于本机解锁；生物识别数据不会离开设备。
- 文件选择：仅用于你主动选择的导入或导出文件。
- 剪贴板：仅用于复制或粘贴邀请码和账本数据。
- Camera: used only to scan ledger invitation QR codes. Photos and videos are not saved or uploaded.
- Face ID / Touch ID: used only for local unlocking. Biometric data never leaves your device.
- File picker: used only for import or export files that you choose.
- Clipboard: used only to copy or paste invitation codes and ledger data.

## 邀请与分享 / Invitations and sharing

只有在你主动使用“邀请”功能时，App 才会生成邀请码或二维码，供你自行发送给协作者。邀请码可能包含加密后的账本访问配置，请只发送给你信任的人。

The App generates an invitation code or QR code only when you choose to use the Invite feature. You decide who receives it. An invitation code may contain encrypted ledger access configuration, so share it only with people you trust.

## 数据保留与删除 / Retention and deletion

我们不会通过本 App 收集或保留你的个人信息。设备上的数据会保留到你删除本机账本或删除 App。你保存在 GitHub、Gitee、OneDrive 或 WebDAV 中的数据由你（以及你授权的协作者）完全控制；你可以在相应服务中删除。

We do not collect or retain your personal information through the App. Data on your device remains until you delete the local ledger or delete the App. Data you store on GitHub, Gitee, OneDrive, or WebDAV is fully controlled by you (and the collaborators you authorize) and can be deleted through that service.

## 儿童 / Children

本 App 不面向儿童，也不会有意收集儿童的个人信息。

The App is not directed to children and does not knowingly collect personal information from children.

## 政策更新 / Changes

如果本政策发生变更，我们会更新本页面并修改“最后更新”日期。

If this policy changes, we will update this page and revise the "Last updated" date.

## 联系我们 / Contact

如有隐私相关问题，请发送邮件至：xiaochen@ziancube.cc

For privacy questions, email us at: xiaochen@ziancube.cc
