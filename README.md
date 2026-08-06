# 拼豆工坊 · Bead Workshop

<p align="center">
  <b>React × TypeScript × Canvas × CIEDE2000 色差匹配</b><br>
  把任意图片变成可制作的拼豆图纸 —— 浏览器本地完成，不上传服务器。
</p>

<p align="center">
  <img alt="Stack" src="https://img.shields.io/badge/Stack-React%2019%20%2B%20TS%20%2B%20Vite-61DAFB?style=for-the-badge">
  <img alt="Canvas" src="https://img.shields.io/badge/Render-HTML5%20Canvas-E34F26?style=for-the-badge">
  <img alt="Color" src="https://img.shields.io/badge/Color-CIEDE2000%20Lab-9B5DE5?style=for-the-badge">
  <img alt="Palette" src="https://img.shields.io/badge/Palette-88%20Colors%20%7C%2024%2F48%2F72-FF6B9D?style=for-the-badge">
  <img alt="License" src="https://img.shields.io/badge/License-Apache--2.0-22C55E?style=for-the-badge">
  <img alt="Status" src="https://img.shields.io/badge/Status-Production%20Ready-22C55E?style=for-the-badge">
</p>

---
<img width="1672" height="941" alt="ChatGPT Image 2026年8月6日 11_52_28" src="https://github.com/user-attachments/assets/4f92bf68-fcd6-4671-b1ef-c2717ceb9d0c" />
<img width="1768" height="851" alt="企业微信截图_17859936257148" src="https://github.com/user-attachments/assets/9265c65e-1b5c-4086-82bb-229ff203db11" />

## 0. 项目一句话

**拼豆工坊** 是一个纯前端的「图片转拼豆图」在线工具：用户上传任意 JPG / PNG / WebP 图片，经过裁剪、调色、滤镜、网格设置，生成真实二维拼豆颜色矩阵，并匹配到 88 色通用拼豆色卡（支持 24 / 48 / 72 色套装），最终渲染为带中空孔洞、高光、阴影的 2.5D 立体拼豆预览，可导出 PNG / 网格图 / 分页制作图 / CSV / JSON / 制作清单。

> 当前仓库定位：**代码级完整项目 + 浏览器本地处理 + 真实拼豆矩阵 + 立体预览 + 多格式导出闭环**。

---

## 1. 为什么做这个项目：应用场景与真实痛点

拼豆（Perler Beads / 熨斗豆）是一种把手放在拼豆板上，按图纸一格一格摆放塑料豆，再用熨斗加热熔合成像素画的手工艺。爱好者通常在网上找现成图纸，但现成图纸存在三个问题：

1. **图库有限**：网上能搜到的拼豆图纸大多来自游戏像素图，想把自己拍的照片、画的插画、宠物照片做成拼豆，几乎找不到对应图纸。
2. **颜色对不上**：随手把图片缩小会出现大量中间色，但拼豆色卡只有几十种固定颜色，肉眼根本无法判断某块像素对应哪一颗拼豆。
3. **数量难统计**：拼豆是按颜色采购的，如果不知道每种颜色要买多少颗，要么买多了浪费，要么买少了中途断货。

本项目解决的就是这三件事：**把任意图片转成拼豆矩阵、把每个像素匹配到真实拼豆色卡、统计每种颜色的准确数量**。所有处理在浏览器本地完成，图片不上传服务器，保护隐私，零延迟，离线可用。

适合人群：拼豆爱好者、手工 DIY 博主、美术老师、像素画创作者、亲子手工家长。

---

## 2. 项目亮点

| 亮点 | 说明 |
|---|---|
| 真实二维拼豆矩阵 | 不是 CSS 像素化滤镜冒充，而是生成 `BeadCell[][]` 真实颜色矩阵 |
| 88 色通用拼豆色卡 | H/A/B/C/D/E/F/G 八大色系，覆盖黑白灰、黄、绿、蓝、紫、粉、红、棕 |
| 24/48/72 色套装 | 对应市面常见成品色卡包，买哪套选哪套，直接开拼 |
| CIEDE2000 色差匹配 | 使用 Lab 色彩空间 + CIEDE2000 色差公式，比 RGB 距离更符合人眼感知 |
| 2.5D 立体拼豆预览 | 圆柱体 + 中空孔洞 + 左上高光 + 右下阴影 + 径向渐变，塑料质感 |
| 区域平均采样 | 缩小时计算原图对应区域平均色，避免单点采样失真 |
| Floyd-Steinberg 抖动 | 改善渐变细节，可开关 |
| 零散颜色清理 | 自动合并孤立 1-2 颗小区域，减少实际制作烦恼 |
| 多格式导出 | PNG / 带网格图 / 分页制作图 / CSV（UTF-8 BOM）/ 项目 JSON / 制作清单 |
| 浏览器本地处理 | 图片不上传服务器，隐私安全，离线可用 |
| 高清 Canvas 渲染 | 使用 devicePixelRatio 高清渲染，预览和导出不模糊 |

---

## 3. 总体架构：从图片到拼豆图纸

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Inter, Microsoft YaHei, sans-serif", "background": "#0B1020", "primaryColor": "#172554", "primaryTextColor": "#F8FAFC", "primaryBorderColor": "#38BDF8", "lineColor": "#94A3B8", "tertiaryColor": "#111827"}}}%%
flowchart LR
    U([用户<br/>上传图片]):::user

    subgraph I[图片输入层]
        UP[ImageUploader<br/>拖拽 / 点击上传]:::input
        EXIF[EXIF 方向修正]:::input
        COMP[大图压缩<br/>最长边 ≤ 2048]:::input
    end

    subgraph E[图片编辑层]
        CROP[CropPanel<br/>裁剪 / 比例 / 旋转]:::edit
        ADJ[ImageEditor<br/>亮度 / 对比度 / 饱和度]:::edit
        FLT[滤镜预设<br/>黑白 / 糖果色 / 复古 / 像素]:::edit
    end

    subgraph P[拼豆处理层]
        RES[ResolutionPanel<br/>网格宽度 / 拼豆板 / 总数]:::proc
        SAMP[区域平均采样<br/>生成低分辨率像素]:::proc
        QUANT[颜色量化<br/>Median Cut]:::proc
        MATCH[CIEDE2000<br/>色卡匹配]:::proc
        DITH[Floyd-Steinberg<br/>抖动可选]:::proc
        CLEAN[小区域清理<br/>减少零散拼豆]:::proc
    end

    subgraph V[预览与交互层]
        BEAD[BeadPreview<br/>2.5D 立体拼豆渲染]:::view
        PAL[PalettePanel<br/>彩色卡片墙]:::view
        HL[点击高亮<br/>悬停预高亮]:::view
    end

    subgraph O[导出层]
        PNG[纯拼豆图 PNG]:::out
        GRID[带网格图 PNG]:::out
        PAGE[分页制作图]:::out
        CSV[颜色统计 CSV]:::out
        JSON[项目 JSON]:::out
        LIST[制作清单 TXT]:::out
    end

    U --> UP --> EXIF --> COMP --> CROP --> ADJ --> FLT
    FLT --> RES --> SAMP --> QUANT --> MATCH --> DITH --> CLEAN
    CLEAN --> BEAD
    CLEAN --> PAL
    BEAD --> HL
    PAL --> HL
    CLEAN --> PNG
    CLEAN --> GRID
    CLEAN --> PAGE
    CLEAN --> CSV
    CLEAN --> JSON
    CLEAN --> LIST

    classDef user fill:#F97316,stroke:#FED7AA,color:#111827,stroke-width:2px;
    classDef input fill:#06B6D4,stroke:#A5F3FC,color:#042F2E,stroke-width:2px;
    classDef edit fill:#7C3AED,stroke:#DDD6FE,color:#FFFFFF,stroke-width:2px;
    classDef proc fill:#2563EB,stroke:#BFDBFE,color:#FFFFFF,stroke-width:2px;
    classDef view fill:#EAB308,stroke:#FEF3C7,color:#111827,stroke-width:2px;
    classDef out fill:#22C55E,stroke:#BBF7D0,color:#052E16,stroke-width:2px;
```

这张图表达了项目的核心逻辑：**图片处理层负责把原图变成低分辨率像素，拼豆处理层负责把像素匹配到色卡，预览层负责把矩阵渲染成立体拼豆，导出层负责把结果沉淀成可制作文件**。每一层职责清晰，可独立替换。

---

## 4. 核心图片处理流程：从像素到拼豆

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Inter, Microsoft YaHei, sans-serif", "background": "#020617", "primaryTextColor": "#F8FAFC", "lineColor": "#CBD5E1"}}}%%
flowchart LR
    P1[1 上传图片<br/>JPG/PNG/WebP]:::p1 --> P2[2 EXIF 方向修正<br/>避免手机照片旋转]:::p2
    P2 --> P3[3 大图压缩<br/>最长边 ≤ 2048px]:::p3
    P3 --> P4[4 裁剪<br/>1:1 / 4:3 / 16:9 等]:::p4
    P4 --> P5[5 参数调整<br/>亮度/对比度/饱和度/色温]:::p5
    P5 --> P6[6 滤镜预设<br/>黑白/糖果色/马卡龙/复古]:::p6
    P6 --> P7[7 区域平均采样<br/>缩放到拼豆网格]:::p7
    P7 --> P8[8 颜色量化<br/>Median Cut 减色]:::p8
    P8 --> P9[9 色卡匹配<br/>CIEDE2000 Lab 色差]:::p9
    P9 --> P10[10 抖动可选<br/>Floyd-Steinberg]:::p10
    P10 --> P11[11 小区域清理<br/>合并孤立拼豆]:::p11
    P11 --> P12[12 统计 + 渲染<br/>矩阵 / 统计 / 预览]:::p12

    classDef p1 fill:#FB923C,stroke:#FFEDD5,color:#111827,stroke-width:2px;
    classDef p2 fill:#A855F7,stroke:#F3E8FF,color:#FFFFFF,stroke-width:2px;
    classDef p3 fill:#06B6D4,stroke:#CFFAFE,color:#083344,stroke-width:2px;
    classDef p4 fill:#84CC16,stroke:#ECFCCB,color:#1A2E05,stroke-width:2px;
    classDef p5 fill:#3B82F6,stroke:#DBEAFE,color:#FFFFFF,stroke-width:2px;
    classDef p6 fill:#EC4899,stroke:#FCE7F3,color:#FFFFFF,stroke-width:2px;
    classDef p7 fill:#22C55E,stroke:#DCFCE7,color:#052E16,stroke-width:2px;
    classDef p8 fill:#EAB308,stroke:#FEF3C7,color:#111827,stroke-width:2px;
    classDef p9 fill:#9B5DE5,stroke:#EDE9FE,color:#FFFFFF,stroke-width:2px;
    classDef p10 fill:#00B4D8,stroke:#CFFAFE,color:#083344,stroke-width:2px;
    classDef p11 fill:#F77F00,stroke:#FED7AA,color:#111827,stroke-width:2px;
    classDef p12 fill:#22C55E,stroke:#DCFCE7,color:#052E16,stroke-width:2px;
```

这条流程链是本项目和「CSS 像素化滤镜」最大的区别。普通图片转拼豆工具通常只是把图片缩小再放大，中间色全靠浏览器插值，颜色对不上拼豆色卡。本项目在每个环节都做了真实处理：

- **EXIF 修正**：手机拍的照片可能带方向信息，不修正会导致裁剪和预览旋转
- **区域平均采样**：缩小时计算原图对应区域所有像素的平均色，而不是只读取左上角单个像素
- **颜色量化**：先用 Median Cut 把图片减到用户设置的最大颜色数，再匹配色卡
- **CIEDE2000 匹配**：在 Lab 色彩空间计算色差，比 RGB 欧氏距离更符合人眼感知
- **小区域清理**：自动合并只有 1-2 颗的孤立颜色区域，减少实际制作烦恼

---

## 5. 颜色匹配算法：从 RGB 到 CIEDE2000

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Inter, Microsoft YaHei, sans-serif", "background": "#111827", "primaryTextColor": "#F9FAFB", "lineColor": "#9CA3AF"}}}%%
flowchart LR
    subgraph IN[输入]
        SRC[原图像素 RGB]:::src
        PAL[88 色拼豆色卡]:::pal
    end

    subgraph CV[色彩空间转换]
        RGB1[RGB → XYZ]:::cv
        XYZ[XYZ → Lab]:::cv
        RGB2[色卡 RGB → Lab]:::cv
        CACHE[预构建 Lab 缓存]:::cv
    end

    subgraph M[色差计算 4 种算法]
        A1[RGB 欧氏距离]:::m
        A2[加权 RGB 距离]:::m
        A3[Lab 欧氏距离]:::m
        A4[CIEDE2000<br/>默认推荐]:::m
    end

    subgraph OUT[输出]
        BEST[最接近色卡颜色]:::out
        ID[色号 / 名称 / HEX]:::out
        MATRIX[写入 BeadCell 矩阵]:::out
    end

    SRC --> RGB1 --> XYZ
    PAL --> RGB2 --> CACHE
    XYZ --> A1
    XYZ --> A2
    XYZ --> A3
    XYZ --> A4
    CACHE --> A1
    CACHE --> A2
    CACHE --> A3
    CACHE --> A4
    A4 --> BEST
    BEST --> ID --> MATRIX

    classDef src fill:#38BDF8,stroke:#E0F2FE,color:#082F49,stroke-width:2px;
    classDef pal fill:#EC4899,stroke:#FBCFE8,color:#FFFFFF,stroke-width:2px;
    classDef cv fill:#6366F1,stroke:#E0E7FF,color:#FFFFFF,stroke-width:2px;
    classDef m fill:#F59E0B,stroke:#FEF3C7,color:#111827,stroke-width:2px;
    classDef out fill:#22C55E,stroke:#DCFCE7,color:#052E16,stroke-width:2px;
```

### 5.1 为什么不用 RGB 距离

RGB 距离在数学上简单，但不符合人眼感知。例如 `(255,0,0)` 纯红和 `(255,1,1)` 几乎是同一颜色，但 RGB 距离是 `√2 ≈ 1.41`；而 `(255,0,0)` 纯红和 `(0,255,0)` 纯绿是截然不同的颜色，RGB 距离却是 `√(255²+255²) ≈ 360.6`。人眼对绿色更敏感，对蓝色较不敏感，RGB 距离无法体现这种差异。

### 5.2 Lab 色彩空间

Lab 色彩空间是设计来近似人眼视觉的：

- **L**：明度（0 黑 → 100 白）
- **a**：红绿轴（负值绿 → 正值红）
- **b**：黄蓝轴（负值蓝 → 正值黄）

在 Lab 空间中，欧氏距离和人眼感知的色差相关性更高。

### 5.3 CIEDE2000

CIEDE2000 是 CIE（国际照明委员会）在 2000 年发布的色差公式，是目前工业界最精确的色差模型之一。它在 Lab 基础上加入了明度、色度、色相的加权补偿和旋转项，对人眼感知的色差拟合度最高。本项目默认使用 CIEDE2000，同时也提供 RGB / 加权 RGB / Lab 三种算法供对比。

---

## 6. 拼豆渲染：从矩阵到立体拼豆

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Inter, Microsoft YaHei, sans-serif", "background": "#0F172A", "primaryTextColor": "#F8FAFC", "lineColor": "#94A3B8"}}}%%
flowchart LR
    MATRIX[BeadCell 矩阵<br/>width × height]:::matrix

    subgraph S[Sprite 预渲染缓存]
        GEN[每种颜色生成<br/>64×64 离屏 Canvas]:::sprite
        CACHE[缓存到 Map<br/>避免重复绘制]:::sprite
    end

    subgraph D[单颗拼豆 6 层绘制]
        L1[1 底部投影<br/>模拟立体阴影]:::layer
        L2[2 径向渐变主体<br/>中心亮边缘暗]:::layer
        L3[3 边缘暗圈<br/>圆柱侧面]:::layer
        L4[4 中心孔洞<br/>中空结构]:::layer
        L5[5 左上高光<br/>塑料反光]:::layer
        L6[6 右下反光<br/>立体感]:::layer
    end

    subgraph R[三种渲染模式]
        R1[真实拼豆<br/>默认 2.5D]:::mode
        R2[简化圆点<br/>纯色圆形]:::mode
        R3[像素方块<br/>方形色块]:::mode
    end

    OUT[Canvas 高清渲染<br/>devicePixelRatio]:::out

    MATRIX --> GEN --> CACHE
    CACHE --> L1
    L1 --> L2 --> L3 --> L4 --> L5 --> L6
    L6 --> R1
    L6 --> R2
    L6 --> R3
    R1 --> OUT

    classDef matrix fill:#38BDF8,stroke:#E0F2FE,color:#082F49,stroke-width:2px;
    classDef sprite fill:#6366F1,stroke:#E0E7FF,color:#FFFFFF,stroke-width:2px;
    classDef layer fill:#F59E0B,stroke:#FEF3C7,color:#111827,stroke-width:2px;
    classDef mode fill:#8B5CF6,stroke:#EDE9FE,color:#FFFFFF,stroke-width:2px;
    classDef out fill:#22C55E,stroke:#DCFCE7,color:#052E16,stroke-width:2px;
```

渲染层是本项目视觉上最关键的部分。普通工具只画方块马赛克，本项目为每颗拼豆绘制 6 层：

1. **底部投影**：拼豆下方的椭圆阴影，模拟立体悬浮感
2. **径向渐变主体**：中心亮、边缘暗，呈现圆柱体塑料质感
3. **边缘暗圈**：圆柱体侧面转折，增强立体感
4. **中心孔洞**：真实拼豆是中空的，用深色渐变模拟孔洞深度
5. **左上高光**：模拟光源从左上方照射的塑料反光
6. **右下反光**：环境光反射，增强圆润感

性能优化：每种颜色预渲染一颗 64×64 的拼豆 sprite 到离屏 Canvas 缓存，主渲染时用 `drawImage` 复用，1728 颗拼豆也能流畅渲染。

---

## 7. 色卡体系：88 色通用拼豆色卡

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Inter, Microsoft YaHei, sans-serif", "background": "#030712", "primaryTextColor": "#F9FAFB", "lineColor": "#9CA3AF"}}}%%
flowchart LR
    subgraph H[H 系 · 黑白灰]
        H1[H1 透明白]:::c
        H2[H2 纯白]:::c
        H3[H3 浅灰]:::c
        H7[H7 纯黑]:::c
    end

    subgraph A[A 系 · 黄色]
        A1[A1 明黄]:::c
        A4[A4 金黄]:::c
        A7[A7 橙黄]:::c
    end

    subgraph B[B 系 · 绿色]
        B3[B3 翠绿]:::c
        B5[B5 深绿]:::c
        B8[B8 森林绿]:::c
    end

    subgraph C[C 系 · 蓝色]
        C5[C5 湖蓝]:::c
        C8[C8 靛蓝]:::c
        C4[C4 宝蓝]:::c
    end

    subgraph D[D 系 · 紫色]
        D6[D6 浅紫罗兰]:::c
        D9[D9 深紫罗兰]:::c
        D7[D7 紫罗兰]:::c
    end

    subgraph E[E 系 · 粉肤色]
        E4[E4 浅肤色]:::c
        E11[E11 肤色]:::c
        E16[E16 阴影肤色]:::c
    end

    subgraph F[F 系 · 红色]
        F4[F4 大红]:::c
        F5[F5 亮红]:::c
        F9[F9 酒红]:::c
    end

    subgraph G[G 系 · 棕色]
        G5[G5 浅咖]:::c
        G7[G7 深咖]:::c
        G6[G6 咖啡]:::c
    end

    PACK[套装规格<br/>24色 / 48色 / 72色 / 全88色]:::pack

    H --> PACK
    A --> PACK
    B --> PACK
    C --> PACK
    D --> PACK
    E --> PACK
    F --> PACK
    G --> PACK

    classDef c fill:#2563EB,stroke:#BFDBFE,color:#FFFFFF,stroke-width:2px;
    classDef pack fill:#EC4899,stroke:#FBCFE8,color:#FFFFFF,stroke-width:3px;
```

色卡采用真实拼豆色号体系：**字母代表色系 + 数字代表深浅**。

| 色系 | 说明 | 典型色号 |
|---|---|---|
| H | 黑白灰基础色 | H1 透明白、H2 纯白、H7 纯黑 |
| A | 黄色系 | A1 明黄、A4 金黄、A7 橙黄 |
| B | 绿色系 | B3 翠绿、B5 深绿、B8 森林绿 |
| C | 蓝色系 | C5 湖蓝、C8 靛蓝、C4 宝蓝 |
| D | 紫色系 | D6 浅紫罗兰、D9 深紫罗兰 |
| E | 粉色/肤色系 | E4 浅肤色、E11 肤色、E16 阴影肤色 |
| F | 红色系 | F4 大红、F5 亮红、F9 酒红 |
| G | 棕色系 | G5 浅咖、G7 深咖、G6 咖啡 |

每个颜色带 `pack` 字段标记属于哪些套装，对应市面常见成品色卡包：**买 24 色包选 24 色，买 48 色包选 48 色，直接开拼，不用手动挑色**。

---

## 8. 核心技术选型

| 模块 | 选型 | 在项目中的作用 |
|---|---|---|
| React 19 | 前端框架 | 组件化开发，状态管理 |
| TypeScript | 类型系统 | 全量类型定义，避免运行时错误 |
| Vite 8 | 构建工具 | 开发热更新，生产构建 |
| Tailwind CSS 3 | 样式框架 | 原子化样式，快速布局 |
| HTML Canvas | 图像处理 | 裁剪、调整、滤镜、缩放、拼豆渲染 |
| react-easy-crop | 裁剪组件 | 图片裁剪、比例选择、旋转 |
| Lucide React | 图标库 | UI 图标 |
| CIEDE2000 | 色差算法 | Lab 色彩空间精确匹配 |
| Median Cut | 颜色量化 | 减色到用户设置的最大颜色数 |
| Floyd-Steinberg | 抖动算法 | 改善渐变细节 |
| devicePixelRatio | 高清渲染 | 预览和导出不模糊 |

---

## 9. 项目目录结构

```text
bead-workshop/
├── README.md
├── package.json
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
├── index.html
└── src/
    ├── App.tsx                    # 主组件，三栏布局，状态管理，核心转换 pipeline
    ├── main.tsx                   # 入口
    ├── index.css                  # 全局样式
    ├── components/
    │   ├── ImageUploader.tsx      # 拖拽/点击上传，20MB 校验
    │   ├── CropPanel.tsx          # react-easy-crop 裁剪，6 种比例，旋转
    │   ├── ImageEditor.tsx        # 亮度/对比度/饱和度/锐化/模糊/色温 + 10 种滤镜
    │   ├── BeadPreview.tsx        # Canvas 高清渲染，2.5D 立体拼豆，悬停信息
    │   ├── ResolutionPanel.tsx    # 按宽度/拼豆板/总数三种模式
    │   ├── PalettePanel.tsx       # 色卡管理，彩色卡片墙，替换，搜索
    │   └── ExportPanel.tsx        # PNG/网格 PNG/分页图/CSV/JSON/制作清单
    ├── utils/
    │   ├── imageProcessing.ts     # EXIF 修正，压缩，裁剪，调整，滤镜，区域采样
    │   ├── colorMatching.ts       # RGB→Lab，RGB/加权RGB/Lab/CIEDE2000 四种匹配
    │   ├── colorQuantization.ts   # Median Cut 量化
    │   └── exportUtils.ts         # 各类导出工具，带色号 + 颜色统计图例
    ├── data/
    │   └── beadColors.ts          # 88 色通用拼豆色卡
    └── types/
        └── index.ts               # 所有类型定义
```

---

## 10. 功能完成清单

### 第一阶段：核心 MVP

- [x] React + TypeScript + Vite + Tailwind 项目
- [x] 图片上传（拖拽 + 点击 + 校验）
- [x] react-easy-crop 裁剪
- [x] 网格宽度设置 + 自动计算高度
- [x] 区域平均采样缩放
- [x] Lab 色卡匹配
- [x] Canvas 拼豆预览（devicePixelRatio 高清）
- [x] 颜色数量统计
- [x] PNG 导出

### 第二阶段：图片处理

- [x] 亮度/对比度/饱和度/锐化/模糊/色温
- [x] 10 种滤镜（黑白/高对比黑白/糖果色/马卡龙/复古/暖色/冷色/像素游戏/高饱和）
- [x] 颜色数量限制（Median Cut 量化）
- [x] Lab + CIEDE2000 色差匹配

### 第三阶段：制作功能

- [x] Floyd-Steinberg 抖动
- [x] 零散颜色清理（2-5 颗最小区域）
- [x] 颜色替换
- [x] 损耗比例（0/3/5/10/自定义）
- [x] CSV 导出（UTF-8 BOM，Excel 中文不乱码）
- [x] 带编号网格图
- [x] 分页制作图（29×29）
- [x] 项目 JSON 导出
- [x] 制作清单 txt

### 第四阶段：立体预览与交互

- [x] 2.5D 真实拼豆渲染（圆柱体 + 孔洞 + 高光 + 阴影）
- [x] 三种渲染模式（真实拼豆 / 简化圆点 / 像素方块）
- [x] 彩色卡片墙统计（色号 ×数量）
- [x] 点击颜色卡片高亮对应拼豆
- [x] 悬停预高亮 + Tooltip
- [x] 拼豆预览底部色号图例
- [x] 88 色通用色卡 + 24/48/72 色套装选择

---

## 11. 验收测试

| 测试 | 预期 | 实现 |
|---|---|---|
| 测试一 | 1:1 裁剪 + 宽度 48 → 48×48 = 2304 颗 | ✅ `gridHeight = round(48/1) = 48` |
| 测试二 | 4:3 + 宽度 48 → 48×36 = 1728 颗 | ✅ `gridHeight = round(48/(4/3)) = 36` |
| 测试三 | 黑白滤镜 + 4 色 | ✅ 滤镜在量化前应用，maxColors=4 |
| 测试四 | 禁用颜色后重新计算 | ✅ `enabledPaletteIds` 控制 `buildPaletteCache` |
| 测试五 | 5mm + 48×36 → 24×18 cm | ✅ `48*5/10=24, 36*5/10=18` |
| 测试六 | CSV 数量和 = 总数，中文不乱码 | ✅ BOM + 矩阵统计 |
| 测试七 | 真实拼豆外观（圆柱体+孔洞+高光+阴影） | ✅ 6 层绘制 |
| 测试八 | 点击颜色卡片高亮对应拼豆 | ✅ globalAlpha 隔离 |
| 测试九 | 颜色数量总和 = 拼豆总数 | ✅ 矩阵实时统计 |
| 测试十 | 彩色卡片换行排列 | ✅ flex-wrap |

---

## 12. 快速开始

### 12.1 安装依赖

```bash
cd bead-workshop
npm install
```

### 12.2 开发模式

```bash
npm run dev
```

打开 http://localhost:5173 即可使用。

### 12.3 生产构建

```bash
npm run build
```

构建产物在 `dist/` 目录，纯静态文件，可部署到任意静态托管平台。

### 12.4 预览构建产物

```bash
npm run preview
```

---

## 13. 部署

### 13.1 魔搭创空间（Static HTML）

已部署到魔搭创空间：https://www.modelscope.cn/studios/Drpeng/image-to-bead-pattern

```bash
# vite.config.ts 设置 base: './' 支持子路径部署
git clone https://www.modelscope.cn/studios/Drpeng/image-to-bead-pattern.git
cp -r dist/* image-to-bead-pattern/
cd image-to-bead-pattern
git add . && git commit -m "deploy" && git push
```

### 13.2 GitHub Pages

```bash
npm run build
# 把 dist/ 目录推送到 gh-pages 分支
```

### 13.3 Vercel / Netlify

直接导入仓库，构建命令 `npm run build`，输出目录 `dist`。

---

## 14. 开发难点与解决方案

### 14.1 难点一：颜色匹配不准

**问题**：初期使用 RGB 欧氏距离匹配，结果颜色偏差大，肤色偏红、天空偏紫。

**原因**：RGB 空间不符合人眼感知，相同 RGB 距离的颜色，人眼看到的差异可能完全不同。

**解决**：改用 Lab 色彩空间 + CIEDE2000 色差公式。CIEDE2000 是 CIE 在 2000 年发布的色差模型，加入了明度、色度、色相的加权补偿和旋转项，对人眼感知的色差拟合度最高。同时预构建色卡 Lab 缓存，避免每次匹配重复转换。

### 14.2 难点二：大图片卡顿

**问题**：上传 4000×3000 手机原图后，参数拖动明显卡顿。

**原因**：每次调整都在原图尺寸 Canvas 上操作，4000×3000 = 1200 万像素，每像素 4 字节 = 48MB，遍历一次就要几百毫秒。

**解决**：上传时先压缩到最长边 2048px，参数拖动用 debounce 200ms，颜色匹配预构建 Lab 缓存。

### 14.3 难点三：拼豆看起来像马赛克

**问题**：初期用方形色块渲染，用户反馈「不像拼豆，像马赛克贴图」。

**原因**：真实拼豆是圆柱体，有中空孔洞、高光、阴影，方形色块无法体现。

**解决**：为每颗拼豆绘制 6 层：底部投影、径向渐变主体、边缘暗圈、中心孔洞、左上高光、右下反光。每种颜色预渲染 64×64 sprite 缓存，主渲染用 `drawImage` 复用，1728 颗拼豆也能流畅渲染。

### 14.4 难点四：零散拼豆过多

**问题**：生成的拼豆图里有很多只有 1-2 颗的孤立颜色，实际制作时买一包只用了 1 颗，浪费。

**解决**：实现 `cleanupSmallRegions` 函数，用户可设置最小连续区域（2-5 颗），小于阈值的区域被替换为周围出现次数最多或色差最小的颜色。

### 14.5 难点五：CSV 中文乱码

**问题**：Excel 打开 CSV 中文显示乱码。

**原因**：Excel 默认用 GBK 解码 CSV，但项目输出 UTF-8。

**解决**：CSV 开头加 UTF-8 BOM（`\uFEFF`），Excel 会自动识别为 UTF-8。

---

## 15. 当前限制与后续优化

1. **Web Worker**：颜色匹配可迁移到 Web Worker，避免大网格转换时界面卡顿
2. **更多色卡**：支持导入 Artkal / Perler / Hama 等具体品牌色卡
3. **移动端优化**：当前三栏布局在小屏改为分页标签，可进一步优化触控体验
4. **拼豆板背景**：真实拼豆板网格点背景可更精细
5. **3D 预览**：用 Three.js 实现真正 3D 拼豆板预览
6. **AI 抠图**：集成前端 AI 模型，自动去除背景
7. **分享图纸**：生成分享链接，他人可直接查看拼豆图纸

---

## 16. 技术栈版本

| 依赖 | 版本 |
|---|---|
| React | 19.2.8 |
| TypeScript | 6.0.2 |
| Vite | 8.2.0 |
| Tailwind CSS | 3.4.19 |
| react-easy-crop | 6.2.3 |
| lucide-react | 1.28.0 |

---

## 17. License

Apache License 2.0. See `LICENSE` for details.

---

## 18. 致谢

- 拼豆色号体系参考真实拼豆色卡命名规范
- CIEDE2000 色差公式参考 CIE TC 1-47 技术报告
- Floyd-Steinberg 抖动算法参考 IEEE 经典论文
- react-easy-crop 提供优秀的图片裁剪组件
- Tailwind CSS 提供高效的样式开发体验
