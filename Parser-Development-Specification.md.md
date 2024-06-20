# 1 环境要求
1. 开发语言 java，jdk 1.8 
2. 开发工具，下面以 Intellij IDEA 为例

# 2 开发步骤
## 2.1 下载开发包
1. 下载开发包`parser-config.tar.gz`, 下载地址：http://10.0.82.50:8888/rdcn/faird/blob/master/doc/download/parser-config.tar.gz
2. 解压缩
    ```shell
    tar -zxvf parser-config.tar.gz
    ```
   解压后的开发包目录如下：
    ```shell
    $ tree parser-config/
   
    parser-config/
    ├── pom.xml
    └── src
        └── main
            └── java
                └── org.rdcn.faird.parser.config
                    └── AbstractParser.java
    ```
3. 使用IDE打开开发包项目文件，File -> Open
   1. 注：如果没有识别source，需要在 File -> Project Structure 手动配置。如图所示： 
   
   <br/>![doc_image_img](https://github.com/rdcn-link/open-rdcn/assets/53132841/ab7da79a-fbfe-457b-9c2c-c6a572e52e7e)


## 2.2 编写代码
1. 在`org.rdcn.faird.parser.config`包下，新建一个java类。自定义类名，例如 EmployeeTxtParser.java
2. 继承 AbstractParser 抽象类，并实现对应方法
   1. defineSchema(): 定义文件的表结构，返回 [MessageType](https://www.javadoc.io/static/org.apache.parquet/parquet-column/1.10.0/org/apache/parquet/schema/MessageType.html) 格式
   2. parse(): 编写解析文件内容的核心代码，将文件内容写入 [ParquetWriter](https://javadoc.io/doc/org.apache.parquet/parquet-hadoop/1.8.1/org/apache/parquet/hadoop/ParquetWriter.html) 格式 （`.parquet`是一种高效的数据存储格式，提供多种系统和语言支持，被广泛应用与各种大数据工具和平台。）
   3. name(), description()等：定义parser的元数据，包括名称、介绍、使用方式等，用于parser管理与版本控制


## 2.3 打包发布
1. 使用maven工具打包，打包后的jar文件位于target目录下
   ```shell
   mvn clean package
   ```
   ![doc_image_img_1](https://github.com/rdcn-link/open-rdcn/assets/53132841/7e1c5f75-9863-469a-9e32-b29a349eff47)
2. 支持两种使用方式：
   1. 本地使用：配合 faird SDK 中的`OpenWithParser()`方法使用，传入jar文件流
   2. 语义发布：调用语义发布接口，上传jar文件，发布解析器

   
# 3 开发样例
请下载样例文件，下载地址：http://10.0.82.50:8888/rdcn/faird/blob/master/doc/download/parser-config-example.tar.gz
，并参考`EmployeeTxtParser.java`文件进行开发。

   

