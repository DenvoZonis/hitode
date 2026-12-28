下面把两个分支的方案（**方案 A：`feat/evr`** vs **方案 B：`feat/evr-v2`**）的核心特点、区别和关键细节整理成对比表与说明，方便后续决策参考。

---

### 一、核心对比总览

| 对比维度 | 方案 A（`feat/evr` · `86e2c0657`） | 方案 B（`feat/evr-v2` · `4f0d93ee4`） |
|---|---|---|
| **切入层** | D3D9 渲染层（实现 `IDirect3DDevice9::CreateAdditionalSwapChain`） | DirectShow 媒体层 + Wine DLL 拦截（原生拦截 `evr.dll` / `CLSID_EnhancedVideoRenderer`） |
| **实际播放链路** | 游戏 → Wine `evr.dll`（x86）→ D3D9 附加交换链 → Hitode D3D9 渲染呈递 | 游戏 → Hitode 原生 EVR（`adv-dx/dshow/evr.rs`）→ 宿主机 FFmpeg 解码 / `IMemInputPin` → 原生 NV21/NV12 视频层独立合成 |
| **改动规模** | 16 个文件，+1304 / -239（集中在 `crates/adv-dx/src/d3d9/`、`docs/spec/graphics*.md`） | 10 个文件，+1721 / -18（集中在 `crates/adv-dx/src/dshow/`、`crates/adv-runtime/src/wine/video.rs`、`docs/spec/media.md`、`docs/spec/wine.md`） |
| **对现有架构/规范的影响** | **放宽了 `GFX-SWAP-1`**（原规范明确只允许单隐式交换链），触及 D3D9 swapchain、presentation、recording、readback、resources 等核心路径 | **完全不碰 D3D9 与 `GFX-SWAP-1`**，严格复用 Hitode 现有的 `Role::VideoRenderer`、`MEDIA-VIDEO-4`（独立视频邮箱）和 `MEDIA-VIDEO-7`（Android NV21 / Apple NV12 零拷贝平面），仅新增 `MEDIA-VIDEO-16` 与更新 `WINE-MEDIA-8` |
| **通用性（覆盖场景）** | **更高**：凡是依赖 Wine `evr.dll` 的各种冷门 EVR 用法（含自定义 `IMFVideoPresenter`、Renderless EVR、与立绘/特效混合），以及其他用到 D3D9 多交换链的程序/中间件，均可受益 | **中等（覆盖主流标准 EVR 播放）**：覆盖标准窗口/无窗口 EVR（`IMFGetService` → `IMFVideoDisplayControl` / `IMFVideoMixerControl[2]`、`IEVRFilterConfig[Ex]`、`IMFVideoRenderer`），但**不支持**自定义 `IMFVideoPresenter` / Renderless EVR，也不覆盖非 EVR 的 D3D9 多交换链调用 |
| **移动端效率与功耗** | 经过 32 位 x86 Wine `evr.dll` + D3D9 纹理/交换链拷贝与绘制，额外 CPU/内存带宽开销较高 | 跳过 Wine `evr.dll` x86 渲染逻辑；宿主机解码直出 Android NV21 四缓冲零拷贝平面，独立于游戏 `Present` 合成，理论 CPU/带宽/功耗更优 |
| **上游契合度** | 较低：修改了 `GFX-SWAP-1` 的基础假设，D3D9 核心路径回归面大，审阅成本高 | **高**：与仓库已有的 VMR-7（`vmr.rs`）和 `qasf.dll`/`quartz.dll` 原生拦截设计完全一致，改动高度隔离在 `dshow/evr.rs` |
| **维护与边界风险** | 需维护 D3D9 多交换链在 Reset / Present / Readback / D3D8 / D3D9Ex 下的全部状态一致性 | 需逐步补齐不同游戏对 EVR 接口的细节预期（如本次发现的只调 `SetVideoWindow` 不调 `SetVideoPosition` 的默认客户区行为） |

---

### 二、关键实现细节说明

#### 1. 方案 A（`feat/evr`）的关键细节
- **改动位置**：[d3d9.rs](./crates/adv-dx/src/d3d9.rs)、[swapchain.rs](./crates/adv-dx/src/d3d9/swapchain.rs)、[presentation.rs](./crates/adv-dx/src/d3d9/presentation.rs)、[recording.rs](./crates/adv-dx/src/d3d9/recording.rs)、[readback.rs](./crates/adv-dx/src/d3d9/readback.rs)、[resources.rs](./crates/adv-dx/src/d3d9/resources.rs)。
- **为什么之前会白屏**：Wine `evr.dll` 内部走 D3D9 Presenter，调用 `IDirect3DDevice9::CreateAdditionalSwapChain` 创建独立呈递链；原先 Hitode 依据 `GFX-SWAP-1` 直接返回 `D3DERR_NOTAVAILABLE`，导致视频无法呈递。
- **能力边界**：保留了 D3D9Ex / D3D8 / Reset / 多交换链呈递与回读语义，但在游戏播放视频时仍走 Wine 的 `evr.dll` → D3D9 渲染路径。

#### 2. 方案 B（`feat/evr-v2`）的关键细节
- **DLL 拦截机制**（[video.rs](./crates/adv-runtime/src/wine/video.rs)）：
  - 与现有的 `quartz.dll` / `qasf.dll` 一致，把 prefix 中 Wine 原版 `evr.dll` 备份为 `wineevr.dll`，替换为合成 stub `evr.dll`（保留 Wine 11.0 全部 28 个导出、序号及 stdcall 参数个数）。
  - 仅在 `DllGetClassObject` 命中 `CLSID_EnhancedVideoRenderer` 时交由 `adv_dx::dshow` 原生创建，其余导出和类仍透传给 `wineevr.dll`。
- **接口隔离与行为细节**（[evr.rs](./crates/adv-dx/src/dshow/evr.rs)）：
  - `IMFVideoDisplayControl` 与 `IMFVideoMixerControl[2]` 禁止在 Filter 上直接 `QueryInterface`，只能通过 `IMFGetService::GetService`（对应 `MR_VIDEO_RENDER_SERVICE` / `MR_VIDEO_MIXER_SERVICE`）获取，符合 Windows EVR 规范。
  - **连接前配置保留**：EVR 自身保存窗口句柄、归一化源裁剪框、目标矩形、宽高比模式与边框色，在 setter、`JoinFilterGraph`、宿主机直连（`connect_hosts`）和客体解码连接（`connect_vmr_window`）时同步到图视频状态。
  - **默认目标矩形**：若游戏只调用 `SetVideoWindow(hwnd)` 而未显式调用 `SetVideoPosition`，默认使用该窗口客户区（`GetClientRect(hwnd)`），并在窗口尺寸变化时随 `pump_video` 更新；显式 `SetVideoPosition` 始终优先。
  - **已知明确不支持项**（按规范返回 `E_NOTIMPL` + 能力警告）：`SetFullscreen(TRUE)`、自定义 `IMFVideoRenderer::InitializeRenderer(mixer, presenter)`（非空参数）、以及 `FilterGraph` 上的 `IVideoWindow` / `IBasicVideo`（EVR 本身就不提供这两个接口，返回 `E_NOINTERFACE`）。

#### 3. 实机观察到的两个常见误解澄清
- **为什么两个方案在 HUD 上看到的 `fps / ms / p99` 几乎一样？**
  - [RunnerActivity.java](./tools/android/screen-runner/RunnerActivity.java#L36-L37) 的 HUD 统计的是**相邻两次 Present 之间的挂钟时间间隔**，而不是单帧渲染耗时。
  - 30 fps 视频按媒体时钟每 ~33.3 ms 呈递一帧；只要设备性能足够、不掉帧，两种方案都会稳定在 `~30 fps / ~33 ms / ~33–35 ms p99`。性能差异主要体现在后台 CPU 占用、内存复制量与长期播放的发热/续航上，需通过电量/温度/CPU 采样或低端设备对比才能看出。
- **为什么不能把两个方案同时合并？**
  - 实际上两者**代码上完全不冲突**（一个改 `d3d9/`，一个改 `dshow/` + `wine/video.rs`）：
    - 如果同时启用，标准 EVR 会优先被方案 B 拦截走原生 NV21 管线，不会触发 `CreateAdditionalSwapChain`；
    - 遇到非 EVR 但需要 D3D9 附加交换链的场景，则会由方案 A 兜底。
  - 但在做分支选择时，建议分开评估：
    - **追求上游 & 架构纯净**：选 **方案 B（`feat/evr-v2`）**。
    - **追求分支最大化兼容未知游戏（含冷门自定义 EVR/D3D9 多交换链）**：选 **方案 A（`feat/evr`）**（或同时保留两者）。