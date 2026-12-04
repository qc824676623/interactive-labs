# 互动实验室 · Interactive Labs

一组纯前端、点开即玩的互动站点合集：科幻电影主题互动页与 Three.js 3D 小游戏。无需安装，浏览器直接打开即可体验。

## 站点总览

| # | 站点 | 类型 | 状态 | 直达链接 |
|---|------|------|------|----------|
| 1 | 流浪地球 II · Beyond | 科幻主题互动页 | 可访问 | [beyond.html](https://qcccc.traesite.cn/beyond.html) |
| 2 | 流浪地球 I · 地球迁移计划 | 科幻主题互动页 | 可访问 | [index.html](https://qcccc.traesite.cn/index.html) |
| 3 | Three.js 游戏合辑 | 3D 小游戏 | 可访问 | [打开站点](https://37n2ei6wggu67mroyyl.traesite.cn/) |
| 3.1 | 鹈鹕骑单车 | 3D 小游戏 | 可访问 | [pelican](https://37n2ei6wggu67mroyyl.traesite.cn/pelican/) |
| 3.2 | 运输船 · 穿越火线 3D | 3D 小游戏 | 可访问 | [cf](https://37n2ei6wggu67mroyyl.traesite.cn/cf/) |
| 3.3 | 飞车 3D · QQ 飞车同人 | 3D 小游戏 | 可访问 | [qq](https://37n2ei6wggu67mroyyl.traesite.cn/qq/) |

状态检测时间：2026-12-04。

---

## 1. 流浪地球 II · Beyond the Wandering Earth

**是什么**：《流浪地球 2》主题的全屏互动体验页，以「联合地球政府（UEG）导航平台」的界面包装，带镜头式的自动播放。

**看什么**：

- 一段约 2 分半的开场影片，从行星发动机一路飞向银河
- 10,000 台行星发动机的全球点火序列与实时遥测（推力、速度、距离、任务年份）
- 从 100 公里到 10 万光年的可缩放宇宙视角，拖动环绕、滚动缩放、点击标记飞往指定目的地
- 自由相机模式，可脱离预设镜头自己逛

**直达链接**：https://qcccc.traesite.cn/beyond.html

## 2. 流浪地球 I · The Earth Migration Project

**是什么**：系列第一部的入口页，副标题「Humanity's Last Journey」，设定在 UEG 2075 年，是整个系列体验的起点。

**看什么**：

- 约 1 分钟的「地球迁移计划」影片
- 自由探索模式：环绕、飞行、点选查看行星发动机、太空电梯、木星引力弹弓轨道等结构
- 完整任务仪表盘：日心距离、速度、飞行阶段、发动机推力、燃料、电梯缆绳张力、与比邻星的距离等
- 页内可直接跳转到第二部 Beyond the Wandering Earth

**直达链接**：https://qcccc.traesite.cn/index.html

## 3. Three.js 游戏合辑

**是什么**：一个游戏导航页，聚合三个相互独立的 Three.js 3D 小游戏，每个都有单独入口。

**看什么与直达链接**：

| 游戏 | 内容 | 链接 |
|------|------|------|
| 鹈鹕骑单车 | 3D 场景小游戏，主角是一只会骑车的鹈鹕 | https://37n2ei6wggu67mroyyl.traesite.cn/pelican/ |
| 运输船 · 穿越火线 3D | 以 CF 运输船地图为原型的 3D 场景还原 | https://37n2ei6wggu67mroyyl.traesite.cn/cf/ |
| 飞车 3D · QQ 飞车同人 | QQ 飞车风格的 3D 竞速小游戏 | https://37n2ei6wggu67mroyyl.traesite.cn/qq/ |

**直达链接**：https://37n2ei6wggu67mroyyl.traesite.cn/

---

## 源码

流浪地球两部互动页的源码已放入 [wandering-earth/](wandering-earth/)：

| 页面 | 入口 | 说明 |
|------|------|------|
| 流浪地球 II | [wandering-earth/beyond.html](wandering-earth/beyond.html) | `js/beyond/main.js` 为场景入口 |
| 流浪地球 I | [wandering-earth/index.html](wandering-earth/index.html) | `js/app.js` 为场景入口 |

源码逐文件比对与上游一致（`index.html`、`beyond.html`、`js/app.js`、`js/beyond/main.js`、`css/app.css`），上游 MIT 许可证已保留在 [`wandering-earth/LICENSE`](wandering-earth/LICENSE)。

### 关于 Three.js 小游戏的源码

三个小游戏（鹈鹕骑单车、运输船、飞车 3D）来自第三方项目 [riba2534/claude-opus-5-5-demo](https://github.com/riba2534/claude-opus-5-5-demo)。该项目**未声明任何开源许可证**，默认保留所有权利，因此本仓库不转载其源码，仅保留线上体验链接。如需转载或二次开发，请先联系原作者取得授权。

## 作者与出处

以下为仓库内各项目与素材的作者、来源和许可证。标注「未确认」的是未能核实到可靠出处的条目，未作推测。

| 项目 / 素材 | 作者 / 维护者 | 来源 | 许可证 |
|-------------|---------------|------|--------|
| 流浪地球 I/II 互动页源码（`wandering-earth/`） | 玛卡巴卡（GitHub [@oxomkbk](https://github.com/oxomkbk)） | [oxomkbk/earth-migration](https://github.com/oxomkbk/earth-migration) | MIT，许可证已随源码保留 |
| 三个 Three.js 小游戏（仅线上链接） | GitHub [@riba2534](https://github.com/riba2534)；仓库说明由 Claude Opus 5.5 在 Claude Code 中生成 | [riba2534/claude-opus-5-5-demo](https://github.com/riba2534/claude-opus-5-5-demo) | 未声明许可证（默认保留所有权利），未转载源码 |
| Three.js r160 | Three.js Authors | [mrdoob/three.js](https://github.com/mrdoob/three.js) | MIT |
| 星空全景 `milkyway_4k.jpg`、`milkyway_top_2k.jpg`、`stars.bin` | NASA/Goddard Space Flight Center 科学可视化工作室（Deep Star Maps 2020，可视化制作 Ernie Wright）；银河俯视图 NASA Goddard / CI Lab | [NASA SVS 4851](https://svs.gsfc.nasa.gov/4851) | 公有领域 |
| 行星贴图（`assets/planets/`） | Solar System Scope；冥王星为 NASA/JHUAPL/SwRI | [solarsystemscope.com/textures](https://www.solarsystemscope.com/textures/) | CC BY 4.0；冥王星贴图为公有领域 |
| ISS、Hubble、Mobile Launcher 模型（`assets/models/`） | NASA 3D Resources | [nasa/NASA-3D-Resources](https://github.com/nasa/NASA-3D-Resources) | 公有领域（NASA 不背书本项目） |
| PBR 材质：metal_plate_02、painted_metal_shutter、gray_rocks、blue_metal_plate、aerial_ground_rock | Poly Haven | [polyhaven.com/textures](https://polyhaven.com/textures) | CC0 |
| 地球 / 月球贴图（`assets/earth/`） | three.js 示例贴图，上游说明为 NASA Blue Marble / Black Marble 派生 | [three.js examples/textures/planets](https://github.com/mrdoob/three.js/tree/dev/examples/textures/planets) | MIT（随 three.js 仓库分发） |
| 字体 Orbitron、Rajdhani、JetBrains Mono | 各字体项目作者 | [Google Fonts](https://fonts.google.com/) | SIL Open Font License 1.1 |
| 三个小游戏的具体美术素材 | 未确认 | — | 未确认 |
| 《流浪地球》IP 相关 | 权利归原权利方 | — | 本作品为非官方同人创作，与原权利方无关联 |

## 运行方式

| 项目 | 直接双击 HTML | 需要本地 HTTP 服务 | 原因 |
|------|----------------|--------------------|------|
| 流浪地球 I / II（`wandering-earth/`） | 不能 | 必须 | ES Module + import map 被 file:// 的同源策略拦截，且代码用 `fetch` / XHR 加载二进制与贴图 |
| Three.js 游戏合辑 | 线上地址直接打开即可 | 不适用 | 本仓库未收录源码，只有线上链接 |

流浪地球页需要 HTTP 服务的具体原因：

1. **ES Module**：页面用 `<script type="module">` 加载 `js/app.js`、`js/beyond/main.js`。`file://` 下模块脚本被视为不透明来源，浏览器按 CORS 规则拒绝加载。
2. **import map**：`three` 与 `three/addons/` 的路径映射只在 http(s) 源下稳定生效，直接打开本地文件时依赖解析可能失败。
3. **fetch / XHR**：星空数据通过 `fetch('assets/sky/stars.bin')` 读取，贴图与 glTF 模型由 `TextureLoader` / `GLTFLoader` 以 XHR 加载。`file://` 下这些请求会被同源策略阻止，页面会停在加载界面或缺少贴图。

启动方式（任选其一，在仓库根目录执行）：

```bash
python3 -m http.server 8000
# 访问 http://localhost:8000/wandering-earth/
```

> 这类服务只是**静态文件服务器**：按路径返回 HTML、CSS、JS、图片等文件并附带正确的 MIME 类型，不执行后端逻辑、不连接数据库、不做任何计算。所有 Three.js 渲染、物理与交互都在浏览器本地完成，部署时换成 GitHub Pages、对象存储或任意静态托管即可。

## 说明

本仓库包含站点导航与流浪地球互动页源码，页面线上地址分别托管在各自的部署域名上；页面状态以实际部署为准。

机器人相关的机械臂、机械狗、人形机器人仿真教学站已拆分到独立仓库 [robot-labs](https://github.com/qc824676623/robot-labs)。
