# DataFrame

## 定义
DataFrame（数据帧）将科学数据的内容抽象成一张二位表格（每一行的数据具有其类型）并支持流式传输，实现数据的标准传输与解析，促进面向细粒度内容消费的科学数据高效供给。

## 结构说明
DataFrame 是一种基于内存的列存数据格式。
* schema: 描述 DataFrame 的表结构
  * schema.metadata: 表结构的元信息
* data: 内容数据
* stream_data：流式的内容数据

具有以下特点：
* 标准化 (standardized)，与语言无关 (language-independent)
* 可嵌套，同时支持平铺 (flat) 和层级 (hierarchical) 数据结构
* RPC 流式传输格式


## 读取方式
使用`faird`代码库读取和加载 DataFrame 数据。使用时，用户仅需一行代码便能从指定数据供给节点中加载数据集。faird代码库得益于软件框架 Apache Arrow 格式的支持，能够实现大型数据集的零拷贝读取，从而减少内存占用，显著提升数据处理的效率。

```python
from faird.connect import Connection

connection = Connection().connect(ip, port)
dataframe = connection.load_dataset(uri)[0]
```

* 获取 DataFrame 表结构
```python
dataframe.schema()
```
* 获取内容数据
```python
dataframe.read_all()
```
* 获取流式内容数据
```python
dataframe.stream()
```