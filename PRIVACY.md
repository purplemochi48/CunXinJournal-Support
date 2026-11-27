# 寸心 · Cun Xin — Privacy Policy

Development preview · 27 November 2026. This build is an engineering test host, not a working journal. Native storage and encryption probes are not yet validated on iOS. The intended release practices below must be verified against the final app before publication.

## Your private notebook

Cun Xin is being built as a private, offline-capable journal. No separate account, advertising, tracking, external analytics, generative AI, public content feed or instant messaging is included. It will be entirely free, with no subscriptions, paid features or requests for donations.

## Local storage

The intended release stores entries, working drafts, immutable revisions, optimized photographs and preferences in the app’s protected storage. Interface language is currently stored in app-only preferences. The developer does not operate a journal server or receive journal content. The finished data flow and release binary still require audit.

## Optional iCloud synchronization

The intended release will optionally synchronize through your Apple account’s private CloudKit database. Local-only operation will remain available. Apple processes iCloud data under its own terms and privacy policy. Cloud synchronization is not an independent backup. End-to-end encryption is not claimed; actual protection depends on the verified CloudKit configuration and account settings. Device synchronization has not yet been validated.

## Biometric authentication

The intended optional lock uses Apple LocalAuthentication and may allow the device passcode. Face ID and Touch ID are evaluated by the operating system; the app does not receive biometric templates. This test host has no working authentication lock. Do not enter private content in this preview.

## Photographs and location metadata

The intended photo picker provides only photographs you select, without requiring broad library access. Optimized copies remain independent of Apple Photos. Available original filename, capture time, camera and GPS metadata are retained privately for Photo Information and backups. The app will not request live location for this purpose. Ordinary PDF/image sharing must omit identifying photo metadata. Final import and metadata-stripping behavior remains to be tested.

## Backups and exports

The intended portable backup contains journal text, revisions, photographs, provenance, drafts and appearance settings. Optional password protection uses native PBKDF2-HMAC-SHA256 and AES-256-GCM. The current implementation is an unvalidated native probe. Passwords will not be retained; no developer master password exists. Forgotten passwords cannot be recovered. Unencrypted exports can be read by anyone who obtains them. Files and sharing destinations you choose have their own privacy practices.

## Deletion and recovery

The intended release provides Recently Deleted for 30 days and protective recovery snapshots. Permanent deletion and removal of retained snapshots or separately exported files are distinct actions. Copies in Files, backups, sharing recipients or Apple services may remain until separately removed. Uninstalling the app can remove local-only data; export an independent backup first. These recovery flows are not implemented in this preview.

## Developer access and diagnostics

No analytics or diagnostic-upload SDK is bundled. Do not include real journal content or identifying photographs in support reports. Apple may separately process App Store, TestFlight and system diagnostics under its own settings and policies; the developer may receive diagnostics you elect to share. Final diagnostics and network behavior must be reviewed before a Data Not Collected declaration is certified.

## Policy, support and terms

This policy is readable offline. Public privacy and support documents are hosted on GitHub. Visiting them is optional and subject to GitHub’s privacy practices, including server logs. Support issues are public: never include journal content, photographs, GPS details, backups or passwords. Apple’s standard end-user license agreement will apply. The policy and App Store declarations must be updated after the final implementation audit.

# 寸心 · Cun Xin — 隐私政策

开发预览版 · 2026年11月27日。本构建仅用于工程验证，尚不是可用的日记应用。原生存储与加密验证代码尚未在 iOS 上通过测试。以下正式版本计划须在最终应用中核实后，方可作为发布政策。

## 您的私人随笔

寸心旨在成为可离线使用的私人随笔集。不设独立账户、广告、跟踪、外部分析、生成式人工智能、公开内容平台或即时通信。正式版本将完全免费，无订阅、付费功能或捐款请求。

## 本地存储

正式版本计划在应用的受保护存储中保存随笔、工作草稿、不可变修订、优化照片和偏好。当前界面语言偏好仅保存在本应用的偏好存储中。开发者不运营日记服务器，也不接收日记内容。最终数据流和发布二进制仍须审计。

## 可选的 iCloud 同步

正式版本计划通过您的 Apple 账户的私有 CloudKit 数据库提供可选同步，并保留纯本地使用方式。Apple 依据其条款和隐私政策处理 iCloud 数据。同步不能替代独立备份。本应用不宣称端到端加密；实际保护取决于经核实的 CloudKit 配置及账户设置。跨设备同步尚未验证。

## 生物识别认证

计划中的可选锁定将使用 Apple LocalAuthentication，并可允许设备密码。面容 ID 和触控 ID 由系统验证，应用不接收生物识别模板。本测试容器尚无可用的认证锁。请勿在预览版中输入私人内容。

## 照片与位置元数据

计划中的照片选择器仅提供您选取的照片，无需访问整个照片库。优化副本不依赖 Apple 照片中的原图。可用的原始文件名、拍摄时间、相机及 GPS 信息将私密保存，用于照片信息和备份。应用不会为此请求实时定位。普通 PDF 或图片分享须排除可识别身份的照片元数据。最终导入及元数据移除行为仍须测试。

## 备份与导出

计划中的可移植备份包含正文、修订、照片、来源信息、草稿及外观设置。可选密码保护使用原生 PBKDF2-HMAC-SHA256 和 AES-256-GCM。当前实现尚为未经原生验证的测试代码。应用不保留密码，开发者没有主密码。遗忘的密码无法恢复。任何获得未加密导出文件的人均可阅读其内容。您选择的文件存储及分享目标适用其各自的隐私规则。

## 删除与恢复

正式版本计划提供30天“最近删除”及保护性恢复快照。永久删除随笔、删除保留快照与删除独立导出文件是不同操作。文件、备份、分享接收方或 Apple 服务中的副本可能保留，直至另行删除。卸载应用可能移除纯本地数据，请先导出独立备份。这些恢复流程尚未在本预览版实现。

## 开发者访问与诊断

未捆绑分析或诊断上传 SDK。请勿在支持报告中附上真实日记内容或可识别身份的照片。Apple 可能依据其设置和政策单独处理 App Store、TestFlight 及系统诊断；开发者可能收到您选择分享的诊断信息。在确认“不收集数据”声明前，仍须审查最终诊断与网络行为。

## 政策、支持与条款

本政策可离线阅读。公开隐私与支持文档托管于 GitHub。访问这些网页属自愿行为，并适用 GitHub 的隐私规则，包括服务器日志。支持问题为公开内容：请勿附上日记、照片、GPS 信息、备份或密码。将适用 Apple 标准最终用户许可协议。最终实现审计后须更新本政策及 App Store 声明。

[Privacy / 隐私政策](PRIVACY.md) · [Support / 支持](SUPPORT.md) · [Report an issue / 报告问题](https://github.com/purplemochi48/CunXinJournal-Support/issues)

[Apple Standard EULA / Apple 标准许可协议](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)
