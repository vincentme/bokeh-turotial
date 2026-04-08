# 第八章：输出选项

### 8.1 导出为静态文件

**导出 PNG**：

```python
from bokeh.io import export_png

p = figure()
p.circle([1, 2, 3], [4, 5, 6])

export_png(p, filename="plot.png")
```

**导出 SVG**：

```python
from bokeh.io import export_svg

p = figure(output_backend="svg")
p.circle([1, 2, 3], [4, 5, 6])

export_svg(p, filename="plot.svg")
```

### 8.2 嵌入 Web 框架

**生成组件**：

```python
from bokeh.embed import components

p = figure()
p.circle([1, 2, 3], [4, 5, 6])

script, div = components(p)

# 在 Flask/Django 模板中使用：
# {{ script|safe }}
# {{ div|safe }}
```

**嵌入 Flask**：

```python
from flask import Flask, render_template
from bokeh.embed import server_document

app = Flask(__name__)

@app.route('/')
def index():
    script = server_document('http://localhost:5006/myapp')
    return render_template('index.html', script=script)
```

### 8.3 输出为 HTML

```python
from bokeh.io import output_file, save

output_file("plot.html")
p = figure()
p.circle([1, 2, 3], [4, 5, 6])
save(p)
```

---
