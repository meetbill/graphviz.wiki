## 快速使用
```
#!/usr/bin/env python
# hello.py - http://www.graphviz.org/content/hello

from graphviz import Digraph

# 输出 png 格式
g = Digraph('G', filename='hello.gv',format='png')

g.edge('Hello', 'World')

print(g.source)

#g.view()
# 输出文件时不进行打开文件，当使用 view 方法，或者 view 为 True 时，会使用 xdg-open 选择默认打开方式打开文件
g.render(view=False)
```
## 检测是否 dot 可用
### dot 文件
将下面内容写到文件 hello.gv
```
digraph G {
	Hello -> World
}
```
### 测试 dot 是否可用
```
$ dot -Tpng hello.gv -o hello.gv.png
```
