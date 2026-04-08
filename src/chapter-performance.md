# 第九章：性能优化

### 9.1 渲染性能优化

**启用 WebGL**：

```python
p = figure(output_backend="webgl")
```

**减少数据点**：

```python
# 使用降采样
from bokeh.models import ColumnDataSource

def downsample(data, max_points=10000):
    if len(data) > max_points:
        step = len(data) // max_points
        return data[::step]
    return data
```

### 9.2 内存优化

**使用 patch 和 stream**：

```python
# 避免完全替换数据
source.patch({'x': [(0, new_value)]})
source.stream(new_data)
```

### 9.3 网络优化

**压缩数据传输**：

```python
# Bokeh Server 自动压缩
# 在客户端使用 Web Workers
```

---
