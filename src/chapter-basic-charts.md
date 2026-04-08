# 第三章：基础图表类型

### 3.1 散点图：从简单到复杂

**最简单的散点图**：

```python
from bokeh.plotting import figure, show

p = figure(title="基础散点图", width=600, height=400)
p.circle([1, 2, 3, 4, 5], [2, 5, 8, 2, 7])
show(p)
```

**添加基本样式**：

```python
p = figure(title="带样式的散点图")
p.circle([1, 2, 3, 4, 5], [2, 5, 8, 2, 7],
    size=15,                # 点大小
    color="navy",           # 颜色
    alpha=0.6,              # 透明度
)
```

**数据驱动样式**：

```python
from bokeh.models import ColumnDataSource

source = ColumnDataSource(data={
    'x': [1, 2, 3, 4, 5],
    'y': [2, 5, 8, 2, 7],
    'size': [10, 20, 30, 15, 25],      # 大小列
    'color': ['red', 'blue', 'green', 'orange', 'purple']  # 颜色列
})

p = figure(title="数据驱动样式")
p.circle('x', 'y', source=source,
    size='size',            # 从数据读取大小
    color='color',          # 从数据读取颜色
    alpha=0.6,
)
```

**颜色映射**：

```python
from bokeh.transform import linear_cmap
from bokeh.palettes import Viridis256

source = ColumnDataSource(data={
    'x': [1, 2, 3, 4, 5],
    'y': [2, 5, 8, 2, 7],
    'value': [10, 30, 50, 70, 90]  # 用于映射的值
})

# 线性颜色映射
color_mapper = linear_cmap('value', Viridis256, low=10, high=90)

p = figure(title="颜色映射")
p.circle('x', 'y', source=source,
    size=20,
    fill_color=color_mapper,
    line_color="black",
)

# 添加颜色条
from bokeh.models import ColorBar
color_bar = ColorBar(color_mapper=color_mapper['transform'], width=8)
p.add_layout(color_bar, 'right')
```

**不同散点类型对比**：

| 类型   | 方法         | 形状 | 适用场景   |
| ------ | ------------ | ---- | ---------- |
| 圆形   | `circle()`   | ●    | 通用散点图 |
| 方形   | `square()`   | ■    | 类别标记   |
| 菱形   | `diamond()`  | ◆    | 重点标记   |
| 三角形 | `triangle()` | ▲    | 方向指示   |
| 十字   | `cross()`    | ✚    | 特殊标记   |

**示例**：

```python
p = figure(width=800, height=300)
p.circle([1], [1], size=20, legend_label="circle")
p.square([2], [1], size=20, legend_label="square")
p.diamond([3], [1], size=20, legend_label="diamond")
p.triangle([4], [1], size=20, legend_label="triangle")
p.cross([5], [1], size=20, legend_label="cross")
p.legend.location = "top_right"
```

### 3.2 折线图与多系列

**基础折线图**：

```python
p = figure(title="销售趋势", x_axis_label="月份", y_axis_label="销量")
p.line([1, 2, 3, 4, 5, 6], [100, 120, 115, 140, 160, 180],
    line_width=2,
    line_color="navy",
)
```

**多系列对比**：

```python
source = ColumnDataSource(data={
    'month': [1, 2, 3, 4, 5, 6],
    'product_a': [100, 120, 115, 140, 160, 180],
    'product_b': [80, 95, 110, 105, 130, 145],
})

p = figure(title="产品销量对比")
p.line('month', 'product_a', source=source, 
    line_width=2, line_color="blue", legend_label="产品A")
p.line('month', 'product_b', source=source, 
    line_width=2, line_color="red", legend_label="产品B")

p.legend.location = "top_left"
p.legend.click_policy = "hide"  # 点击图例隐藏/显示
```

**带数据点的折线图**：

```python
p = figure(title="带标记的折线图")
p.line([1, 2, 3, 4, 5], [2, 5, 8, 2, 7], line_width=2, line_color="navy")
p.circle([1, 2, 3, 4, 5], [2, 5, 8, 2, 7], size=10, fill_color="navy")
```

**阶梯图**：

```python
p = figure(title="阶梯图")
p.step([1, 2, 3, 4, 5], [2, 5, 8, 2, 7],
    line_width=2,
    mode="before",  # before, after, center
)
```

**多线条（multi_line）**：

```python
# 绘制多条线（如平行坐标图）
p = figure()
p.multi_line(
    xs=[[1, 2, 3], [1, 2, 3], [1, 2, 3]],  # 每条线的x坐标
    ys=[[1, 2, 1], [2, 3, 2], [3, 4, 3]],  # 每条线的y坐标
    line_color=["red", "green", "blue"],
    line_width=2,
)
```

### 3.3 柱状图

**垂直柱状图（vbar）**：

```python
categories = ['A', 'B', 'C', 'D', 'E']
values = [23, 45, 67, 34, 56]

p = figure(x_range=categories, title="类别销量", height=400)
p.vbar(x=categories, top=values, width=0.6, 
    fill_color="skyblue", line_color="navy")

p.y_range.start = 0  # Y轴从0开始
```

**水平柱状图（hbar）**：

```python
p = figure(y_range=categories, title="类别销量", width=600)
p.hbar(y=categories, right=values, height=0.6,
    fill_color="coral", line_color="darkred")

p.x_range.start = 0
```

**分组柱状图**：

```python
from bokeh.transform import dodge

categories = ['Q1', 'Q2', 'Q3', 'Q4']
data = {
    'category': categories,
    '2022': [100, 120, 140, 160],
    '2023': [110, 135, 155, 180],
}

source = ColumnDataSource(data)

p = figure(x_range=categories, title="季度对比", height=400)

# 使用dodge偏移
p.vbar(x=dodge('category', -0.15, range=p.x_range), top='2022', 
    source=source, width=0.25, fill_color="blue", legend_label="2022")
p.vbar(x=dodge('category', 0.15, range=p.x_range), top='2023', 
    source=source, width=0.25, fill_color="red", legend_label="2023")

p.legend.location = "top_left"
p.y_range.start = 0
```

**堆叠柱状图**：

```python
from bokeh.models import ColumnDataSource
from bokeh.plotting import figure

source = ColumnDataSource(data={
    'category': ['A', 'B', 'C', 'D'],
    'online': [10, 20, 30, 40],
    'offline': [15, 25, 35, 45],
})

p = figure(x_range=['A', 'B', 'C', 'D'], height=400)

p.vbar_stack(['online', 'offline'], x='category', source=source,
    width=0.6, color=["skyblue", "coral"],
    legend_label=["线上", "线下"])

p.legend.location = "top_right"
p.y_range.start = 0
```

### 3.4 直方图

**基础直方图**：

```python
import numpy as np
from bokeh.plotting import figure

data = np.random.randn(1000)
hist, edges = np.histogram(data, bins=30)

p = figure(title="正态分布直方图")
p.quad(top=hist, bottom=0, left=edges[:-1], right=edges[1:],
    fill_color="skyblue", line_color="white", line_width=1)
```

**带密度曲线的直方图**：

```python
from scipy import stats

data = np.random.randn(1000)
hist, edges = np.histogram(data, bins=30, density=True)

# 计算密度曲线
x = np.linspace(-4, 4, 100)
pdf = stats.norm.pdf(x)

p = figure(title="直方图与密度曲线")
p.quad(top=hist, bottom=0, left=edges[:-1], right=edges[1:],
    fill_color="skyblue", fill_alpha=0.5, line_color="white")
p.line(x, pdf, line_width=3, line_color="red")
```

### 3.5 饼图与环形图

**基础饼图**：

```python
from bokeh.plotting import figure
from bokeh.transform import cumsum
from bokeh.palettes import Category20c
import pandas as pd
import numpy as np

data = pd.Series({'A': 30, 'B': 25, 'C': 20, 'D': 15, 'E': 10})
data = data.reset_index(name='value').rename(columns={'index': 'category'})
data['angle'] = data['value'] / data['value'].sum() * 2 * np.pi
data['color'] = Category20c[len(data)]

p = figure(height=350, title="饼图", toolbar_location=None,
           tools="hover", tooltips="@category: @value")

p.wedge(x=0, y=1, radius=0.4,
        start_angle=cumsum('angle', include_zero=True),
        end_angle=cumsum('angle'),
        line_color="white", fill_color='color', source=data)

p.axis.visible = False
p.grid.visible = False
```

**环形图**：

```python
p = figure(width=400, height=400, x_range=(-1.5, 1.5), y_range=(-1.5, 1.5))

# 外环
p.annulus(x=0, y=0, inner_radius=0.5, outer_radius=1.0,
    start_angle=0, end_angle=np.pi*0.6, fill_color="red")
p.annulus(x=0, y=0, inner_radius=0.5, outer_radius=1.0,
    start_angle=np.pi*0.6, end_angle=np.pi*1.4, fill_color="blue")
p.annulus(x=0, y=0, inner_radius=0.5, outer_radius=1.0,
    start_angle=np.pi*1.4, end_angle=np.pi*2, fill_color="green")

p.axis.visible = False
p.grid.visible = False
```

### 3.6 面积图

**基础面积图**：

```python
x = [1, 2, 3, 4, 5]
y1 = [1, 2, 3, 4, 5]
y2 = [0, 1, 2, 3, 4]

p = figure(title="面积图")
p.varea(x=x, y1=y1, y2=y2, fill_color="skyblue", fill_alpha=0.5)
p.line(x, y1, line_width=2, line_color="navy")
```

**堆叠面积图**：

```python
source = ColumnDataSource(data={
    'x': [1, 2, 3, 4, 5],
    'y1': [1, 2, 3, 4, 5],
    'y2': [2, 3, 4, 5, 6],
    'y3': [3, 4, 5, 6, 7],
})

p = figure(title="堆叠面积图")
p.varea_stack(['y1', 'y2', 'y3'], x='x', source=source,
    color=["red", "green", "blue"], alpha=0.6)
```

### 3.7 热力图

**基础热力图**：

```python
import numpy as np

data = np.random.rand(10, 10)

p = figure(title="热力图", width=400, height=400,
    x_range=(0, 10), y_range=(0, 10))

p.image(image=[data], x=0, y=0, dw=10, dh=10, 
    palette="Viridis256")
```

**带坐标轴标签的热力图**：

```python
from bokeh.models import LinearColorMapper, ColorBar
from bokeh.transform import transform

# 数据准备
days = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri']
hours = [f'{h}:00' for h in range(8, 18)]

# 模拟数据
values = np.random.rand(len(days), len(hours))

# 展平数据
data = {
    'day': [d for d in days for _ in hours],
    'hour': hours * len(days),
    'value': values.flatten()
}
source = ColumnDataSource(data)

# 颜色映射
mapper = LinearColorMapper(palette="RdYlGn10", low=0, high=1)

p = figure(title="每周活动热力图",
    x_range=hours, y_range=list(reversed(days)),
    width=800, height=300)

p.rect(x='hour', y='day', width=1, height=1, source=source,
    fill_color=transform('value', mapper), line_color=None)

color_bar = ColorBar(color_mapper=mapper, width=8)
p.add_layout(color_bar, 'right')

p.xaxis.major_label_orientation = math.pi/4
```

### 3.8 箱线图

```python
from bokeh.plotting import figure
from bokeh.models import Whisker, ColumnDataSource

# 数据准备
groups = ['A', 'B', 'C']
q1 = [10, 20, 30]
q2 = [20, 35, 45]
q3 = [30, 50, 60]
whisker_low = [5, 10, 20]
whisker_high = [40, 70, 80]

p = figure(x_range=groups, title="箱线图", height=400)

# 箱体
p.vbar(x=groups, width=0.6, bottom=q1, top=q3, fill_color="skyblue")

# 中位线
p.vbar(x=groups, width=0.6, bottom=q2, top=q2, line_color="black", line_width=3)

# 须线
source = ColumnDataSource(data={
    'x': groups,
    'lower': whisker_low,
    'upper': whisker_high,
})

p.add_layout(Whisker(source=source, base='x', lower='lower', upper='upper',
    level='overlay', line_color="black"))
```

### 3.9 误差条图

```python
from bokeh.plotting import figure
from bokeh.models import ColumnDataSource, Whisker

# 数据准备
x = [1, 2, 3, 4, 5]
y = [2, 5, 8, 2, 7]
y_err = [0.5, 1.0, 0.8, 0.3, 1.2]

source = ColumnDataSource(data={
    'x': x,
    'y': y,
    'upper': [y[i] + y_err[i] for i in range(len(y))],
    'lower': [y[i] - y_err[i] for i in range(len(y))]
})

p = figure(title="带误差条的散点图")
p.circle('x', 'y', source=source, size=10)

# 添加误差条
whisker = Whisker(source=source, base='x', upper='upper', lower='lower')
whisker.upper_head.size = 10
whisker.lower_head.size = 10
p.add_layout(whisker)
```

### 3.10 等高线图

```python
import numpy as np
from bokeh.plotting import figure

# 生成数据
x = np.linspace(-3, 3, 100)
y = np.linspace(-3, 3, 100)
xx, yy = np.meshgrid(x, y)
zz = np.sin(xx) + np.cos(yy)

p = figure(title="等高线图", width=400, height=400)
p.image(image=[zz], x=-3, y=-3, dw=6, dh=6, palette="Viridis256")
```

### 3.11 地理数据可视化

```python
from bokeh.plotting import figure
from bokeh.tile_providers import get_provider, CARTODBPOSITRON

# 创建地图
p = figure(
    x_range=(-2000000, 6000000),
    y_range=(-1000000, 7000000),
    x_axis_type="mercator",
    y_axis_type="mercator"
)

# 添加底图
p.add_tile(get_provider(CARTODBPOSITRON))
```

### 3.12 网络图可视化

**基础网络图**：

```python
from bokeh.models import Plot, Range1d, MultiLine, Circle
from bokeh.models.graphs import NodesAndLinkedEdges
from bokeh.plotting import from_networkx
import networkx as nx

# 创建网络图
G = nx.karate_club_graph()

# 使用 Bokeh 绘制
plot = Plot(width=400, height=400,
            x_range=Range1d(-1.1, 1.1), y_range=Range1d(-1.1, 1.1))

graph_renderer = from_networkx(G, nx.spring_layout, scale=1, center=(0, 0))

plot.renderers.append(graph_renderer)

# 节点样式
graph_renderer.node_renderer.glyph = Circle(size=15, fill_color='skyblue')

# 边样式
graph_renderer.edge_renderer.glyph = MultiLine(line_color='#CCCCCC', line_width=2)

show(plot)
```

**交互式网络图**：

```python
from bokeh.models import HoverTool

# 添加悬停工具
hover = HoverTool(tooltips=[('节点', '@index')])
plot.add_tools(hover)
```

---
