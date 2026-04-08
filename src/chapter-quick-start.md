# 第一章：快速入门

### 1.1 从一个需求开始

假设你有一组销售数据，想要可视化展示。用Matplotlib可以轻松画出静态图：

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [100, 150, 120, 180, 200]

plt.plot(x, y)
plt.savefig('sales.png')
```

**但问题来了**：如果你想放大查看某个区域的细节？想悬停查看具体数值？想动态筛选数据？Matplotlib做不到。

这就是Bokeh存在的意义——**让图表"活"起来**。

### 1.2 用Bokeh重新实现

同样的数据，用Bokeh只需要稍作改动：

```python
from bokeh.plotting import figure, show, output_file

x = [1, 2, 3, 4, 5]
y = [100, 150, 120, 180, 200]

output_file("sales.html")  # 输出为HTML文件

p = figure(title="销售趋势", width=600, height=400)
p.line(x, y, line_width=2)

show(p)  # 自动打开浏览器
```

运行后，浏览器会打开一个交互式图表。你可以：
- 🖱️ 滚轮缩放
- 🖱️ 拖拽平移
- 💾 点击保存按钮下载PNG

**这就是Bokeh的核心价值：用Python代码，生成Web交互图表。**

### 1.3 安装与环境

**系统要求**：
- Python 3.10 或更高版本（官方支持）
- 推荐 Python 3.11+ 以获得最佳性能

**安装方式**：

```bash
# 基础安装
pip install bokeh

# 验证安装
python -c "import bokeh; print(bokeh.__version__)"

# 安装完整依赖（可选）
pip install bokeh[all]
```

**Jupyter 环境配置**：

```python
# Jupyter Notebook
from bokeh.io import output_notebook, show
output_notebook()

# JupyterLab（需要安装扩展）
# pip install jupyter_bokeh
# 安装后即可直接使用 output_notebook()
```

**JupyterLab 扩展安装**：
```bash
# 方式1：使用 pip
pip install jupyter_bokeh

# 方式2：使用 conda
conda install jupyter_bokeh
```

**输出方式对比**：

| 输出方式            | 适用场景        | 特点             |
| ------------------- | --------------- | ---------------- |
| `output_notebook()` | Jupyter开发调试 | 直接在笔记本显示 |
| `output_file()`     | 生成独立文件    | 可分享、可嵌入   |
| `save()`            | 程序化保存      | 不自动打开浏览器 |
| `components()`      | 嵌入Web框架     | 返回HTML片段     |

### 1.4 Bokeh vs 其他可视化库

| 需求场景           | 推荐工具       | 理由                 |
| ------------------ | -------------- | -------------------- |
| 论文配图、静态报告 | Matplotlib     | 出版质量、精细控制   |
| 快速统计图表       | Seaborn        | 美观默认样式         |
| **交互式Web图表**  | **Bokeh**      | 原生交互、Python控制 |
| 仪表板应用         | Bokeh Server   | 实时更新、完整应用   |
| 快速探索性分析     | Plotly Express | 简洁API              |

**Bokeh的独特优势**：
- 处理大数据集性能优秀（支持WebGL渲染）
- 灵活的输出选项（HTML、组件、Server）
- 完整的Python生态集成
- 可嵌入现有Web应用

### 1.5 Bokeh的三层接口

Bokeh提供三个层次的接口，满足不同需求：

```python
# 第一层：bokeh.plotting（最常用）
from bokeh.plotting import figure, show
p = figure()
p.circle([1,2,3], [4,5,6])
show(p)

# 第二层：bokeh.models（精细控制）
from bokeh.models import Plot, Circle, LinearAxis, Grid, DataRange1d

plot = Plot(
    x_range=DataRange1d(),
    y_range=DataRange1d(),
    width=400,
    height=400
)

# 添加 Glyph
circle = Circle(x=1, y=2, size=10)
plot.add_glyph(circle)

# 添加坐标轴
plot.add_layout(LinearAxis(), 'below')
plot.add_layout(LinearAxis(), 'left')

# 添加网格
plot.add_layout(Grid(dimension=0), 'below')
plot.add_layout(Grid(dimension=1), 'left')

# 第三层：bokeh.io（输出控制）
from bokeh.io import export_png, export_svg
export_png(p, filename="chart.png")
```

**选择建议**：
- 日常使用：`bokeh.plotting` + `bokeh.models`
- 需要精细控制：深入`bokeh.models`
- 特殊输出需求：使用`bokeh.io`
