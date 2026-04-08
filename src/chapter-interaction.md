# 第六章：交互功能场景实战

### 6.1 场景一：悬停查看详情

**需求**：鼠标悬停在数据点上，显示详细信息。

**实现**：

```python
from bokeh.models import HoverTool, ColumnDataSource

source = ColumnDataSource(data={
    'x': [1, 2, 3, 4, 5],
    'y': [2, 5, 8, 2, 7],
    'product': ['A', 'B', 'C', 'D', 'E'],
    'sales': [100, 200, 150, 80, 250],
})

p = figure(tools="", width=600, height=400)
p.circle('x', 'y', source=source, size=15)

# 添加悬停工具
hover = HoverTool(tooltips=[
    ("产品", "@product"),
    ("销量", "@sales{0,0}"),  # 千分位格式
    ("坐标", "(@x, @y)"),
])
p.add_tools(hover)
```

**高级悬停模板**：

```python
hover = HoverTool(tooltips="""
    <div style="background: #333; color: white; padding: 10px; border-radius: 5px;">
        <h3>@product</h3>
        <p>销量: @sales{0,0}</p>
        <p>占比: @percent{0.0%}</p>
    </div>
""")
```

### 6.2 场景二：选择联动

**需求**：在图表A中选择数据点，图表B高亮显示对应数据。

**实现**：

```python
from bokeh.models import ColumnDataSource
from bokeh.layouts import row

# 共享数据源
source = ColumnDataSource(data={
    'x': [1, 2, 3, 4, 5],
    'y': [2, 5, 8, 2, 7],
    'category': ['A', 'B', 'C', 'D', 'E'],
})

# 图表1
p1 = figure(tools="box_select,lasso_select", width=400, height=400)
p1.circle('x', 'y', source=source, size=15,
    selection_color="red", nonselection_color="gray")

# 图表2 - 使用相同数据源
p2 = figure(width=400, height=400)
p2.circle('x', 'y', source=source, size=15,
    selection_color="red", nonselection_color="gray")

# 选择自动联动（因为共享数据源）
show(row(p1, p2))
```

### 6.3 场景三：动态控制

**需求**：通过滑块控制显示的数据范围。

**CustomJS实现（纯前端）**：

```python
from bokeh.models import Slider, CustomJS

source = ColumnDataSource(data={
    'x': list(range(100)),
    'y': [i**0.5 for i in range(100)],
})

p = figure(width=600, height=400)
p.line('x', 'y', source=source)

slider = Slider(start=0, end=99, value=99, title="显示点数")

# JavaScript回调
slider.js_on_change('value', CustomJS(args=dict(source=source), code="""
    const data = source.data;
    const n = cb_obj.value;
    source.change.emit();
"""))

show(column(slider, p))
```

### 6.4 场景四：点击事件

**需求**：点击数据点，显示详细信息面板。

**实现**：

```python
from bokeh.models import TapTool, CustomJS

source = ColumnDataSource(data={
    'x': [1, 2, 3, 4, 5],
    'y': [2, 5, 8, 2, 7],
    'name': ['A', 'B', 'C', 'D', 'E'],
    'info': ['详情A', '详情B', '详情C', '详情D', '详情E'],
})

p = figure(tools="tap", width=600, height=400)
renderers = p.circle('x', 'y', source=source, size=20)

# 点击回调
tap = p.select(type=TapTool)
tap.callback = CustomJS(args=dict(source=source), code="""
    const indices = source.selected.indices;
    if (indices.length > 0) {
        const idx = indices[0];
        alert('选中: ' + source.data['name'][idx] + '\\n' + source.data['info'][idx]);
    }
""")
```

### 6.5 工具详解

**工具分类**：

| 类别 | 工具                                           | 说明     |
| ---- | ---------------------------------------------- | -------- |
| 导航 | PanTool, WheelZoomTool, BoxZoomTool            | 平移缩放 |
| 选择 | BoxSelectTool, LassoSelectTool, PolySelectTool | 区域选择 |
| 检查 | HoverTool, CrosshairTool, InspectTool          | 数据检查 |
| 编辑 | PointDrawTool, BoxEditTool, PolyDrawTool       | 数据编辑 |
| 操作 | ResetTool, SaveTool, UndoTool, RedoTool        | 操作工具 |

**添加工具**：

```python
# 方式1：字符串
p = figure(tools="pan,wheel_zoom,box_zoom,reset,save")

# 方式2：工具对象
from bokeh.models import HoverTool, BoxSelectTool
p = figure(tools=[HoverTool(), BoxSelectTool()])

# 方式3：动态添加
p.add_tools(HoverTool(tooltips=[("x", "@x")]))
```

**配置工具**：

```python
from bokeh.models import BoxSelectTool

p = figure(tools="box_select")
box_select = p.select(type=BoxSelectTool)
box_select.dimensions = "width"  # 只能水平选择
box_select.select_every_mousemove = False
```

### 6.6 链接轴与链接刷选

**链接轴（共享坐标轴）**：

```python
# 共享x轴
p1 = figure(width=400, height=300)
p2 = figure(width=400, height=300, x_range=p1.x_range)  # 共享x轴

# 现在缩放p1，p2会同步
```

**链接刷选（共享数据源）**：

```python
source = ColumnDataSource(data={...})

p1 = figure()
p1.circle('x', 'y', source=source)

p2 = figure()
p2.circle('a', 'b', source=source)  # 同一数据源

# 选择任一图表，另一个同步高亮
```

### 6.7 CustomJS 回调

**基础 CustomJS 回调**：

```python
from bokeh.models import CustomJS, Slider

slider = Slider(start=0, end=10, value=1, title="Size")

# 定义 JavaScript 回调
callback = CustomJS(args=dict(source=source), code="""
    const data = source.data;
    const size = cb_obj.value;
    data['size'] = data['size'].map(() => size);
    source.change.emit();
""")

slider.js_on_change('value', callback)
```

**Python 回调（Bokeh Server）**：

```python
from bokeh.models import Slider

def update_data(attr, old, new):
    # Python 回调函数
    source.data = compute_new_data(new)

slider = Slider(start=0, end=10, value=1)
slider.on_change('value', update_data)
```

### 6.8 自定义工具

```python
from bokeh.models import CustomAction

custom_action = CustomAction(
    name="Custom Action",
    callback=CustomJS(code="console.log('Custom action triggered')")
)
p.add_tools(custom_action)
```

---
