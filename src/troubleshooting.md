# 常见问题与故障排查

### 问题1：图表不显示

**症状**：运行代码后没有显示图表

**可能原因**：
1. 忘记调用 `show(p)` 或 `output_notebook()`
2. Jupyter 扩展未安装
3. 浏览器阻止了弹出窗口

**解决方案**：
```python
# 检查是否正确输出
from bokeh.io import output_notebook, show
output_notebook()
show(p)
```

### 问题2：Bokeh Server 无法启动

**症状**：运行 `bokeh serve app.py` 报错

**可能原因**：
1. 端口被占用
2. 文件路径错误
3. Python 环境问题

**解决方案**：
```bash
# 检查端口
lsof -i :5006

# 使用其他端口
bokeh serve app.py --port 5007

# 查看详细错误信息
bokeh serve app.py --log-level debug
```

### 问题3：大数据集性能问题

**症状**：图表渲染缓慢或浏览器崩溃

**解决方案**：
1. 启用 WebGL：`figure(output_backend="webgl")`
2. 数据降采样
3. 使用 Bokeh Server 进行服务器端处理

### 问题4：中文显示问题

**症状**：图表中的中文显示为方框

**解决方案**：
```python
# 设置字体
p.title.text_font = "SimHei"
p.xaxis.axis_label_text_font = "SimHei"

# 或在主题中设置
curdoc().theme = Theme(json={
    'attrs': {
        'Figure': {
            'title_text_font': 'SimHei'
        }
    }
})
```

---
