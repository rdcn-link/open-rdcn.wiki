# Dataset

## 定义
Dataset（数据集）描述一个可供给的数据集合单元。

## 结构说明
Dataset 包含 info 和 dataframes 两部分
* Dataset.info: 数据集的基本信息，例如uri，元数据，实体数据大小等。参考：[Dataset元数据规范](https://doc.weixin.qq.com/sheet/e3_AZgACwZDAIcAfs0gQAYQ9KOLlDlb1?scode=AFMAOgfDAAgAryV1W1AZgACwZDAIc&tab=BB08J2)
* Dataset.dataframes: 数据集的内容数据，可包含多个二维表格形式的dataframes


## 读取方式
使用`faird`代码库读取和加载 Dataset 数据。使用时，用户仅需一行代码便能从指定数据供给节点中加载数据集。faird代码库得益于软件框架 Apache Arrow 格式的支持，能够实现大型数据集的零拷贝读取，从而减少内存占用，显著提升数据处理的效率。

```python
from faird.connect import Connection

connection = Connection().connect(ip, port)
connection.load_dataset(uri)
```

* 获取数据集基本信息
```python
dataset.info
```
* 获取数据集内容数据
```python
dataset.dataframes
```
![doc_image_img_3](https://github.com/rdcn-link/open-rdcn/assets/53132841/8d413794-1b67-48a4-8ae9-781558911cc6)
