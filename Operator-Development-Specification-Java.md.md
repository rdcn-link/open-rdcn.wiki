# Java算子开发包使用说明

## 1 环境要求
1. 开发语言 java，jdk 1.8
2. 开发工具，下面以 Intellij IDEA 为例

## 2 开发步骤
### 2.1 下载开发包
下载算子开发包，打开后的项目包结构如下图所示
```shell
git clone http://10.0.82.50:8888/rdcn/operator-config-java
```
![docs_包结构](https://github.com/rdcn-link/open-rdcn/assets/53132841/b53499a1-ee76-4395-9318-871c0ececf18)

1. `lib/fairdJavaSDK-0.1-jar-with-dependencies.jar` 为java版本的faird sdk依赖包。在 File -> Project Structure -> Libraries 中手动添加依赖
![docs_添加依赖](https://github.com/rdcn-link/open-rdcn/assets/53132841/535655c3-b09a-4d5f-a107-ee731a1303c7)
2. `Application.java` 为算子启动类，负责算子的解析与运行，请不要修改此文件
3. `ShowData.java` 为样例算子，可参考该文件开发


### 2.2 编写代码
1. 在`org.rdcn.operatorConfigJava`包下，新建一个java类文件。自定义类名，例如 ShowData.java
2. 继承 `AbstractOperator` 抽象类，并实现对应方法


### 2.3 打包
使用maven工具打包，打包后的jar文件位于target目录下
```shell
mvn clean package
```

## 3 使用方式
这里介绍本地开发包在faird java sdk中的使用方式。
1. 上传本地开发包，mount操作查看算子基本信息与自定义配置说明
```java
File jarFile = new File("本地开发包路径");
Operator myOperator = connection.mountOperator(jarFile);
BasicInfo basicInfo = myOperator.getBasicInfo();
List<Configuration> configurations = myOperator.getConfigurations();
```
2. 根据configurations，自定义配置
```java
Map<String, String> params = new HashMap<>();
params.put("inputData", JSON.toJSONString(df)); // 输入端口配置，也可支持多个输入，对多个DataFrame运算
String outputDataFrameFd = UUIDUtils.getUUID32();
params.put("outputData", outputDataFrameFd); // 输出端口配置，运算结果输出到新的DataFrame中
params.put("showNum", "5"); // 自定义参数配置1
params.put("showFields", "fileName,size"); // 自定义参数配置2
```
3. 运行算子
```java
FileInputStream fileInputStream = new FileInputStream(jarFile);
byte[] fileContent = new byte[fileInputStream.available()];
fileInputStream.read(fileContent);
// 初始化请求参数
OperatorRequest request = OperatorRequest.builder()
       .fileName(jarFile.getName())
       .fileContent(fileContent)
       .classname(myOperator.getBasicInfo().getClassName())
       .language(OperatorLanguage.JAVA)
       .params(params)
       .executorNumber(1).executorMemory("1g").build();
// 提交运行
connection.ask(request);
```
4. 查看运行结果。运行结果输出到第二步骤中指定的output DataFrame，可通过对结果DataFrame进行读取或二次计算操作
```java
DataFrame outputDataFrame = new DataFrame(outputDataFrameFd);
String output = outputDataFrame.readAll();
```

## 4 测试样例
1. 算子开发包下载地址：http://10.0.82.50:8888/rdcn/operator-config-java/blob/master/docs/operator-config-java-ShowData.jar
2. 测试代码下载地址：http://10.0.82.50:8888/rdcn/fairdJavaSDK/blob/master/src/test/java/org/rdcn/fairdJavaSDK/TestOperator.java 

