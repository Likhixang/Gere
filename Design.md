# Qure 图标设计规范 / Icon Design Spec

本文档描述 Qure 图标集的视觉规范，用于新增或替换图标时保持一致。
所有数值均为对本仓库 **347 张 Color、359 张 mini、328 张 Light、314 张 Dark** 图标的逐像素实测结果（同名三套齐全的样本 200 组），非主观描述。

---

## 1. 画布与格式

| 套系 | 目录 | 画布 | 格式 | 背景 |
|---|---|---|---|---|
| Color | `IconSet/Color` | **144 × 144** | PNG, RGBA | 全透明 |
| mini | `IconSet/mini` | **144 × 144** | PNG, RGBA | 全透明 |
| Light | `IconSet`（根目录） | **108 × 108** | PNG, RGBA | 全透明 |
| Dark | `IconSet/Dark` | **108 × 108** | PNG, RGBA | 全透明 |

- 同名文件在各套目录下必须存在（除少数历史遗留），文件名完全一致。
- 注意 Light 与 Dark 是两套不同文件：Light 在 `IconSet/` 根目录（纯白实心），Dark 在 `IconSet/Dark/`（半透明黑），二者不可混用。
- 不设底色块、不设圆角矩形底板、不设投影或外发光 —— 图形直接浮在透明画布上，由客户端自行合成背景。
- 边缘只允许抗锯齿，不允许额外描边。

## 2. 内容占比与留边（核心规范）

实测统计（内容 = alpha 非零区域的外接矩形，长边比 = 内容长边 / 画布边长）：

| 套系 | 内容长边比 中位数 | p10 | p90 | 最小留边 中位数 | p10 | p90 |
|---|---|---|---|---|---|---|
| Color | **0.965** | 0.875 | 1.000 | **2 px** | 0 | 8 px |
| mini | **0.674** | 0.597 | 0.910 | **23 px** | 3 | 29 px |
| Light | **0.667** | 0.593 | 0.944 | **18 px** | 2 | 22 px |
| Dark | **0.667** | 0.593 | 0.981 | **18 px** | 1 | 22 px |

换算成比例（以长边为基准，两侧均分）：

| 套系 | 内容占画布 | 单边留白 | 144 画布对应 | 108 画布对应 |
|---|---|---|---|---|
| Color | ≈ 96 % | ≈ 2 % | ≈ 3 px | — |
| mini | ≈ 67 % | ≈ 16.5 % | ≈ 24 px | — |
| Dark | ≈ 67 % | ≈ 16.5 % | — | ≈ 18 px |

三套之间的缩放关系（同名图标实测中位数）：

- `mini 长边 = Color 长边 × 0.683`
- `Dark 长边 = Color 长边 × 0.508`（画布本身为 108/144 = 0.75，故相对自身画布仍为 67 %）

> 结论：**Color 版几乎撑满画布（长边 96 %），mini 与 Dark 版统一缩到画布长边的 67 %，两侧各留约 16.5 %。** 这是三套最稳定、最需要遵守的差异。

图形可以不居中：横向组合 logo（如地区、机场字标）允许满宽、上下留边；方形品牌标志按视觉重心居中。实测 Color 版存在 142×102、144×73 这类满宽形态，属正常。

## 3. 色彩与不透明度

| 套系 | 颜色 | 不透明度 | 实测依据 |
|---|---|---|---|
| Color | 品牌原始配色（可多色、可渐变） | alpha = **255**，不透明 | 全库 alpha=255 像素约 291 万，为绝对主体 |
| mini | 单一色 **#8590A9**（`rgb(133,144,169)` 蓝灰） | alpha = **230**（≈ 90.2 %） | 全库该色像素 116 万，且**无任何 alpha=255 像素** |
| Light | 单一色 **#FFFFFF**（纯白） | alpha = **255**，不透明 | 全库 alpha=255 像素 60 万，RGB 恒为纯白 |
| Dark | 单一色 **#000000** | alpha = **128**（≈ 50.2 %） | 全库 alpha=128 像素 57 万，同样无 alpha=255 像素 |

制作要点：

- mini / Light / Dark 都是**单色剪影**：先取原 logo 的 alpha 形状，再把 RGB 整体替换为规范色，最后按比例压低 alpha。
- mini 不是纯白，Dark 也不是纯黑实心 —— 直接填 `#FFFFFF` 或 `#000000` 全不透明是常见错误（Light 才是纯白不透明的那一套）。
- 不允许在 mini / Light / Dark 里保留品牌色或渐变。

## 4. 图形形态

- 只保留品牌标志本体，不做圆角外框、不做「白底 + 品牌色」卡片。
- 品牌字标（wordmark）与图形标志（symbol）均可，历史命名用 `_Letter` 后缀区分文字版。
- 同一品牌的多版本用 `_1`、`_2` 或 `_Alt` 区分。
- 允许极少量柔化阴影存在于 Color 版（实测存在 alpha≈92 的少量像素），但不得依赖阴影表达轮廓。

## 5. 命名

- 扩展名固定 `.png`，文件名用品牌英文名，首字母按品牌官方写法（`GitHub.png`、`bilibili.png`、`AI.png`）。
- 空格与符号统一转下划线（`Flower_Cloud.png`、`Apple_Fitness+.png`）。
- 地区类用国家/地区英文名（`HK.png`、`Singapore.png`），并保留两位代码版本（`HK.png` / `Hong_Kong.png`）属历史习惯。
- 重命名必须三套目录同步，且同步修改全部订阅 JSON 里的 `url`。

## 6. 索引与订阅

`Other/` 下 14 个 JSON，新增图标后必须更新对应条目，否则订阅里看不到：

| 文件 | 条目数 | 用途 |
|---|---|---|
| `QureColor.json` | 349 | 彩色策略组（推荐） |
| `Quremini.json` | 348 | PROXY 订阅用（单色） |
| `QureColor-All.json` | 311 | 彩色全量 |
| `QureLight-All.json` | 320 | 浅色全量，URL 指向 `IconSet/` 根目录的纯白版本 |
| `QureColor-AppGame / Media / Area / Other / Service / Default / Common / Server / Archived / Inhibition` | 4–99 | 分类订阅 |

JSON 结构：

```json
{
  "name": "Qure Color",
  "icons": [
    { "name": "Netflix.png", "url": "https://raw.githubusercontent.com/Likhixang/Qure/master/IconSet/Color/Netflix.png" }
  ]
}
```

`url` 必须指向本仓库自身 raw 路径，不得指向上游 `Koolson/Qure`。

## 7. 新增图标检查清单

- [ ] Color 144×144、mini 144×144、Light 108×108、Dark 108×108，均 RGBA 透明底
- [ ] Color 内容长边 ≈ 96 %，无底板无描边
- [ ] mini 单色 #8590A9 @ alpha 230，内容长边 ≈ 67 %
- [ ] Light 单色 #FFFFFF @ alpha 255，内容长边 ≈ 67 %
- [ ] Dark 单色 #000000 @ alpha 128，内容长边 ≈ 67 %
- [ ] 四套目录文件名一致（Light 在 `IconSet/` 根，Dark 在 `IconSet/Dark/`）
- [ ] 已写入 `QureColor.json`、`Quremini.json`、`QureColor-All.json`、`QureLight-All.json` 及对应分类 JSON
- [ ] raw 链接实测返回 200

## 8. 版权

图标、LOGO 版权归各品牌方所有，本仓库仅作资源共享与个人配置使用，不得用于商业用途。新增图标如涉侵权，请在 Issues 告知，核实后删除。
