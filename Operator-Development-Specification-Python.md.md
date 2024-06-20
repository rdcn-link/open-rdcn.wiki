# 1 环境要求
1. 开发语言 python3
2. 开发工具，下面以 Intellij IDEA 为例

# 2 开发步骤
## 2.1 下载开发包
下载算子开发包，打开后的项目包结构如下:
```shell
git clone http://10.0.82.50:8888/rdcn/operator-config-python.git
```
```shell
 .
 ├── README.md
 ├── operator_config_template.yml
 ├── requirements.txt
 ├── resources
 │   ├── faird-1.0.0-py3-none-any.whl
 │   └── operator_config_example.yml
 │   └── show_data_py.zip
 ├── src
 │   ├── faird_utils.py
 │   └── example_operator.py
 ```


## 2.2 安装 faird 工具库
安装 faird 工具库，安装包位于 `resources/faird-1.0.0-py3-none-any.whl`。或者在网页下载，下载路径：http://10.0.82.50:8888/rdcn/operator-config-python/blob/master/resources/faird-1.0.0-py3-none-any.whl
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
1. 新建一个py文件，例如 example_operator.py，在main方法中编写算子执行逻辑
2. 导入faird工具类，里面包括算子输入输出的读写方法
```python
from src.faird_utils import FairdUtils

faird_utils = FairdUtils()
```
3. 定义并初始化变量
   1. 变量名任意，但需要在步骤2.4中的`operator_config.yml` 里按这里定义的名称和顺序进行配置
   2. 读取命令行参数，依次初始化每个变量（从下标1开始）
   3. 包含1个或多个inport类型的变量，表示算子的输入数据，可通过 `faird_utils.read(inport)` `faird_utils.read_stream(input_data)`方式以dataframe形式读出数据。如果定义了多个inport变量，可多次调用读取多个输入数据
   4. 包含1个或多个outport类型的变量，表示算子的输出路径，可通过 `faird_utils.write(outport, res_df)` `faird_utils.write_stream(outport, res_df)`方式将运行结果数据res_df以dataframe形式输出。如果定义了多个outport变量，可多次调用输出到多个路径
   5. 包含0个或多个custom_property类型的变量，表示算子在执行过程中用到的可配置参数
```python
input_data = sys.argv[1] # inport
output_data = sys.argv[2] # outport
show_num = sys.argv[3] # custom_property
show_fields = sys.argv[4] # custom_property
```

4. 编写算子执行的核心代码，参照 `src/example_operator.py` 编写。
   1. 算子的执行逻辑一般包括：1）获取输入dataframe 2）对dataframe进行操作 3）输出结果操作后的结果dataframe
   2. 通过 `faird_utils.read()` 获取的dataframe，可以使用faird库对dataframe进行消费或者操作
   3. 也支持转化为其他第三方库中的数据格式，比如pandas dataframe，pyspark dataframe等，方便用户使用其熟悉的数据处理框架进行开发
   4. 操作后的结果数据，请先转换回dataframe格式后，通过 `faird_utils.write()` 方式输出
   

## 2.4 编写算子配置信息
```shell
mv operator_config_template.yml operator_config.yml
```
在 `operator_config.yml` 文件中提供算子配置信息，参照 `resources/opertor_config_example.yml` 编写。
1. basic_info：提供算子基本信息，包括算子名称、介绍、版本、作者等。其中 `main_pyfile_path` 必须提供算子.py文件的相对文件路径 
2. args: 按顺序提供算子变量的定义名称，参照步骤2.3.3
3. args_info: 提供args中每个变量的详细信息，根据类型分别填入，包括名称、描述、是否必填、默认值等内容


## 2.5 指定算子依赖
在 `requirements.txt` 中加入算子依赖的第三方库与版本。

## 2.6 打包
```shell
zip -r myOperator.zip .
```

# 3 使用方式
这里介绍本地算法包在faird python sdk中的使用方式。
1. 上传本地算法包，mount操作获取算子的基本信息、运行参数、参数描述。
```python
zip_file = zipfile.ZipFile("本地算法包.zip", "r")
basic_info, args, args_info = connection.mount(zip_file)
```
2. 根据参数描述信息，自定义运行参数
```python
output_dataframe_fd = uuid.uuid4().hex
params = [dataframe, output_dataframe_fd, 5, 'fileName']
```
3. 运行算子
```python
# 配置请求参数
operator_req = OperatorRequest(zip_file.filename,
                               zip_file, 
                               basic_info['main_pyfile_path'],
                               params,
                               "1g",
                               1)
# 提交运行
connection.ask_operator(operator_req)
```
4. 获取运行结果。运行结果输出到第二步骤中指定的output DataFrame，可通过对结果DataFrame进行读取或二次计算操作。
```python
output_dataframe = DataFrame(output_dataframe_fd)
print(output_dataframe.read_all())
```


# 4 测试样例
1. 样例算法包地址：http://10.0.82.50:8888/rdcn/operator-config-python/blob/master/resources/show_data_py.zip
2. 测试代码地址：http://10.0.82.50:8888/rdcn/fairdpythonsdk/blob/master/test/TestOperator.py





