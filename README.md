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

本地预览需通过 HTTP 服务打开（importmap + ES Module 不支持 file://）：

```bash
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000/wandering-earth/
```

依赖：Three.js 位于 `wandering-earth/vendor/three/`（MIT 许可证，许可证文件已保留）；字体通过 Google Fonts 在线加载；贴图与 Hubble / ISS 模型在 `wandering-earth/assets/`，其中 NASA 3D Resources 模型为公有领域，Poly Haven 材质为 CC0。

### 关于 Three.js 小游戏的源码

三个小游戏（鹈鹕骑单车、运输船、飞车 3D）来自第三方项目 [riba2534/claude-opus-5-5-demo](https://github.com/riba2534/claude-opus-5-5-demo)。该项目**未声明任何开源许可证**，默认保留所有权利，因此本仓库不转载其源码，仅保留线上体验链接，并在上方站点介绍中注明来源。如需转载或二次开发，请先联系原作者取得授权。

## 说明

本仓库仅作为站点导航与简介，所有内容分别托管在各自的部署地址上；页面状态以实际部署为准。

机器人相关的机械臂、机械狗、人形机器人仿真教学站已拆分到独立仓库 [robot-labs](https://github.com/qc824676623/robot-labs)。
