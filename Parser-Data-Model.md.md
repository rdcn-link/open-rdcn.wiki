# Parser

## 定义
Parser（科学数据解析器）用于将多元异构的科学数据类型解析为标准 DataFrame 格式。

## 分类
* 通用类型解析器 (Common Parser): csv, xls, xlsx, json, jpg, png, html
* 学科领域专用类型解析器 (Special Parser): nc, nc4, tif, tiff, fits, bmp, gif
* 自定义解析器 (Custom Parser)：[自定义解析器开发规范](http://10.0.82.50:8888/rdcn/faird/blob/master/doc/Parser%E5%BC%80%E5%8F%91%E8%A7%84%E8%8C%83.md)

![doc_image_img_4](https://github.com/rdcn-link/open-rdcn/assets/53132841/d48ec87c-20d5-4b71-9ea4-56db2eb478f3)

## 非结构化数据解析
faird 基于 unstructured_io 项目，集成了包括 pdf、docx、pptx、md 等非结构化数据格式的解析器。

## 使用方式
faird 提供数据解析服务，并提供多种语言的sdk工具库方便用户使用parser，支持两种使用方式：
* 方式一：使用faird服务内置的数据解析器。这种方式不需要显式指定解析器，faird会根据文件格式进行自动匹配。
```python
csv_df = dataframe.open(0)
json_df = dataframe.open(1)
```
* 方式二：上传本地自研发或者下载的解析器开发包，使用指定的解析器解析数据
```python
parser_file = 'myParser.zip'
df = dataframe.open_with_parser(0, parser_file)
```
