# 📸 WeChat LivePhoto Unlock（微信实况照片解锁）

> 让**非白名单机型 / 旧系统**的 Android 微信完整支持**实况照片（Live Photo / Live 动图）**——相册 LIVE 角标识别、聊天预览发送、视频提取播放，全链路打通。

<p align="center">
  <b>LSPosed 版</b> · <b>Zygisk 版</b> 双方案任选
</p>

## 🔗 上下游关系

本仓库包含两个版本，来源不同，请勿混淆：

| 版本 | 与上游项目的关系 | 维护 / 构建 |
|---|---|---|
| **LSPosed 版**（`LSPosed/`） | **下游二次开发**：基于上游项目 [TYOPXN360/wechat-livephoto-unlock](https://github.com/TYOPXN360/wechat-livephoto-unlock)，`DexProbe.kt` 与 Hook 核心逻辑源自上游 | 本仓库在上游基础上做流式提取、共享核心等优化后发布；原版与最新进展请看上游仓库 |
| **Zygisk 版**（`Zygisk/`） | **本仓库自己的版本**：纯 Zygisk + Pine Hook 注入路线，上游项目没有对应的 Zygisk 版本 | 源码在本仓库 `Zygisk/source/`，由本仓库自行编译打包发布，不使用上游项目的构建产物 |

两个版本共用本仓库的共享核心 `common/LivePhotoCodec.java`（编解码 / 检测 / 配置键表），许可证同为 GPL-3.0-or-later（见文末「许可证」）。

---

## ✅ 版本兼容性（重要）

| 状态 | 微信版本 | 说明 |
|---|---|---|
| ✅ **完整支持** | **8.0.69 ~ 8.0.79** | 相册 LIVE 角标、预览、发送全功能正常 |
| ⚠️ **部分支持** | 8.0.63 ~ 8.0.68 | 模块注入兼容（不崩溃），但早期版本实况识别走**系统探测**而非桩类，相册可能不显示 LIVE 角标 |
| ❌ **不支持** | < 8.0.63 | 微信尚未实装实况照片功能 |

**最低完整支持版本：8.0.69**

> 📌 已实测：8.0.69 / 8.0.70 / 8.0.71 / 8.0.72 / 8.0.74 / 8.0.76 / 8.0.77 / 8.0.78 / 8.0.79 相册 LIVE 角标与识别全部正常。

---

## ✨ 功能特性

- ✅ **相册 LIVE 角标识别** — 兼容小米 / 魅族 / 抖音 / Google Motion Photo 等主流实况格式
- ✅ **聊天选择实况并发送** — 直通秒发
- ✅ **预览动态画面** — 含 100MB+ 超大实况图，流式提取不卡死
- ✅ **接收查看实况** — 动图 + 声音完整播放
- ✅ **朋友圈发表实况**
- ✅ **增强检测** — 头部 XMP 标记（MotionPhoto / MicroVideo / GCamera）+ 尾部 ftyp 双通道
- ✅ **多版本自适应** — DexProbe 按方法签名结构动态探测关键类，微信混淆升级不失效

---

## 📦 两个版本

### 1️⃣ LSPosed 版（`LSPosed/`）

基于 **libxposed API 102** 的成熟方案。

> 🙏 **来源与致谢**：本仓库的 **LSPosed 版**基于 [@TYOPXN360](https://github.com/TYOPXN360) 的开源项目 [**TYOPXN360/wechat-livephoto-unlock**](https://github.com/TYOPXN360/wechat-livephoto-unlock) 二次开发，`DexProbe.kt` 与 Hook 核心逻辑（`LivePhotoUnlockHook-enhanced.kt`）源自该项目。本仓库在此基础上做了流式提取、共享核心（`common/LivePhotoCodec.java`）等优化。感谢原作者的开源分享！如需原版或最新进展，请前往上游仓库。（Zygisk 版为本仓库自己的版本，与上游无关，见下方「Zygisk 版」说明。）

**安装步骤**：
1. 安装 `LSPosed-backup.apk`
2. 打开 LSPosed 管理器 → 模块 → 启用 **LivePhotoUnlock**
3. 作用域勾选 **微信（com.tencent.mm）**
4. 强制停止微信并重新打开

**文件**：
- `LSPosed-backup.apk` — 模块 APK（v2.1 起移除重复的 `LivePhotoUnlock-enhanced-v2.apk`，与其字节完全相同）
- `LivePhotoUnlockHook-enhanced.kt` / `DexProbe.kt` — 源码
- `../../common/LivePhotoCodec.java` — 与 Zygisk 版共用的纯 JVM 共享核心（编解码/检测/配置键表）；LSPosed 构建时把 `common` 加入 sourceSets 即可

### 2️⃣ 共享核心（`common/`，v2.1 新增）

纯 JVM、无 Android 依赖：`me.livephoto.common.LivePhotoCodec`。
LSPosed（Kotlin）与 Zygisk（Java）共用一套实现，修一处两边生效：
MP4 box 解析（ftyp/mvhd/tkhd）、实况文件检测、内嵌视频定位与流式拷贝、
expt JSON 构造、Repairer 配置键表。

### 3️⃣ Zygisk 版（`Zygisk/`）

纯 Zygisk 方案，**无需 LSPosed**，通过 **Pine Hook 引擎**注入。

> 🛠 **本仓库自行编译的版本**：上游项目只有 LSPosed 版，没有 Zygisk 版。本版源码（`Zygisk/source/`，含 Java 业务层与 native 注入层）与模块包均由本仓库自行编译打包发布，与 LSPosed 版共用 `common/LivePhotoCodec.java` 共享核心。

**安装步骤**：
1. KernelSU / Magisk → 安装模块 `LivePhotoUnlock-Zygisk-v2.1.1.zip`
2. 重启手机
3. 打开微信即可使用

**文件**：
- `LivePhotoUnlock-Zygisk-v2.1.1.zip` — 模块包
- `source/` — 完整源码（含 `module.prop` / `post-fs-data.sh` / `customize.sh` 打包脚本）
- `livephoto_module-v4.dex` — 旧版业务 dex（已废弃，v2.1.1 起由源码构建）

---

## 🛠 技术原理

微信所有官方 APK 中的 `com.motion.core.LivePhotoCore` 都是**桩类**（initCore 返回 -1000、isLivePhoto 返回空表），厂商白名单只决定是否创建核心实例，不提供实现本身。本模块通过**模拟真核心**实现完整功能：

| 桩方法 | 模块实现 |
|---|---|
| `initCore(Context)` | 返回 0（成功标志）|
| `isSupport()` | 返回 true |
| `isLivePhoto(List)` | MediaStore 解析 + 文件头部 XMP 标记 + 尾部 ftyp 特征扫描 |
| `getVideoMetaData(id, path)` | 流式提取内嵌 MP4，返回完整 JSON |
| `exportLivePhoto(json)` | 图 + 视频合成动态 JPEG 保存到相册 |

**多版本自适应（DexProbe）**：按方法签名结构动态探测，不依赖固定混淆类名：

| 版本范围 | 包装类 | remux worker |
|---|---|---|
| 8.0.63 | `lo.b` | `rb4.b0` |
| 8.0.64 | `oo.b` | `oc4.b0` |
| 8.0.65 | `po.b` | `nd4.b0` |
| 8.0.66 | `xn.b` | `jf4.b0` |
| 8.0.67/68/69 | `zn.b` | `ei4.b0` / `xi4.b0` |
| 8.0.70 | `bp.b` | `wl4.b0` |
| 8.0.71 | `ep.b` | `in4.b0` |
| 8.0.72 | `gp.b` | `lo4.b0` |
| 8.0.74/76 | `qp.b` | `wp4.b0` / `ar4.b0` |
| 8.0.77 | `wp.b` | `yt4.b0` |
| 8.0.78/79 | `wp.b` | `ox4.b0` / `ky4.b0` |

---

## ⚠️ 注意事项

- ⚠️ **两版不能同时启用**（会冲突导致微信崩溃 SIGSEGV）
- ⚠️ 使用 Xposed / Zygisk 注入**可能触发微信风控**，**强烈建议先小号测试**
- ⚠️ **8.0.63~8.0.68** 早期版本实况识别走系统探测，模块兼容但不保证显示 LIVE 角标
- 微信升级后混淆类名会变化，Zygisk 版已内置 DexProbe 动态探测应对

---

## 📥 下载

前往 [**Releases**](https://github.com/lyg1106-cell/wechat-livephoto-unlock/releases) 下载最新版本。

---

## 🆕 v2.1.1（2026-10-09，Zygisk 版）

- dex 用 v2.1 源码重新构建（含共享核心 `LivePhotoCodec`，旧 ZIP 内 dex 还是 v2.0 前版本）
- `DexProbe` 删除废弃代码；微信 APK 路径优先用 `Context.sourceDir` 获取，不再硬扫 `/data/app`
- `post-fs-data.sh` / `customize.sh` 的 `chown` 改动态获取微信 UID（原来写死的 `u0_a281` 换机失效）
- `module.prop` / 打包脚本提为正式源码文件；native `.so` 未改动，复用旧版

## 🆕 v2.1 优化（2026-10-08）

**性能（高优先级）**
- 视频提取改为真·流式：尾部窗口逆向定位 ftyp 后分段拷贝，不再整文件 `readBytes`（100MB+ 实况不再大堆分配）；时长/宽高只读视频头尾有限区域解析
- 导出合成去掉 `ib + vb` 第三份内存拷贝，改为 File 流式拼接；图像只做 JPEG 魔数校验（2 字节）不再读入内容
- 缩略图只流式读取 `[0, 视频起始)` 的 JPEG 头部
- Zygisk 版 ftyp 定位从"头部 8MB 正向"改为"尾部窗口逆向"，JPEG 部分超 8MB 的大底照片不再漏检；删除无调用的 `extractEmbeddedMp4`（曾最多分配 512MB）

**启动与维护（中优先级）**
- DexProbe 结果按微信 versionCode 缓存（SharedPreferences），命中后跳过全量 dex 扫描
- MMKV 批量写完一次 `sync`（原逐 key sync）
- 新增 `common/LivePhotoCodec.java` 纯 JVM 共享核心，LSPosed / Zygisk 共用编解码与配置逻辑，删掉约 300 行重复代码

**仓库卫生**
- 移除与 `LSPosed-backup.apk` 字节完全相同的重复 APK

---

## 📜 许可证

本项目采用 [GNU General Public License v3.0 or later](LICENSE) 许可证（SPDX: GPL-3.0-or-later），与 LSPosed 版源项目 [TYOPXN360/wechat-livephoto-unlock](https://github.com/TYOPXN360/wechat-livephoto-unlock) 保持一致。

---

## 📄 免责声明

本项目仅用于**技术研究和学习**。使用本模块可能触发微信风控（账号异常、功能受限、封号等），开发者不承担任何责任。请勿用于任何商业用途。

⭐ 如果这个项目对你有帮助，欢迎 Star！
