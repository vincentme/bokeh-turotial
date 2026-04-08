# 第二章：核心概念渐进

### 2.1 从数据说起：为什么需要ColumnDataSource？

**场景**：你有一份销售数据，包含产品名、销量、价格三列。

**直觉做法**：直接传数组

```python
p = figure()
p.circle([1,2,3], [10,20,30])  # 简单直接
```

**问题来了**：想悬停显示产品名称？想根据价格设置颜色？直接传数组做不到。

**解决方案**：ColumnDataSource

```python
from bokeh.models import ColumnDataSource, HoverTool
from bokeh.plotting import figure, show

source = ColumnDataSource(
    data={"product": ["A", "B", "C"], "sales": [100, 200, 150], "price": [10, 20, 15]}
)

p = figure()
p.circle("sales", "price", source=source, radius=3.5)

# 现在可以悬停显示产品名了！
hover = HoverTool(tooltips=[("产品", "@product"), ("销量", "@sales")])
p.add_tools(hover)

show(p)
```

**核心理解**：ColumnDataSource是数据容器，让图表"知道"每个点的完整信息。

### 2.2 ColumnDataSource详解

**创建方式**：

```python
from bokeh.models import ColumnDataSource
import pandas as pd

# 方式1：字典创建
source = ColumnDataSource(data={
    'x': [1, 2, 3, 4, 5],
    'y': [2, 5, 8, 2, 7],
    'label': ['A', 'B', 'C', 'D', 'E']
})

# 方式2：从DataFrame创建
df = pd.DataFrame({'x': [1,2,3], 'y': [4,5,6]})
source = ColumnDataSource(df)

# 方式3：从DataFrame指定列
source = ColumnDataSource(df[['x', 'y']])
```

**数据访问与修改**：

```python
# 访问数据
print(source.data)           # 获取所有数据
print(source.data['x'])      # 获取特定列
print(len(source))           # 数据行数

# 添加新列
source.data['z'] = [10, 20, 30, 40, 50]

# 更新数据
source.data = {'x': [1,2], 'y': [3,4]}  # 完全替换

# 流式添加（Bokeh Server中常用）
new_data = {'x': [6], 'y': [9]}
source.stream(new_data)      # 追加数据

# 局部更新
source.patch({'x': [(0, 100)]})  # 将第0行x值改为100
```

**选择状态管理**：

```python
# 获取选中索引
selected_indices = source.selected.indices
print(selected_indices)  # [0, 2, 4]

# 程序设置选择
source.selected.indices = [1, 3]

# 或者使用 Selection 对象
from bokeh.models import Selection
source.selected = Selection(indices=[1, 3])

# 清除选择
source.selected.indices = []
```

### 2.2.5 Document：Bokeh 的容器

**理解 Document**：
Document 是 Bokeh 的顶层容器，所有的图表、控件、数据源都属于一个 Document。

```python
from bokeh.document import Document
from bokeh.plotting import figure

# 创建 Document
doc = Document()

# 创建图表
p = figure()
p.circle([1, 2, 3], [4, 5, 6])

# 将图表添加到 Document
doc.add_root(p)
```

**Document 的作用**：
- 管理所有 Bokeh 对象的生命周期
- 支持 Bokeh Server 的实时更新
- 实现图表的序列化和反序列化

**Bokeh 对象层次**：
```
Document
├── Model (所有 Bokeh 对象的基类)
│   ├── Plot (图表)
│   │   ├── Glyph (图形符号)
│   │   ├── Axis (坐标轴)
│   │   └── Grid (网格)
│   ├── DataSource (数据源)
│   │   └── ColumnDataSource
│   └── Widget (控件)
└── LayoutDOM (布局容器)
    ├── Row
    ├── Column
    └── Tabs
```

### 2.3 Figure：图表的画布

Figure是Bokeh的核心容器，所有图表元素都绘制在Figure上。

**创建Figure**：

```python
from bokeh.plotting import figure

# 基础创建
p = figure()

# 常用参数
p = figure(
    title="图表标题",           # 标题
    width=800,                  # 宽度（像素）
    height=600,                 # 高度（像素）
    x_axis_label="X轴标签",     # X轴标签
    y_axis_label="Y轴标签",     # Y轴标签
    x_range=(0, 100),          # X轴范围
    y_range=(0, 50),           # Y轴范围
    tools="pan,wheel_zoom,box_zoom,reset,save",  # 工具
    toolbar_location="above",   # 工具栏位置
)
```

**坐标轴范围控制**：

```python
from bokeh.models import Range1d, DataRange1d

# 固定范围
p = figure(x_range=Range1d(0, 10), y_range=Range1d(0, 100))

# 数据驱动范围（自动适应数据）
p = figure(x_range=DataRange1d(), y_range=DataRange1d())

# 范围边界
p.x_range.bounds = (0, None)  # 最小值为0，最大不限

# 程序控制范围
p.x_range.start = 0
p.x_range.end = 100
```

**多坐标轴**：

```python
from bokeh.models import LinearAxis

p = figure(y_range=(0, 100))

# 添加右侧Y轴
p.extra_y_ranges = {"right": Range1d(0, 1000)}
p.add_layout(LinearAxis(y_range_name="right"), 'right')

# 使用右侧Y轴绘制
p.circle([1,2,3], [100,200,300], y_range_name="right")
```

### 2.4 Glyphs：图形符号

Glyph是Bokeh中的基本绘图元素，每个Glyph代表一种图形类型。

**理解Glyph的本质**：

```python
# Glyph方法返回GlyphRenderer对象
renderer = p.circle([1,2,3], [4,5,6])
print(type(renderer))  # GlyphRenderer

# 可以通过renderer访问和修改属性
renderer.glyph.size = 20
renderer.glyph.fill_color = "red"
```

**Glyph分类概览**：

| 类别       | Glyph                             | 用途       |
| ---------- | --------------------------------- | ---------- |
| **散点类** | circle, square, diamond, triangle | 数据点分布 |
| **线条类** | line, multi_line, step            | 趋势、路径 |
| **柱状类** | vbar, hbar, quad                  | 类别比较   |
| **面积类** | varea, harea, patch               | 区域填充   |
| **图像类** | image, image_rgba, image_url      | 图像显示   |
| **文本类** | text, label                       | 文字标注   |
| **网络类** | multi_line, segments              | 关系图     |
| **地图类** | tiles, patches                    | 地理可视化 |

### 2.5 视觉属性详解

Bokeh的视觉属性分为三类，控制不同层面的样式：

**Fill Properties（填充属性）**：

```python
p.circle('x', 'y', source=source,
    fill_color="blue",        # 填充颜色
    fill_alpha=0.5,           # 填充透明度
)
```

**Line Properties（线条属性）**：

```python
p.circle('x', 'y', source=source,
    line_color="black",       # 边框颜色
    line_width=2,             # 边框宽度
    line_dash="dashed",       # 虚线样式: solid, dashed, dotted, dashdot
    line_alpha=0.8,           # 线条透明度
)
```

**Text Properties（文本属性）**：

```python
p.text('x', 'y', text='label', source=source,
    text_font="SimHei",       # 字体
    text_font_size="12pt",    # 字号
    text_color="black",       # 颜色
    text_align="center",      # 对齐: left, center, right
    text_baseline="middle",   # 基线: top, middle, bottom
)
```

**颜色指定方式**：

```python
# 颜色名称
fill_color="red"

# 十六进制
fill_color="#FF5733"

# RGB元组
fill_color=(255, 87, 51)

# RGBA元组
fill_color=(255, 87, 51, 0.5)

# 数据驱动（映射）
fill_color='color_column'  # 从数据列读取
```

### 2.6 选择与非选择状态

Bokeh支持根据选择状态显示不同样式：

```python
# 基础设置
renderer = p.circle('x', 'y', source=source, size=15,
    fill_color="blue",
    selection_fill_color="red",      # 选中时颜色
    nonselection_fill_color="gray",  # 未选中时颜色
    nonselection_fill_alpha=0.2,     # 未选中时透明度
)

# 也可以单独设置
renderer.selection_glyph = Circle(fill_color="red", size=20)
renderer.nonselection_glyph = Circle(fill_color="gray", fill_alpha=0.2)
renderer.hover_glyph = Circle(fill_color="yellow", size=18)
```

---
