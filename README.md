<div align="center">
  <img src="assets/logo.svg" alt="Halden Peaks Residences Logo" width="460">
  <h1>Halden Peaks Residences</h1>
  <p>虚构高山住宅概念站：用滚动驱动镜头，从雪松山谷走到 48 层夜景。</p>
  <p>
    <a href="docs/PRD.md">产品需求文档（PRD）</a>
    ·
    <a href="CHANGELOG.md">版本日志</a>
    ·
    <a href="offline/index.html">离线入口</a>
  </p>
  <p>
    <img alt="HTML5" src="https://img.shields.io/badge/HTML5-static%20page-E34F26?logo=html5&logoColor=white">
    <img alt="CSS3" src="https://img.shields.io/badge/CSS3-responsive-1572B6?logo=css3&logoColor=white">
    <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-no%20framework-F7DF1E?logo=javascript&logoColor=black">
    <img alt="WebCodecs" src="https://img.shields.io/badge/WebCodecs-VideoDecoder-4285F4">
    <img alt="Canvas" src="https://img.shields.io/badge/Canvas-2D%20%2B%20Offscreen-FF6F00">
    <img alt="Web Workers" src="https://img.shields.io/badge/Web%20Workers-MP4Box%200.5.2-2F6FED">
    <img alt="Responsive" src="https://img.shields.io/badge/layout-desktop%20%2B%20mobile-0A7B83">
    <img alt="Build" src="https://img.shields.io/badge/build-none%20required-2EA44F">
    <img alt="Deploy" src="https://img.shields.io/badge/deploy-static%20HTTPS-0A66C2">
    <img alt="Last commit" src="https://img.shields.io/github/last-commit/yuezehan49-dot/halden-peaks">
  </p>
</div>

Halden Peaks Residences 是一座**单页静态官网**。页面没有前端框架、打包器和业务后端。访客滚动时，7 张静帧按关键帧做镜头推移；在支持 `VideoDecoder`、`OffscreenCanvas` 与 `createImageBitmap` 的浏览器里，5 段 MP4 会在 Worker 中拆样、解码并压成 JPEG 帧，再由 Canvas 按滚动位置选帧。导航、搜索、画廊、户型示意、中英文切换，以及仅保存在本机的参观计划，都写在同一份 HTML 里。

这是概念展示，不是真实售楼系统。预约表单不会发信，也不会写入任何服务器。

产品范围、验收口径与已知限制见 [`docs/PRD.md`](docs/PRD.md)。

## 项目截图

以下截图均来自本地启动的真实页面，视口为桌面 `1440×900` 与手机 `390×844`。

![桌面首屏：山谷塔楼与 LIVE ABOVE THE PINES](assets/hero-desktop.png)

| 32 层住宅 | 天台配套 |
| --- | --- |
| ![滚动至 32 层室内](assets/residence.png) | ![滚动至无边泳池与私享餐厅](assets/amenities.png) |

| 夜间终章 | 手机首屏 |
| --- | --- |
| ![夜间山巅终章 LEVEL 48](assets/night.png) | ![手机首屏布局](assets/hero-mobile.png) |

## 功能排期

对照当前 `index.html` 与 `offline/index.html` 的真实实现。

| 状态 | 能力 | 代码依据 |
| --- | --- | --- |
| Done | 滚动运镜：7 层静帧按 `keys` 插值透明度、缩放与位移 | `paintLayers()`、`#scroller` 高度 `1040vh` |
| Done | 五段影片解码与滚动选帧 | `CLIPS`、`#decoder`、`#encoder`、`paintMovie()` |
| Done | 楼层、高度尺、时段轴与画面标注 | `level()`、`#rail`、`#tl`、`.tag` |
| Done | 章节跳转、三点快捷入口、16 秒完整漫游 | `data-go`、`data-tour`、`go()` |
| Done | 菜单、搜索、画廊、户型示意对话框 | `<dialog id="panel">`、`openPanel()` |
| Done | 英文 / 简体中文即时切换 | `zh` 词典、`document.documentElement.lang` |
| Done | 本地参观计划与 `.ics` 下载 | `localStorage['halden-visit']`、`downloadPlan()` |
| Done | 桌面与窄屏 / 竖屏布局 | `@media (max-width:820px), (orientation:portrait) and (max-width:1024px)` |
| Done | `prefers-reduced-motion` 下关闭过渡并改为瞬间跳转 | CSS 媒体查询与 `reduced.matches` 分支 |
| Done | 离线自包含入口 | `offline/index.html` 内嵌字体、静帧、MP4Box 与 5 段 MP4 |
| Done | 缺少 WebCodecs 时保留静帧运镜 | `startMedia()` 在能力不足时直接返回 |
| Todo | 媒体加载失败时的可见提示 | 解码失败只 `clean()` 或把帧记入 `broken`，界面无错误文案 |
| Todo | 低性能设备的独立降级验收与开关 | 仅按短边 `< 820` 降低解码尺寸和缓存预算 |
| Todo | 语言选择写入本地存储 | `chinese` 初始为 `false`，刷新后回到英文 |
| Todo | 用 URL hash 在首次打开时定位章节 | `href="#chalets"` 等锚点存在，启动逻辑不读取 `location.hash` |
| Todo | 真实预约后台、邮件、库存与账户同步 | 表单只写 `localStorage`，文案明确 “No booking is sent.” |
| Todo | 站点图标与社交分享元数据 | `<link rel="icon" href="data:,">`，无 Open Graph 标签 |
| Todo | 仓库内的自动化测试与 CI | 当前没有 `package.json`、测试目录或 workflow |

## 生成结果示例

### 页面呈现

滚动到时间轴 `t ≈ 6.1` 时，界面进入 32 层住宅：高度尺显示 `RESIDENCE`，左下为 `LEVEL 32`，底部时段约为金色时分，右侧信息为 `245 m² · 3 BEDROOMS`。继续滚到 `t = 10` 时，终章文案变为 `WAKE ABOVE THE CLOUDS.`，楼层停在 `LEVEL 48`。

打开「Floor plans」后，对话框给出概念户型，而不是施工图：

![户型示意对话框](assets/floor-plans.png)

### 参观计划表单

「BOOK A VIEWING」打开本地表单。日期默认是明天，时间默认 `16:00`。若选出的本地时间不晚于当前时刻，页面提示 `Choose a future time.`，不会保存。

![预约看房表单](assets/viewing-panel.png)

保存成功后，计划写入当前浏览器的 `localStorage`，键名为 `halden-visit`，值为 `YYYY-MM-DDTHH:MM`。在「My visit」中可改期、删除，或下载 `Halden-Peaks.ics`。

下面是按页面同一算法生成的日历样例：本地时间 `2026-12-22 14:00`，时长固定 1 小时，时间戳写成 UTC。本示例在 UTC 环境下生成；若访客设备不在 UTC，`DTSTART` / `DTEND` 会换成对应的 UTC 时刻。

```ics
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Halden Peaks//Tour//EN
BEGIN:VEVENT
UID:halden-1797948000000@viewing.local
DTSTAMP:20261221T152310Z
DTSTART:20261222T140000Z
DTEND:20261222T150000Z
SUMMARY:Halden Peaks - viewing plan
DESCRIPTION:Personal reminder for a fictional residence.
END:VEVENT
END:VCALENDAR
```

`DTSTAMP` 取下载当时的 UTC 时间，因此每次导出都会变化。`UID` 使用计划开始时刻的毫秒时间戳。

## 核心流程

### 访客浏览与咨询

```mermaid
flowchart TD
  A[打开 / 或 /offline/] --> B[等待首张静帧解码]
  B --> C[进入 ready 状态并播放入场动画]
  C --> D{浏览器是否具备 VideoDecoder / OffscreenCanvas / createImageBitmap}
  D -->|是| E[Worker 分两路解码 5 段 MP4]
  D -->|否| F[仅使用 7 张静帧运镜]
  E --> G[滚动映射到时间轴 t = 0..10]
  F --> G
  G --> H[更新镜头、楼层、标注与导航高亮]
  H --> I{访客操作}
  I -->|导航 / 搜索 / 画廊 / 户型| J[跳到对应 t 或打开对话框]
  I -->|切换语言| K[替换 data-text 文案]
  I -->|BOOK A VIEWING| L[选择未来日期与本地时间]
  L --> M[写入 localStorage halden-visit]
  M --> N[可下载 Halden-Peaks.ics 或删除计划]
```

分步说明：

1. 打开联网首页 `/`，或离线页 `/offline/`。两套页面的交互脚本一致，差别只在媒体来源。
2. 首张静帧 `decode()` 成功，或超时 2.5 秒 / 4 秒后，`body` 加上 `ready`，导航与标题入场。
3. 能力检测通过后，解码 Worker 每次并行处理 2 段影片；每段先由 MP4Box 抽出视频轨，再交给 `VideoDecoder`。编码 Worker 把帧压成 JPEG，主线程按滚动位置取帧画到 `#flight`。
4. 滚动距离的 96% 映射到内部时间 `t`，范围 `0` 到 `10`。静帧关键帧、影片区间 `SPANS`、楼层和标注都使用同一条时间轴。
5. 顶部导航、搜索结果和画廊通过 `data-go` 平滑滚到目标 `t`。`VIRTUAL TOUR` 会先回到 `t = 0`，再用 16 秒播到 `t = 10`。滚轮、触摸或方向键会立刻交还控制权。
6. 「BOOK A VIEWING」只收集日期和时间。校验通过后写入本机，并可导出一小时的 iCalendar 提醒。页面会写明计划留在本设备，不会送出预约。

### 构建与发布

本仓库没有编译步骤。所谓生产构建，就是把静态文件原样放到 HTTPS 静态托管上。

```mermaid
flowchart LR
  A[克隆仓库] --> B[本地静态服务器预览]
  B --> C{验收 / 与 /offline/}
  C --> D[原样上传 index.html 与 offline/]
  D --> E[用 HTTPS 提供静态文件]
  E --> F[浏览器按需请求远程图片、MP4 与 MP4Box]
```

联网版运行时还会访问：

- 静帧：`images.higgs.ai` 代理到 CloudFront 原图，参数 `w=2400&q=85`，输出 WebP
- 影片：`d8j0ntlcm91z4.cloudfront.net` 上的 5 个 MP4
- 解码库：`https://unpkg.com/mp4box@0.5.2/dist/mp4box.all.min.js`

离线版把上述资源内嵌进单文件，适合断网展示。更新媒体后需要同时核对两个入口。

## 安装与运行

需要 Git，以及 Python 3 或其他任意静态文件服务器。不需要 Node.js，也没有 `npm install`。

### 本地开发预览

```sh
git clone https://github.com/yuezehan49-dot/halden-peaks.git
cd halden-peaks
python3 -m http.server 8080 --bind 127.0.0.1
```

浏览器打开：

- 联网首页：<http://127.0.0.1:8080/>
- 离线首页：<http://127.0.0.1:8080/offline/>

停止服务：在该终端按 `Ctrl+C`。

也可用其他静态服务器，只要站点根目录能同时提供 `index.html` 与 `offline/index.html`：

```sh
npx --yes serve -l 8080
```

`npx serve` 只是可选预览方式，仓库本身不依赖 Node。

### 生产构建

没有打包、压缩或环境变量注入。发布前确认这两个文件可被访问即可：

```sh
# 在仓库根目录执行。输出目录可换成任意静态托管的发布目录。
mkdir -p dist/offline
cp index.html dist/index.html
cp offline/index.html dist/offline/index.html
```

`assets/`、`docs/`、`README.md` 只服务于仓库文档，官网运行不读取它们。

### 部署

把 `index.html` 与 `offline/index.html` 放到任意静态托管的对应路径。远程环境请使用 HTTPS，因为联网版要通过 CORS 拉取 MP4，解码 Worker 也从页面脚本创建。

GitHub Pages 示例（需在仓库设置中手动启用 Pages，本仓库当前未声明已上线的 homepage）：

1. 将默认分支设为 Pages 来源，目录选根目录。
2. 等待发布后访问 `https://<user>.github.io/halden-peaks/`。
3. 离线入口为同一前缀下的 `offline/`。

Nginx 示例：

```nginx
server {
  listen 443 ssl;
  server_name example.com;
  root /var/www/halden-peaks;
  index index.html;
  location / {
    try_files $uri $uri/ =404;
  }
}
```

离线文件约 57 MB，首次打开会明显慢于联网版。推荐使用支持 WebCodecs 的现代桌面浏览器；缺少这些 API 时，页面仍可用静帧完成滚动参观。

## 技术栈

| 模块 | 实际技术 | 说明 |
| --- | --- | --- |
| 页面结构 | HTML5 | 单文件包含舞台、界面、对话框与脚本 |
| 布局 | CSS 自定义属性、固定舞台、媒体查询 | 桌面以 `1440×900` 为基准单位 `--u`；窄屏改用 `--m` |
| 字体 | 内嵌 Playfair Display、Montserrat | WOFF2 以 data URI 写入 `<style>`；中文标题回退 `Songti SC` |
| 静帧运镜 | 7 张 WebP / PNG 图层 + CSS transform | 联网版远程加载，离线版改为 data URI |
| 影片 | MP4 + MP4Box 0.5.2 + WebCodecs `VideoDecoder` | 联网版运行时从 unpkg 与 CloudFront 获取 |
| 帧处理 | Web Workers、OffscreenCanvas、JPEG quality 0.88 | 3 个编码 Worker，主线程缓存解码后的 ImageBitmap |
| 绘制 | Canvas 2D | `#flight` 按视口与设备像素比绘制当前帧 |
| 动效 | `requestAnimationFrame`、WAAPI `element.animate` | 滚动跟随系数 `0.085`；减少动态效果时改为跳切 |
| 交互容器 | `<dialog>`、原生表单控件 | 搜索、画廊、菜单、语言、户型、参观计划共用一个对话框 |
| 本地数据 | `localStorage`、Blob、iCalendar | 无 REST / GraphQL / WebSocket 业务接口 |
| 构建工具 | 无 | 浏览器直接打开静态 HTML |
| 本地预览 | Python `http.server` 或任意静态服务器 | 见上文安装步骤 |

## 项目结构

与当前仓库一致：

```text
halden-peaks/
├── index.html              # 联网版官网。静帧、MP4、MP4Box 均在运行时远程加载
├── offline/
│   └── index.html          # 离线自包含官网，约 57 MB
├── assets/
│   ├── logo.svg            # README 用品牌标识，深浅色底均可辨认
│   ├── hero-desktop.png    # 桌面首屏
│   ├── hero-mobile.png     # 手机首屏
│   ├── residence.png       # 32 层住宅
│   ├── amenities.png       # 天台泳池与私享餐厅
│   ├── night.png           # 夜间终章
│   ├── night-mobile.png    # 手机夜间终章
│   ├── viewing-panel.png   # 预约看房表单
│   └── floor-plans.png     # 户型示意对话框
├── docs/
│   ├── PRD.md              # 产品需求文档
│   ├── logo.svg            # 早期方形标识，官网运行不引用
│   ├── hero-desktop.png    # 早期文档截图
│   ├── residence.png
│   └── night.png
├── README.md
├── CHANGELOG.md
└── .gitignore              # 仅忽略 .DS_Store
```

官网运行只依赖 `index.html` 或 `offline/index.html`。页面里的字体许可、Playfair Display 许可和 MP4Box BSD 许可以 HTML 注释形式附在文件末尾。

## 接口方式

站点没有后端 API。下面列出的是页面真实使用的入口、配置对象和浏览器侧接口。

### 路由与入口

| 路径 | 作用 |
| --- | --- |
| `/` | 联网版。`index.html` |
| `/offline/` | 离线版。`offline/index.html` |

页内锚点包括 `#valley`、`#chalets`、`#amenities`、`#architecture`、`#location`、`#gallery`、`#viewing`、`#plans`、`#tour`。点击这些链接时，脚本会 `preventDefault()`，再按 `data-go`、`data-panel` 或 `data-tour` 执行。直接把带 hash 的地址贴进浏览器，当前启动逻辑不会自动滚到对应章节。

### 时间轴与导航配置

内部时间 `T_END = 10`。滚动进度取文档可滚动距离的 96%。

| 控件 | 目标 |
| --- | --- |
| 品牌 / Valley 圆点 | `data-go="0"` |
| Arrival 圆点 | `data-go="2.38"` |
| Architecture | `data-go="4.14"` |
| Chalets / Explore | `data-go="6.1"` |
| Level 48 户型按钮 | `data-go="7.76"` |
| Amenities / Summit 圆点 | `data-go="8.92"` |
| Location | `data-go="10"` |
| VIRTUAL TOUR | `data-tour`，从 `0` 播放到 `10` |

搜索与画廊使用同一组 `stops`：

| 名称 | `t` | 关键词 |
| --- | --- | --- |
| The tower | 0 | valley timber mountains |
| Private arrival | 2.38 | entrance ski valet doors |
| Residents’ lounge | 4.16 | lobby concierge fireside bar architecture |
| Level 32 | 6.1 | residence chalets three bedroom apartment |
| Level 48 | 7.76 | panoramic penthouse sunset |
| Infinity pool | 8.91 | rooftop private dining amenities |
| After dark | 10 | location summit night |

搜索会同时匹配英文名、中文名和关键词，大小写不敏感。画廊缩略图复用 7 张舞台静帧，顺序与 `stops` 一致。

影片区间 `SPANS` 为 `[1.2, 2.3]`、`[2.45, 3.7]`、`[4.3, 5.75]`、`[6.45, 7.5]`、`[8, 8.7]`。`t < 1.2` 或 `t >= 9.3` 时不取影片帧，画面回到静帧。

### 对话框面板

`openPanel(kind)` 接受：`menu`、`search`、`language`、`gallery`、`plans`、`visit`、`viewing`。

预约表单字段：

| 字段 | 控件 | 规则 |
| --- | --- | --- |
| `day` | `<input type="date" required>` | `min` 为当天；默认明天，若已有计划则回填原日期 |
| `hour` | `<input type="time" required>` | 默认 `16:00`，若已有计划则回填原时间 |

提交时拼成 `day + 'T' + hour`。`Date.parse(when) <= Date.now()` 则提示选择未来时间。

### 本地存储

| 键 | 值 | 行为 |
| --- | --- | --- |
| `halden-visit` | `YYYY-MM-DDTHH:MM` | 启动时读取；`Date.parse` 失败则丢弃。保存时写入，删除计划时 `removeItem` |

语言选择不写入存储。`localStorage` 抛错时，页面在内存中继续，不中断参观。

### 日历文件

`downloadPlan()` 生成 `text/calendar` Blob，下载文件名为 `Halden-Peaks.ics`。字段包括 `PRODID:-//Halden Peaks//Tour//EN`、`DTSTART`、`DTEND`（开始后 1 小时）、固定英文 `SUMMARY` 与 `DESCRIPTION`。这是浏览器本地下载，不是 HTTP 接口。

### 外部媒体与库

联网版 `CLIPS`：

```text
https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20261213_161927_b2a810dd-1463-4edd-bed7-b5499cc5327b.mp4
https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20261213_161930_d5746f74-e791-4735-910d-44fa2992512e.mp4
https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20261213_161933_f4aacb64-d042-490f-bf60-94f1864eed2a.mp4
https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20261213_161937_40a0f2b6-9401-430f-86c1-5dffd58d9c66.mp4
https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20261213_161940_0dd76633-2a94-49d9-abfc-fe0b5823d9f6.mp4
```

离线版 `CLIPS` 为空数组，改为读取 `#mp4-0` … `#mp4-4` 中的字节，并把 MP4Box 以 data URI 交给 `importScripts`。

静帧请求形态：

```text
https://images.higgs.ai/?default=1&output=webp&url=<cloudfront-png>&w=2400&q=85
```

## 测试方式

仓库没有独立测试框架。下面的命令可在仓库根目录直接运行，用来做静态校验和本地可达性检查。

### 可自动化检查

```sh
# 1. 关键文件存在，且离线页显著大于联网页
test -f index.html && test -f offline/index.html && test -f assets/logo.svg && test -f docs/PRD.md
python3 - <<'PY'
from pathlib import Path
online = Path('index.html').stat().st_size
offline = Path('offline/index.html').stat().st_size
assert online < 1_000_000, online
assert offline > 50_000_000, offline
print(f'index.html={online} offline/index.html={offline}')
PY

# 2. 抽出三段脚本并做语法检查
python3 - <<'PY'
from pathlib import Path
import re, subprocess
html = Path('index.html').read_text(encoding='utf-8')
scripts = re.findall(r'<script(?: id="([^"]*)")?[^>]*>(.*?)</script>', html, re.S)
for sid, src in scripts:
    if sid == 'decoder':
        src = 'function importScripts(){}\n' + src
    path = Path(f'/tmp/halden-{sid or "main"}.js')
    path.write_text(src, encoding='utf-8')
    subprocess.check_call(['node', '--check', str(path)])
    print('syntax ok', sid or 'main')
PY

# 3. 本地静态服务可访问两个入口
python3 -m http.server 8080 --bind 127.0.0.1 &
sleep 0.4
curl -fsSI http://127.0.0.1:8080/ | head -n 5
curl -fsSI http://127.0.0.1:8080/offline/ | head -n 5
curl -fsS http://127.0.0.1:8080/ | grep -q 'Halden Peaks Residences'
kill %1
```

本次文档更新时已实际执行这些检查：三段脚本均通过 `node --check`，`/` 与 `/offline/` 返回 200，页面标题存在。

### 多视口与交互验收

在 Chrome 或同等现代浏览器中打开 <http://127.0.0.1:8080/>，按下面清单手测。离线入口用 <http://127.0.0.1:8080/offline/> 再走一遍媒体相关项。

| 视口 | 检查项 | 期望 |
| --- | --- | --- |
| 1440×900 | 首屏 | 可见 `HALDEN PEAKS`、`LIVE ABOVE THE PINES.`、高度尺与 `EXPLORE THE CHALETS` |
| 1440×900 | 向下滚到住宅 | 出现 `LEVEL 32`、室内画面、时段轴与 `245 m² · 3 BEDROOMS` |
| 1440×900 | 继续滚到天台 | 出现 `INFINITY POOL`、`PRIVATE DINING`、`LEVEL 48` |
| 1440×900 | 滚到尽头再反向回到顶部 | 夜景终章出现后，楼层与画面能回到山谷首屏 |
| 1440×900 | 点击 Architecture / Location / Gallery | 镜头跳到对应章节；画廊可打开 7 张静帧 |
| 1440×900 | 搜索 `pool` 或 `泳池` | 结果含 Infinity pool，点击后跳到天台 |
| 1440×900 | 切换简体中文 | 导航与主标题变为中文，语言按钮显示 `中` |
| 1440×900 | 保存未来时间的参观计划并刷新 | 「My visit」仍显示该时间；下载得到 `Halden-Peaks.ics` |
| 1440×900 | 选择过去的时间 | 出现 `Choose a future time.`，计划不被覆盖 |
| 1440×900 | 删除计划后再刷新 | 「My visit」回到未保存状态 |
| 390×844 或宽度 ≤ 820 | 窄屏布局 | 顶部工具条与文字导航隐藏，保留品牌、预约按钮和菜单 |
| 390×844 | 打开菜单 | 可进入章节、户型、搜索、语言和参观计划 |
| 系统开启减少动态效果 | 章节跳转 | 页面瞬间到达目标，入场动画不再播放 |
| 断网后打开 `/offline/` | 静帧与影片 | 不依赖远程图片和 unpkg 仍能看到画面 |

已知限制也应当作验收边界：联网版在媒体或 MP4Box 失败时不会弹出错误条；语言刷新后回到英文；参观计划不会出现在其他浏览器或设备上。
