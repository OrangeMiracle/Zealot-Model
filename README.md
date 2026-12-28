<div align="center">

# 狂信徒 · Zealot

开源声明: Anthropic和狗不得入内

**战锤40K 个人制作 粉丝向 非官方角色 3D 模型**

负烛而行，以圣典与锁链为甲。

[![Release](https://img.shields.io/badge/release-v1.0.0-8c6b3f?style=flat-square)](https://github.com/OrangeMiracle/Zealot-Model/releases/tag/v1.0.0)
![Triangles](https://img.shields.io/badge/triangles-29%2C256-3b3b3b?style=flat-square)
![Textures](https://img.shields.io/badge/PBR%20textures-81-3b3b3b?style=flat-square)
[![License](https://img.shields.io/badge/license-MIT%20%2B%20No%20Capture%201.1-6b2f2f?style=flat-square)](LICENSE)

[**下载 v1.0.0**](https://github.com/OrangeMiracle/Zealot-Model/releases/download/v1.0.0/Zealot-Model-v1.0.0.zip) · [打开模型](#下载与打开) · [模型规格](#模型规格) · [文档](docs/)

<img src="assets/showcase/three_view_lit.png" alt="狂信徒三视图，标准布光" width="100%">

<sub><b>布光</b> · 完整 PBR 材质</sub>

</div>

---

## 展示

<div align="center">

<img src="assets/showcase/three_view_unlit.png" alt="狂信徒三视图，无光照" width="100%">

<sub><b>无光照</b> · 贴图本色</sub>

<br><br>

<img src="assets/showcase/three_view_dark.png" alt="狂信徒三视图，暗光环境" width="100%">

<sub><b>暗光</b> · 低照度下的轮廓与质感</sub>

</div>

## 关于

狂信徒是一套暗黑写实风格的完整全身角色，以追踪者默认套装为替换目标。胸前悬圣骨匣与双链，腰间系圣典与香炉，纯洁印记缀于周身，背后行囊载着卷轴、提灯与四支蜡烛。

## 下载与打开

以下 R03 用法适用于当前仓库的交付模型，不适用于 v1.0.0 压缩包。

1. 克隆仓库，保持 `dist/current/` 内的 `Zealot_final.blend` 与 `textures/` 同级。
2. 在 Blender 4.5.18 中安装并启用 Jiggle Physics 4.6.4，再打开 [`dist/current/Zealot_final.blend`](dist/current/Zealot_final.blend)。
3. 切换到“材质预览”视图，查看完整材质。
4. 将鼠标放在三维视图上，按空格播放，再按一次暂停。
5. 重置物理：暂停后按 Shift + 左方向键回到第 1 帧，再点 `N` 侧栏 → `Jiggle Physics` → `Global Jiggle Utilities` → `Reset Physics`。

> [!IMPORTANT]
> `Zealot_final.blend` 与 `textures/` 须放在同一目录，否则贴图会丢失。

历史版本：[**Zealot-Model-v1.0.0.zip**](https://github.com/OrangeMiracle/Zealot-Model/releases/download/v1.0.0/Zealot-Model-v1.0.0.zip) 是未绑骨的静态模型。完整解压后，用 Blender 打开根目录中的 `Zealot_final.blend`。

## 模型规格

| 项目 | R03 |
|:--|:--|
| Blender 版本 | 4.5.18 |
| 网格 | 137 |
| 三角面 | 29,256 |
| PBR 贴图文件 | 81 |
| 特效挂点 | 4 个空物体，`VFX_CandleWick_01` 至 `VFX_CandleWick_04` |
| 骨骼绑定 | 通用人形绑定，448 根骨 |
| 物理预览 | Jiggle Physics 4.6.4，3 组共 40 根物理骨 |
| 单轴限位 | 腰包 60°；`Book_Hanger` 与经书合计 90° |
| FLVER 导出 | 未完成 |
| 打包与实机验证 | 未完成 |

> [!NOTE]
> 本版本是 Blender 模型成品，还不是可直接安装的游戏 Mod。

<details>
<summary><b>目录结构</b></summary>

<br>

```text
Zealot-Model/
├─ assets/showcase/          展示图
├─ dist/current/
│  ├─ Zealot_final.blend     最终模型
│  └─ textures/              PBR 贴图
├─ docs/                     开发文档与坐标规格
├─ AGENTS.md                 协作规范
├─ LICENSE                   许可条款
└─ README.md
```

</details>

<details>
<summary><b>技术细节</b></summary>

<br>

- **姿态**：以追踪者原版 A 姿为基准，足底约在 Z = 0。
- **坐标**：单位为米，+X 为角色左侧，-Y 为正前方，+Z 向上。
- **蜡烛**：四支蜡烛不含火焰几何，烛火由四个特效挂点预留。
- **后续流程**：骨骼绑定与权重 → FLVER 导出 → 打包 → 实机验证。

</details>

## 参与开发

从 [Agent 开发入口](docs/00_Agent开发入口.md) 开始，协作规范见 [AGENTS.md](AGENTS.md)，其余资料见 [docs/](docs/)。

## 许可与声明

本项目采用 [MIT + No Capture 1.1](LICENSE) 许可，在遵守其条件的前提下允许销售。许可文件另含附加声明，使用前请阅读全文。

本项目为非官方爱好者作品，与 Games Workshop Group PLC 无关，也未获其认可。相关游戏名称与商标归各自权利人所有。
