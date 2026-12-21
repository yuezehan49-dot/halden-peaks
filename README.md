<div align="center">
<img src="docs/logo.svg" alt="Halden Peaks Residences Logo" width="80">
<h1>Halden Peaks Residences</h1>
<p>一场从雪松林到高层夜景的滚动看房体验 · 虚构建筑概念站</p>
<p><code>WebCodecs</code> · <code>Canvas</code> · <code>Web Workers</code> · <code>MP4Box</code> · <code>iCalendar</code></p>
</div>

[查看版本与修改日志](CHANGELOG.md)

![建筑首屏与楼层导航](docs/hero-desktop.png)

| 室内空间 | 夜间外景 |
| --- | --- |
| ![室内](docs/residence.png) | ![夜景](docs/night.png) |

## 核心流程

从首屏进入，滚动浏览公寓、配套和周边环境。楼层和时间跟随镜头变化。通过菜单或搜索跳到感兴趣的章节，切换中英文，查看户型示意并安排一次虚拟参观。

## 生成结果示例

在「我的参观计划」选择未来日期和时间，保存后可下载 `Halden-Peaks.ics`。例如选当地时间 14 时，日历导入后会得到至 15 时结束的一小时提醒。文件中包含以下字段。

```ics
SUMMARY:Halden Peaks - viewing plan
DESCRIPTION:Personal reminder for a fictional residence.
```

计划只写入当前浏览器。没有售楼处接单，也不会发送预约邮件。

## 安装与运行

需要 Git 和 Python 3。克隆后在项目根目录启动本地静态服务器，无需 npm。

```sh
git clone https://github.com/yuezehan49-dot/halden-peaks.git
cd halden-peaks
python3 -m http.server 8080 --bind 127.0.0.1
```

打开 [本地首页](http://127.0.0.1:8080/)，按 Ctrl+C 停止服务。

[离线入口](http://127.0.0.1:8080/offline/) 将媒体和解码依赖内嵌到单页中，约 57 MB。推荐使用支持 WebCodecs 的现代桌面浏览器。远程部署请使用 HTTPS。

## 技术栈、结构与接口

| 文件或接口 | 职责 |
| --- | --- |
| [index.html](index.html) | 联网版，按需加载五段远程 MP4 与 MP4Box。滚动位置映射到镜头、楼层和文字 |
| [offline/index.html](offline/index.html) | 自包含入口，适合断网展示。更新媒体时需同步验证两个版本 |
| Web Workers / VideoDecoder | 后台拆分视频样本、解码并缓存画面，Canvas 随滚动选帧 |
| localStorage | `halden-visit` 保存当前计划。删除计划会移除该键 |
| Blob / iCalendar | 本地生成包含开始和结束时间的日历文件，无业务 API |

## 功能排期与测试方式

- **已完成**　滚动运镜、章节导航、双语、搜索、户型、计划保存与日历导出。
- **下一轮建议**　增加低性能设备降级验收、减少动态效果选项与媒体加载异常提示。
- **当前未接入**　实时库存、预约后台与账户同步。

分别用在线和离线入口验收。先滚动至夜景再反向回到首屏，检查楼层与画面是否同步。切换语言并打开搜索，选择结果应跳到对应章节。保存计划并刷新，导入日历核对时区和时长。删除后再次刷新应为空。最后在断网条件下重新打开本地离线入口，检查视频画面。
