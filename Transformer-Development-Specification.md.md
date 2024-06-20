# Transformer（科学数据格式转换器）开发规范

# 1 环境要求
1. 开发语言 python3
2. 开发工具，下面以 Intellij IDEA 为例

# 2 开发步骤
## 2.1 下载开发包
下载transformer开发包，打开后的项目包结构如下:
```shell
git clone http://10.0.82.50:8888/rdcn/transformer-config-python.git
```
```shell
 .
 ├── README.md
 ├── transformer_config_template.yml
 ├── requirements.txt
 ├── resources
 │   ├── faird-1.0.0-py3-none-any.whl
 │   └── transformer_config_example.yml
 │   └── nc_transformer.zip
 ├── src
 │   ├── faird_utils.py
 │   └── example_transformer.py
 ```


## 2.2 安装 faird 工具库
安装 faird 工具库，安装包位于 `resources/faird-1.0.0-py3-none-any.whl`。或者在网页下载，下载路径：http://10.0.82.50:8888/rdcn/transformer-config-python/blob/master/resources/faird-1.0.0-py3-none-any.whl
```shell
pip install {whl文件路径}/faird-0.1-py3-none-any.whl
```
提示安装成功后，可使用下面命令查看faird工具库的信息：
```shell
pip show faird

Name: faird
Version: 1.0.0
Summary: faird python sdk
Home-page: http://10.0.82.50:8888/rdcn/fairdpythonsdk
Author: The RDCN Faird Development Team
Author-email: faird@cnic.cn
License: UNKNOWN
Location: /opt/anaconda3/lib/python3.7/site-packages
Requires: pandas, pyarrow
Required-by:
```


## 2.3 编写代码
1. 新建一个py文件，例如 example_transformer.py，在main方法中编写转换器执行逻辑
2. 导入faird工具类
```python
from faird_utils import FairdUtils

faird_utils = FairdUtils()
```
3. 定义并初始化变量

请按照下面方式初始化`input_data`和`save_path`变量，分别代表转换器的输入dataframe数据和输出文件路径
```python
input_data = sys.argv[1] # inport
save_path = sys.argv[2] # outport
```

4. 编写转换器执行的核心代码，参照 `src/example_transformer.py` 编写。
    1. 转换器的执行逻辑一般包括：1）获取输入dataframe 2）对dataframe进行格式转换，导出文件
    2. 通过 `faird_utils.read()` 获取的dataframe，可以直接使用faird库内置的格式转换工具进行转换操作，或者自己重头编写转换代码


## 2.4 编写转换器配置信息
在 `transformer_config.yml` 文件中提供配置信息，参照 `resources/transformer_config_example.yml` 编写。

```shell
mv transformer_config_template.yml transformer_config.yml
```
```yml
# 提供转换器基本信息，包括转换器名称、介绍、版本、作者等
basic_info:
  name: nc_transformer
  description: transform dataframe to .nc format
  version: 1.0
  main_pyfile_path: src/nc_transformer.py # relative path of the main py file
  author: yxzhang
  author_email: yxzhang@cnic.cn

```

## 2.5 指定转换器依赖
在 `requirements.txt` 中加入转换器依赖的第三方库与版本。

## 2.6 打包
```shell
zip -r myTransformer.zip .
```

# 3 使用方式
这里介绍transformer开发包在faird python sdk中的使用方式。
1. 上传本地transformer开发包，`mount_transformer`操作获取转换器的基本信息
```python
zip_file = zipfile.ZipFile("myTransformer.zip", "r")
basic_info = connection.mount_transformer(zip_file)
```
2. 初始化运行参数列表，包含输入dataframe和导出文件路径
```python
nc_dataframe = dataframe.open(1)
save_path = 'temp.nc'
params = [nc_dataframe, save_path]
```
3. 提交运行
```python
transformer_req = TransformerRequest(zip_file.filename,
                                   zip_file,
                                   basic_info['main_pyfile_path'],
                                   params,
                                   "1g",
                                   1)
connection.transform(transformer_req)
```


# 4 测试样例
1. 样例转换器地址：http://10.0.82.50:8888/rdcn/transformer-config-python/blob/master/resources/nc_transformer.zip
2. 测试代码地址：http://10.0.82.50:8888/rdcn/fairdpythonsdk/blob/master/test/TestTransformer.py





