# TagBox App Store 上架详情页

## 基础信息

App 名称：
TagBox - 标签相册整理

副标题：
用标签整理照片和视频

分类：
照片与视频

年龄分级建议：
4+

价格与内购：
免费下载。TagBox Pro 为一次买断内购，解锁无限整理、视频整理、截图整理和完整标签归档。

## 宣传文本

用标签整理相册：一张照片可以同时归入多个相册。TagBox 在本机处理照片与标签，不上传服务器。

## 关键词

相册,照片整理,标签,照片管理,相册整理,视频整理,截图整理,本地隐私,图库,PhotoKit

## 描述

TagBox 是一个为 iPhone 相册设计的标签式整理工具。

传统相册整理常常有一个问题：一张照片只能放进一个相册。比如一张在旅行中拍下的家人照片，到底该放进“家人”，还是“旅行”？TagBox 用标签方式解决这个问题：你可以给同一张照片打上多个标签，它会自动归入对应的 iOS 相册。

核心功能：

- 用标签整理照片、视频和截图
- 一张照片可同时归入多个相册
- 快速创建标签，并映射为系统相册
- 按照片、视频、截图分类浏览
- 隐藏暂时不用的标签，保持首页清爽
- 支持删除待清理照片，并在系统确认后执行
- 所有照片与标签仅在本机处理

为什么用 TagBox：

TagBox 不试图替你自动决定照片属于哪里，而是让整理动作变得更轻。打开一张照片，点几个标签，继续下一张。适合整理家人、旅行、工作资料、截图、宠物、票据、灵感图和各种长期堆积的相册内容。

隐私说明：

TagBox 不需要账号，不需要服务器，也不会上传你的照片。照片读取、标签选择和相册写入都通过 iOS PhotoKit 在设备本机完成。购买由 Apple StoreKit 处理。

免费版与 Pro：

免费版可体验照片整理流程。升级 TagBox Pro 后，可解锁更多整理额度，并使用视频、截图等完整分类整理能力。

## 截图文案建议

截图 1：
给照片打标签，一张可进多个相册

截图 2：
快速整理未归类照片

截图 3：
照片、视频、截图分开浏览

截图 4：
标签就是你的系统相册

截图 5：
只在本机处理，不上传照片

## 截图导出结果

导出目录：
`docs/app-store/screenshots/zh-Hans/final/`

文件列表：

- `01-multi-tag.png` — 给照片打标签，一张可进多个相册
- `02-quick-tidy.png` — 快速整理未归类照片
- `03-media-types.png` — 照片、视频、截图分开浏览
- `04-tag-albums.png` — 标签就是你的系统相册
- `05-local-first.png` — 只在本机处理，不上传照片

导出规格：

- `1284 × 2778`
- 适配当前 App Store Connect `iPhone 6.5"` 截图槽位

## 版本说明

1.0 首发版本：

- 支持标签式照片整理
- 支持创建、隐藏和删除标签相册
- 支持照片、视频、截图分类浏览
- 支持未整理照片入口
- 支持 TagBox Pro 一次买断解锁

## 隐私营养标签建议

数据收集：
不收集数据

说明：
TagBox 使用 PhotoKit 在设备本机读取和整理照片。照片、视频、标签和相册信息不上传服务器。内购由 Apple StoreKit 处理。

需要的权限：

- 照片库读写权限：用于浏览照片、创建相册、把照片加入对应相册，以及删除用户确认删除的照片。

## 审核备注

TagBox 是本机运行的相册整理 App。核心功能基于 PhotoKit：

- 创建标签等同于创建 iOS 用户相册。
- 给照片打标签等同于把 PHAsset 添加到对应 PHAssetCollection。
- 一张照片可以加入多个相册，这是 PhotoKit 的引用关系，不会复制照片文件。
- App 不上传照片，不使用服务器，不需要账号。
- TagBox Pro 使用 StoreKit 2 非消耗型内购。

如需测试付费入口，可在 Sandbox 环境购买或恢复 TagBox Pro。

## 图标方向记录

当前图标方向：
米白背景 + 多张照片叠片 + 墨蓝标签角标。第一眼传达“相册 / 照片整理”，第二眼传达 TagBox 的“标签归类”差异点。避免使用文件夹、收纳盒、云同步、皇冠、VIP 金色等容易误导或显得营销化的符号。

生成提示词摘要：
Create a refined iOS app icon for TagBox, a private local-first photo organization app. Warm archival off-white background, three overlapping rounded photo cards, one deep royal ink blue tag corner badge, muted chalk color tabs, no text, no camera lens, no cloud, no crown, no folder or storage box, clear at small sizes.
