# 华水智慧武汉 GIS 可视化

**简体中文** · [English](README_EN.md) · [Deutsch](README_DE.md)

这是武汉智慧城市 WebGIS 团队实训原型的公开作品集版本，不是实时城市监控服务。公开版把地图入口改成了 **Vue 3 + Vite + Leaflet + OpenStreetMap**，用随仓库提供的 GeoJSON 展示道路、桥梁、事件点和航线模拟指标，无需 Mapbox 密钥。

## 快速开始

安装依赖后，用 `npm run dev` 启动开发环境，或按下方命令预览生产构建。终端会显示本地地址。公开页面不需要启动模拟 API；加载在线底图则需要联网。

```bash
npm ci --include=dev
npm run build
npm run preview
```

## 怎么确认示例加载成功

- 看板应显示 **44 个事件点、4 个桥梁要素、48 条示例航线记录**。地图可切换道路、桥梁和事件三层；航线记录用于计数，不会画成 48 条路线。
- 桥梁弹窗文字为示例，部分描述重复，不宜作为桥梁资料引用。
- 「出境金额」卡显示 **8920.1 $10k**，是 48 个目的地记录的字段求和后保留一位小数（原始和 8920.09）。没有核实统计期间、财务出处或金额的现实含义，不能当作官方数据。页面年份来自浏览器时钟，事件文件并未记录事件时间。
- 若显示 `0.0 $10k`，在 **Data notice** 查找 `Destinations failed to load`。只有道路显示上限提示，不能说明目的地数据已加载；必要时在浏览器网络面板检查 `fly_end` 请求及返回数据。底图和本地数据的加载状态应分开检查。

## 架构与技术栈

| 部分 | 公开版实际使用情况 |
| --- | --- |
| 页面与指标 | Vue 3 + Vite；[App.vue](src/App.vue) 计算并渲染指标 |
| 地图 | Leaflet 渲染本地 GeoJSON，OpenStreetMap 提供在线栅格底图 |
| 数据 | 页面在运行时直接加载 [5 个 GeoJSON 文件](GIS_DATA/)；不经过 JSON Server |
| 可选模拟接口 | [mock.js](mock.js) 用 JSON Server / Mock.js 提供本地样例接口；需要时另开终端运行 `npm run mock`（端口 8080） |
| 保留素材 | Element Plus、AntV、Turf 等仍列于 [依赖清单](package.json)，仓库也保留 [3D 素材](src/assets/models/)；不等于公开看板启用了这些库或提供 3D 场景 |

```mermaid
flowchart LR
  Dashboard["看板"] --> Data["本地 GeoJSON"]
  Dashboard --> Map["Leaflet 图层"]
  Map --> Tiles["在线 OSM 瓦片"]
  Mock["可选模拟接口"] -.-> Data
```

## 数据与地图说明

- 道路文件约 **12 MB（未压缩）**，独立请求并完整读取，地图只绘制文件中的前 **900** 个道路要素。这是渲染上限，不是抽样分析；卡片可显示完整要素数。
- 事件使用随仓库提供的样例和占位标识。原始位置和数据出处未核实，不把示例描述为经证明已匿名化的真实记录，也不要用于规划、财务或运营决策。
- 本地密钥、数据库快照和大型建筑文件不纳入本仓库，见 [.gitignore](.gitignore) 和 [环境示例](.env.example)。当前没有发现仓库级许可证文件；公开可见不等于允许再发布所有数据和素材。
- 公开展示版沿用 OpenStreetMap 署名，不承诺免费瓦片服务可用性。对外部署前按 [OSMF 瓦片使用政策](https://operations.osmfoundation.org/policies/tiles/) 核对标准瓦片地址、可见署名和请求来源（Referer）；本说明不代表当前实现已完成合规验证。

## 目录与项目贡献

- [GIS_DATA/](GIS_DATA/)：看板与模拟接口的示例文件。
- [src/App.vue](src/App.vue)、[src/main.js](src/main.js)、[src/styles.css](src/styles.css)：页面、启动入口与样式。
- [mock.js](mock.js)、[vite.config.js](vite.config.js)：可选模拟接口与构建配置。
- [公开版改造提交](https://github.com/roclee2692/NCWU-SmartCity-WuHan/commit/69e39e38668c9f6a8239b056bd0f4dff23079345) 可核对 Leaflet/OSM 替换原 Mapbox 地图入口和本地数据接入。原型是团队实训项目，不据此推断原始分工。

如果进一步做成生产服务，可以先把体量最大的道路数据拆成分瓦片或按需加载，再补类型化 API 契约和真实事件管道。当前版本的目标是本地展示。
