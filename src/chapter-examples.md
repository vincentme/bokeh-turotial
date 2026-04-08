# 第十章：实战案例

### 10.1 案例一：股票分析仪表板

```python
# stock_dashboard.py
from bokeh.plotting import figure, curdoc
from bokeh.models import (
    ColumnDataSource, Select, DateRangeSlider, HoverTool,
    CrosshairTool, Span, Label, NumeralTickFormatter
)
from bokeh.layouts import column, row
from bokeh.palettes import Category10
import pandas as pd
import numpy as np

# 模拟股票数据
np.random.seed(42)
dates = pd.date_range('2022-01-01', '2023-12-31', freq='D')
n = len(dates)
base_price = 100
prices = base_price + np.random.randn(n).cumsum()
volumes = np.random.randint(1000000, 10000000, n)

df = pd.DataFrame({
    'date': dates,
    'open': prices + np.random.randn(n) * 2,
    'high': prices + np.abs(np.random.randn(n)) * 3,
    'low': prices - np.abs(np.random.randn(n)) * 3,
    'close': prices + np.random.randn(n) * 2,
    'volume': volumes,
})
df['ma5'] = df['close'].rolling(5).mean()
df['ma20'] = df['close'].rolling(20).mean()

source = ColumnDataSource(df)

# K线图
p_candle = figure(x_axis_type="datetime", width=900, height=400,
    title="K线图", tools="pan,wheel_zoom,box_zoom,reset")

# 绘制K线
inc = df.close > df.open
dec = df.open > df.close

p_candle.segment('date', 'high', 'date', 'low', source=source, color="black")
p_candle.vbar('date', width=0.5, bottom='open', top='close', source=source,
    fill_color="red", line_color="black")  # 简化版，实际需区分涨跌

# 均线
p_candle.line('date', 'ma5', source=source, line_color="blue", line_width=1, legend_label="MA5")
p_candle.line('date', 'ma20', source=source, line_color="orange", line_width=1, legend_label="MA20")

# 成交量图
p_vol = figure(x_axis_type="datetime", width=900, height=150,
    title="成交量", x_range=p_candle.x_range)
p_vol.vbar('date', top='volume', source=source, width=0.5, fill_color="skyblue")

# 悬停工具
hover = HoverTool(tooltips=[
    ("日期", "@date{%F}"),
    ("开盘", "@open{0.00}"),
    ("最高", "@high{0.00}"),
    ("最低", "@low{0.00}"),
    ("收盘", "@close{0.00}"),
    ("成交量", "@volume{0,0}"),
], formatters={'@date': 'datetime'})
p_candle.add_tools(hover)

# 十字光标
crosshair = CrosshairTool(dimensions="both")
p_candle.add_tools(crosshair)

# 布局
layout = column(p_candle, p_vol)
curdoc().add_root(layout)
curdoc().title = "股票分析"
```

### 10.2 案例二：实时服务器监控

```python
# monitor.py
from bokeh.plotting import figure, curdoc
from bokeh.models import ColumnDataSource, Div
from bokeh.layouts import column, row, gridplot
from collections import deque
import random
import time

# 配置
MAX_POINTS = 100
UPDATE_INTERVAL = 500  # ms

# 数据存储
times = deque(maxlen=MAX_POINTS)
cpu_data = deque(maxlen=MAX_POINTS)
mem_data = deque(maxlen=MAX_POINTS)
net_data = deque(maxlen=MAX_POINTS)

# 数据源
cpu_source = ColumnDataSource(data={'x': [], 'y': []})
mem_source = ColumnDataSource(data={'x': [], 'y': []})
net_source = ColumnDataSource(data={'x': [], 'y': []})

# 状态卡片
cpu_card = Div(text="<div style='background:#2196F3;padding:20px;border-radius:10px;width:150px;'><h3 style='color:white;margin:0;'>CPU</h3><h1 style='color:white;margin:5px 0;'>0%</h1></div>")
mem_card = Div(text="<div style='background:#4CAF50;padding:20px;border-radius:10px;width:150px;'><h3 style='color:white;margin:0;'>内存</h3><h1 style='color:white;margin:5px 0;'>0%</h1></div>")
net_card = Div(text="<div style='background:#FF9800;padding:20px;border-radius:10px;width:150px;'><h3 style='color:white;margin:0;'>网络</h3><h1 style='color:white;margin:5px 0;'>0 MB/s</h1></div>")

# 图表
cpu_plot = figure(width=400, height=250, title="CPU使用率", tools="pan,wheel_zoom")
cpu_plot.line('x', 'y', source=cpu_source, line_width=2, line_color="#2196F3")
cpu_plot.y_range.start = 0
cpu_plot.y_range.end = 100

mem_plot = figure(width=400, height=250, title="内存使用率", tools="pan,wheel_zoom")
mem_plot.line('x', 'y', source=mem_source, line_width=2, line_color="#4CAF50")
mem_plot.y_range.start = 0
mem_plot.y_range.end = 100

net_plot = figure(width=400, height=250, title="网络流量", tools="pan,wheel_zoom")
net_plot.line('x', 'y', source=net_source, line_width=2, line_color="#FF9800")

# 更新函数
start_time = time.time()

def update():
    t = time.time() - start_time
    
    # 模拟数据
    cpu = random.uniform(20, 80)
    mem = random.uniform(40, 70)
    net = random.uniform(1, 50)
    
    # 更新数据
    times.append(t)
    cpu_data.append(cpu)
    mem_data.append(mem)
    net_data.append(net)
    
    # 更新数据源
    cpu_source.data = {'x': list(times), 'y': list(cpu_data)}
    mem_source.data = {'x': list(times), 'y': list(mem_data)}
    net_source.data = {'x': list(times), 'y': list(net_data)}
    
    # 更新卡片
    cpu_card.text = f"<div style='background:#2196F3;padding:20px;border-radius:10px;width:150px;'><h3 style='color:white;margin:0;'>CPU</h3><h1 style='color:white;margin:5px 0;'>{cpu:.1f}%</h1></div>"
    mem_card.text = f"<div style='background:#4CAF50;padding:20px;border-radius:10px;width:150px;'><h3 style='color:white;margin:0;'>内存</h3><h1 style='color:white;margin:5px 0;'>{mem:.1f}%</h1></div>"
    net_card.text = f"<div style='background:#FF9800;padding:20px;border-radius:10px;width:150px;'><h3 style='color:white;margin:0;'>网络</h3><h1 style='color:white;margin:5px 0;'>{net:.1f} MB/s</h1></div>"
    
    # 滚动x轴
    if t > MAX_POINTS:
        for p in [cpu_plot, mem_plot, net_plot]:
            p.x_range.start = t - MAX_POINTS
            p.x_range.end = t

# 布局
layout = column(
    row(cpu_card, mem_card, net_card),
    gridplot([[cpu_plot, mem_plot], [net_plot, None]])
)

curdoc().add_root(layout)
curdoc().title = "服务器监控"
curdoc().add_periodic_callback(update, UPDATE_INTERVAL)
```

### 10.3 案例三：地理数据可视化

```python
# geo_map.py
from bokeh.plotting import figure, curdoc
from bokeh.models import ColumnDataSource, HoverTool, Select
from bokeh.tile_providers import get_provider, CARTODBPOSITRON
from bokeh.layouts import column
import pandas as pd
import numpy as np

# 经纬度转Web墨卡托
def lonlat_to_web_mercator(lon, lat):
    k = 6378137
    x = lon * (k * np.pi / 180.0)
    y = np.log(np.tan((90 + lat) * np.pi / 360.0)) * k
    return x, y

# 模拟城市数据
cities = pd.DataFrame({
    'name': ['北京', '上海', '广州', '深圳', '成都', '杭州', '武汉', '西安'],
    'lon': [116.4, 121.5, 113.3, 114.1, 104.1, 120.2, 114.3, 108.9],
    'lat': [39.9, 31.2, 23.1, 22.5, 30.7, 30.3, 30.6, 34.3],
    'population': [2154, 2424, 1530, 1303, 1634, 1036, 1121, 1295],
    'gdp': [36102, 38701, 25019, 27670, 17013, 15373, 15616, 10020],
})

# 转换坐标
cities['x'], cities['y'] = lonlat_to_web_mercator(cities['lon'], cities['lat'])

source = ColumnDataSource(cities)

# 地图
tile_provider = get_provider(CARTODBPOSITRON)

p = figure(x_axis_type="mercator", y_axis_type="mercator",
    width=800, height=600, title="中国主要城市分布")

p.add_tile(tile_provider)

# 绘制城市点
p.circle('x', 'y', source=source, size='population',  # 大小映射人口
    fill_color="red", fill_alpha=0.6, line_color="black")

# 悬停
hover = HoverTool(tooltips=[
    ("城市", "@name"),
    ("人口", "@population{0,0}万"),
    ("GDP", "@gdp{0,0}亿"),
])
p.add_tools(hover)

# 设置地图范围（中国区域）
p.x_range.start = 10000000
p.x_range.end = 15000000
p.y_range.start = 2000000
p.y_range.end = 7000000

curdoc().add_root(p)
curdoc().title = "城市分布图"
```

---
