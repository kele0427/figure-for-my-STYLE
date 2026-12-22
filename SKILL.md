---
name: pepsin-origin-figures
description: 按 Pepsin & THC 系列 Origin 源图的字体、色序和轴框制作论文图。用于从 CSV 批量绘制紫外、荧光、CD、分子动力学、拟合对照和酶活／静电势柱状图，生成可编辑 Origin 工程或 Matplotlib 拼图。
---

# Pepsin & THC 论文绘图

1. 在 [样式来源](references/source-style.md) 中选择与用户指定图型或修订版本匹配的预设。以 [styles.json](assets/styles.json) 为配色和尺寸的唯一配置。
2. 准备 UTF-8 CSV 和声明图号、数据列、轴标题、单位、系列顺序及输出尺寸的 JSON。单图从 [demo-origin.json](examples/demo-origin.json) 改起。拼图与 inset 从 [demo-panels.json](examples/demo-panels.json) 改起。示例数据为合成数据。
3. 运行 [figure.py](scripts/figure.py)。需要可编辑工作表和图页时用 Origin 后端。需要多面板、插图或跨平台导出时用 Matplotlib 后端。
4. 检查实际导出图的字体、标注单位、图例顺序和误差列，确认 PNG 尺寸或矢量输出。以用户提供的数值和统计注释为准，保留缺失值，并用单独列传入已有的拟合曲线。

## 运行

进入本 Skill 目录，使用 Python 3.10 或更新版本。各后端可独立安装。

```powershell
python -m pip install matplotlib
python scripts/figure.py examples/demo-panels.json --out result-mpl

python -m pip install originpro
python scripts/figure.py examples/demo-origin.json --backend origin --out result-origin
```

Origin 后端使用 Windows 上已安装、可启动的 Origin，在外部 Python 中运行。每个图生成独立 `.opju`，包含工作表与图页。两个后端均支持 `--formats png pdf svg`，Origin 可加 `opju`。PNG 默认 600 dpi。相同输出目录内的同名结果会被替换。

## 数据与排版

| 字段 | 填写方式 |
| --- | --- |
| `figures[].name` | 输出文件名，使用英文字母、数字、连字符或下划线 |
| `panels[].csv`, `x` | CSV 路径相对 JSON 文件，`x` 填列名。柱图 X 列用类别或箱中心标签 |
| `preset`, `series` | 预设名及 `[{"y":"mean","label":"Control","error":"sd"}]` 等。给定系列顺序决定色序。空白 Y 或误差单元表示缺失值 |
| `kind`, `color` | 线类预设可混用 `line`、`scatter`、`line-symbol`。用 `#RRGGBB` 覆盖具体系列颜色 |
| `marker`, `open_marker`, `linestyle` | 标记可用 `o s ^ v D`，空心用 `true`，线型可用 `- -- : -.` |
| `xlabel`, `ylabel`, `xlim`, `ylim` | 轴标题、单位与上下限。柱图类别位置从 1 开始。显示数值下标可用 Unicode，例如 `F₀/F` |
| `legend`, `legend_loc`, `tag` | 图例开关、位置和面板字母。两个后端通用位置为 `upper right`、`upper left`、`lower right`、`lower left` |
| `size_mm`, `columns`, `inset` | 设置整页尺寸、列数和子图。单图默认 90 × 69 mm。内嵌图填写一个 panel 和归一化 `bounds`，顺序为左、下、宽、高 |

Python 命令覆盖常用二维图。Origin 后端每页一个二维面板。拼图与 inset 的配置由 Matplotlib 渲染。误差值直接取 CSV 指定列，统计星号、轴断点和实验注释按对应成稿核对后添加。

## Origin 3D 曲面

[surface.py](scripts/surface.py) 可将规则 Z 矩阵绘入从源工程导出的 `.otpu` 模板。选择 `fluorescence` 或 `free-energy`。CSV 无表头，每列对应一个 X 网格点，每行对应一个 Y 网格点，行列内等距，`--extent` 用实际网格的首末 X 和首末 Y。示例矩阵为合成数据。Origin 里可编辑色标、轴范围和视角。

```powershell
python -m pip install originpro numpy
python scripts/surface.py examples/surface-grid.csv --preset free-energy --extent -4 4 -4 4 --out result-origin/free-energy.opju --preview
```
