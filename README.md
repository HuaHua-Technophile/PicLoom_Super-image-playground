<div align="center">

[![PicLoom 横幅，生成插画里的紫色亚克力板、玻璃球和一组图像样张](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/PicLoom_Super-image-playground@main/docs/showcase/banner.jpg)](https://huahua-technophile.github.io/PicLoom_Super-image-playground/)

</div>

<h1 align="center"><a name="picloom"></a><a name="-picloom"></a>🪄 PicLoom</h1>

<div align="center">
  <a href="#guide-2"><img alt="Windows" src="https://img.shields.io/badge/Windows-6252ac?style=flat-square"></a>
  <a href="#guide-4"><img alt=".NET" src="https://img.shields.io/badge/.NET-087c90?style=flat-square"></a>
  <a href="#guide-1"><img alt="生图任务" src="https://img.shields.io/badge/%E7%94%9F%E5%9B%BE%E4%BB%BB%E5%8A%A1-7250bd?style=flat-square"></a>
  <a href="#guide-5"><img alt="P0" src="https://img.shields.io/badge/P0-4263a9?style=flat-square"></a>
</div>

<div align="center">

**在 Windows 本机留下每一次生图的提示词、参考图、任务状态和结果。** PicLoom 是单人使用的 P0 源码项目。图片与任务记录保存于本机，生成由自己配置的 OpenAI 兼容服务执行，并由该服务计费。

</div>

<div align="center">

[🖼️ 看任务页](#从一条任务开始) · [🛠️ Windows 构建](#在-windows-启动)<br>[🔎 看状态](#提交以后看哪里) · [🧩 请求去向](#沿源码追踪请求)

</div>

> [!NOTE]
> 目前没有安装包，需要在 Windows 电脑自行构建。下方是真实前端的空数据预览。横幅中的紫色样张是生成插画。

<a name="从一条任务开始"></a>

<a name="guide-1"></a>

## 🖼️ 从一条任务开始

<div align="center">

[![PicLoom 真实前端构建的空数据任务页，页面提示未配置 API Key，并显示提示词、参考图、尺寸和生成参数](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/PicLoom_Super-image-playground@main/docs/showcase/task-empty.webp)](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/PicLoom_Super-image-playground@main/docs/showcase/task-empty.webp)

</div>

<div align="center">

*真实前端的本地空数据预览。点击看原图。本次预览未启动 .NET 后端或请求图像服务。*

</div>

**打开以后，可以先找这三个位置。**

- **左栏选「任务」**，在右侧表单填提示词、添加参考图。
- **图像尺寸区**切换所需比例或输入尺寸。
- **顶部凭据提示**说明还未配置服务。无 API Key 时可以查看表单，生成按钮保持禁用。

1. 在「任务」页先填提示词，看看「图像尺寸」里的自动、按比例、自定义宽高。分组保留「未分组」即可。当前没有 API Key 时可以看表单，生成按钮会保持禁用。
2. 准备好中转服务后，进入「设置」的「API 连接（BYOK）」，填服务的 Base URL、API Key 和模型名，再保存。服务商文档里的模型名优先于界面示例。
3. 回到「任务」，先把张数留在 1，选「自动」或一个服务商明确支持的尺寸，再点「生成」。列表开始轮询；打开详情可以看参数快照、状态及实际结果。先记录这一条任务的 ID，后续排查时更容易找到对应的日志。

可以先取同一个画面试前后两种流程。例如第一条只写「一盏磨砂玻璃台灯，靠窗，画面保留左侧留白」，看基础文生图是否可用；下一条再加一张你有权使用的参考图，保留同一提示词，核对服务商是否支持图像编辑。两条分别是独立任务，也分别可能产生费用。

| 如果你想…… | 在任务页这样选 |
| --- | --- |
| 只靠文字生成一张图 | 参考图留空，走 `/v1/images/generations` |
| 按参考图重新构图 | 加本地 PNG、JPEG 或 WebP，最多 4 张、单张 10 MiB，走 `/v1/images/edits`。也可添加符合要求的 HTTPS 图像链接 |
| 对照同一提示词的几个结果 | 在同一任务里选 2–4 张。按上游实际返回数显示结果，数量也可能与请求不同 |
| 下一次接着修改 | 在「模板」页单独保存常用提示词。建新任务时可选择已有分组，旧任务保留原有快照 |

[详细参数、尺寸表与设计记录](docs/product/increment-01-byok-quickstart.md)

<a name="在-windows-启动"></a>

<a name="guide-2"></a>

## 🛠️ 在 Windows 启动

准备 Windows x64、.NET **10 SDK**、Node.js 24 LTS 和 npm。用 `dotnet --info` 确认安装了 SDK。项目在 [global.json](global.json) 中声明 10.0.100，允许在 10.0 内选更新的功能带。首次恢复依赖需要网络；[NuGet.Config](NuGet.Config) 使用官方包源。构建后可离线查看本地任务和文件。

在仓库根目录执行：

~~~powershell
npm ci --prefix src/PicLoom.Web
npm run build --prefix src/PicLoom.Web
dotnet build PicLoom.sln
dotnet run --project src/PicLoom.Api --no-launch-profile -- --open-browser
~~~

先构建前端。Vite 把文件写到 `src/PicLoom.Api/wwwroot`，.NET 构建再把它们复制到输出目录。程序会打开浏览器完成一次授权。直接打开 `http://127.0.0.1:5278` 后出现引导提示时，从终端启动命令或托盘重新打开，不要分享带会话引导信息的地址。

<details>
<summary>托盘、独立数据目录和 Vite 开发模式</summary>

**托盘。** 构建完成后运行 `dotnet run --project src/PicLoom.Host`。托盘菜单可重开界面或退出。关掉浏览器窗口时后台继续工作；启用托盘前先退出同端口或同数据目录的 API 实例。

**独立启动。** 默认数据目录是 `%LOCALAPPDATA%\PicLoom`。要测试空白工作台，使用新的目录与端口：

~~~powershell
dotnet run --project src/PicLoom.Api --no-launch-profile -- --PicLoom:Port 5279 --PicLoom:DataDirectory "D:/PicLoom Data" --open-browser
~~~

程序只监听 IPv4 loopback；端口冲突会停止启动，数据目录由应用独占。备份时退出进程，把数据库和图片一起备份。

**热更新。** 第一终端执行 `npm run dev --prefix src/PicLoom.Web`；第二个 PowerShell 终端执行：

~~~powershell
$env:ASPNETCORE_ENVIRONMENT = "Development"
dotnet run --project src/PicLoom.Api --no-launch-profile -- --open-browser --dev-ui
~~~

Vite 固定使用 `127.0.0.1:5173`，把 `/api` 转发到默认后端 `127.0.0.1:5278`。生产模式不接收该代理；本地地址统一用 `127.0.0.1`。

</details>

<a name="提交以后看哪里"></a>

## 🔎 提交以后看哪里

开始前，在设置里可先点「测试连接」。该按钮读取服务商的模型列表端点，不发起生图请求。填写的 Key 或同一服务 origin 已保存的 Key 也可能随探测发送。连接成功说明这个读取请求能完成，具体模型、尺寸和端点的支持情况仍以服务商为准。碰到「无法确认」，先核对 Base URL、凭据适用的账号和服务商文档。

提交以后，在「任务详情」核对看到的三样东西：

- **输入。** 看提示词、参考图和生成参数快照，确认记录与原来提交的内容一致。
- **产物。** 看实际返回的张数、像素和格式。图像以收到的字节判定 PNG、JPEG 或 WebP，输入尺寸只代表请求值。
- **状态。** 排队中或生成中可以等页面轮询。「结果未知」表示上游可能已经接收了请求；PicLoom 不会自动再次发起生图。先核对服务商的请求记录和额度，再决定要不要新建任务。

| 卡在哪里 | 先查什么 |
| --- | --- |
| 生成按钮灰色 | 是否已保存 BYOK；也检查模型名、提示词长度和自定义宽高提示 |
| 401、403、404 或 429 | 查凭据与模型名是否属于当前 Base URL，并核对限额或服务状态 |
| 想要透明底，格式选了 JPEG | 选 PNG 或其他服务商支持透明的格式，再启用透明背景 |
| 想删一个分组但还留着旧任务 | 应用保留非空分组以保护历史；删除模板也不会删掉任务快照 |

按任务查看日志可用 `./scripts/logs.ps1 -TaskId <guid>`，依次对照 `provider.dispatch`、`provider.success` / `provider.failure` 和 `task.transition`。日志里可能有提示词片段和上游错误摘要，转发前请检查。

<a name="沿源码追踪请求"></a>

<a name="guide-4"></a>

## 🧩 沿源码追踪请求

**本机保存内容，服务商负责出图。** 提示词和参考图通过本机接口发给你选择的端点。接到结果后，本机保存任务记录和图像文件。

<div align="center">

[![请求去向示意，浏览器把提示词和参考图交给本机 API，所选图像服务生成图片后返回给本机，任务快照和图片保存在本机](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/PicLoom_Super-image-playground@main/docs/showcase/request-flow.webp)](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/PicLoom_Super-image-playground@main/docs/showcase/request-flow.webp)

</div>


| 要看哪一步 | 对应入口 |
| --- | --- |
| 表单怎么变成任务 | [任务页](src/PicLoom.Web/src/pages/TasksPage.tsx) → [HTTP 端点](src/PicLoom.Api/Endpoints.cs) → [本地任务服务](src/PicLoom.Infrastructure/Services/PicLoomService.cs) |
| 排队和派发怎么处理 | [后台 Worker](src/PicLoom.Infrastructure/Generation/GenerationWorker.cs)与[状态机](src/PicLoom.Core/Generation.cs) |
| 文生图或图生图走哪个端点 | [OpenAI 兼容适配器](src/PicLoom.Infrastructure/Providers/OpenAiCompatibleImageProvider.cs) |
| 图片和密钥存在哪里 | [本地图像资产](src/PicLoom.Infrastructure/Assets/LocalAssetStore.cs)、[SQLite 映射](src/PicLoom.Infrastructure/Persistence/PicLoomDbContext.cs)、[DPAPI 存储](src/PicLoom.Infrastructure/Security/DpapiSecretStore.cs) |
| 浏览器怎样获得本地会话 | [程序入口](src/PicLoom.Api/ApiApplication.cs)和[会话服务](src/PicLoom.Api/Security/LocalSessionService.cs) |

React/TypeScript 负责表单和轮询，.NET Minimal API 负责同源页面与接口，单 Worker 消费 SQLite 里的任务并调用外部服务。托盘 Host 复用 API。第一次启动执行 EF Core 迁移。要手动迁移，请先停应用并备份完整目录；让设计时的 `PICLOOM_DATA_DIR` 指向运行时的 `PicLoom:DataDirectory`，再执行 `dotnet tool restore` 和 `dotnet ef database update --project src/PicLoom.Infrastructure`。

PicLoom 用 Windows DPAPI 加密保存 BYOK 凭据，并按当前 Windows 用户及服务 origin 读取。凭据用于请求认证，网页只显示掩码。本地会话以一次性引导令牌建立，通过 HttpOnly cookie 和内存 CSRF 校验变更请求。威胁模型与存储细节见[架构](docs/architecture.md)。

<a name="当前验收范围"></a>

<a name="guide-5"></a>

## 🧪 当前验收范围

构建和查看无凭据界面可以分开做。需要跑真实冒烟时，先准备可用于测试和计费的中转服务：

~~~powershell
dotnet test tests/PicLoom.LiveTests --filter Category=Live
~~~

完整一轮包含文生图、单参考图编辑、请求两张图，共三次生图调用。测试优先用 `PICLOOM_LIVE_BASE_URL`、`PICLOOM_LIVE_API_KEY`、`PICLOOM_LIVE_MODEL`，其次可能读取本机已保存的 BYOK；两处都找不到时跳过。运行 `dotnet test PicLoom.sln` 或 [verify.ps1](scripts/verify.ps1) 也会发现并执行这组三个用例，有凭据时会调用真实服务。前端测试命令目前允许零用例通过。

<details>
<summary>既有构建与手工验收记录</summary>

以下为原 README 在 **2026-10-28** 记下的当时验收，供复现时参考。

- Windows x64；SDK 10.0.403，Node v24.22.1，npm 11.19.1。
- `dotnet build PicLoom.sln`：0 警告、0 错误。
- 测试口径：仓库仅保留 `tests/PicLoom.LiveTests`（3 条真实中转站调用：文生图、单参考图 `edits`、`count=2`；无凭证时 Skip，不作为构建门禁），日常回归以真实冒烟 + `scripts/logs.ps1` 日志字段核对为准。
- `npm ci`、`npm run build`：通过。`npm test -- --run` 当前没有前端测试文件（脚本为 `vitest run --passWithNoTests`），不构成前端回归证据。
- 首次 `dotnet ef database update`：成功创建 SQLite；`has-pending-model-changes`：无模型变化。
- `dotnet src/PicLoom.Host/bin/Debug/net10.0-windows/PicLoom.Host.dll --smoke-host --PicLoom:Port 5281 --PicLoom:DataDirectory artifacts/host-smoke`：启动、loopback 监听、停止成功。
- NuGet（含传递依赖）及 npm audit：当前源报告 0 已知漏洞。
- npm 对 esbuild postinstall 给出未授权脚本提示；未擅自放行脚本，实际构建仍通过。

原始输出/TRX 在 `artifacts/verification`，截图及行为结果在 `artifacts/browser-e2e`，这些是本地产物，不提交版本控制。外部 Chrome Connector 在操作中断连，改用独立无头 Chrome 验证，未把中断的人工浏览器流程计为通过。

未验证：真实托盘菜单点击、独立 OS 进程强杀恢复、干净 VM、安装升级/回滚、生产级 Provider 配额与计费矩阵、完整资产 reconcile 与密钥泄漏矩阵。以上不由构建成功或一次真实冒烟推定通过。

</details>

当前保留的是原型和源码。任务取消、原请求重试入口、批量任务、安装升级和完整的资产恢复仍在[路线图](docs/roadmap.md)范围。Windows 干净环境的安装验收还未完成，仓库也尚未单独声明开源许可证。
