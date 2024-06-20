# Transformer

## 定义
Transformer（科学数据转换器）用于将标准化 DataFrame 结构转换为特定科学数据格式类型。

## 分类
* 通用类型转换器 (Common Transformer): csv, xls, xlsx, json, jpg, png, html
* 学科领域专用类型转换器 (Special Transformer): nc, nc4, tif, tiff, fits, bmp, gif
* 自定义转换器 (Custom Transformer): [自定义转换器开发规范](http://10.0.82.50:8888/rdcn/transformer-config-python/blob/master/README.md)

## 使用方式
faird 提供数据转换服务，并提供多种语言的sdk工具库方便用户使用transformer，支持两种使用方式：
* 方式一：使用faird sdk中内置的数据转换接口。
  * 这种方式更加简单高效，可以将标准 DataFrame 转换为特定格式的内存结构，进而方便用户使用其熟悉的主流工具做进一步的数据处理
  ```python
  # 标准 DataFrame 转换为 PIL Image 内存格式（PIL：Python Imaging Library，Python平台主流的图像处理标准库）
  im = dataframe.to_image()
  
  # 继续使用 PIL 库对 im 数据进行处理
  width, height = im.size  # 获取图像尺寸
  im.thumbnail((w//2, h//2))  # 图像缩放
  im.filter(ImageFilter.BLUR)  # 应用模糊滤镜
  im.show()
  ```
  * 同时也支持指定本地路径，直接导出特定格式文件
  ```python
  # 标准 DataFrame 直接导出 .png 格式文件
  save_path = '/temp/t.png'
  dataframe.to_image(file_path=save_path)
  ```


* 方式二：上传本地自研发或者下载的转换器开发包，使用指定的转换器转换。
```python
# 1. 上传本地transformer.zip文件，mount操作获取转换器的自定义配置与描述
my_transformer = zipfile.ZipFile("myTransformer.zip", "r")
basic_info = connection.mount_transformer(my_transformer)

# 2. 初始化运行参数列表，包含输入dataframe和导出文件路径
save_path = '/temp/t.nc'
params = [dataframe, save_path]

# 3. 提交运行
transformer_req = TransformerRequest(my_transformer.filename,
                                     my_transformer,
                                     basic_info['main_pyfile_path'],
                                     params,
                                     "1g",
                                     1)
connection.transform(transformer_req)
```

## faird 内置数据转换接口
### to_image()
* to `PIL Image`内存格式（PIL：Python Imaging Library，Python平台主流的图像处理标准库）
```python
im = dataframe.to_image()

# 继续使用 PIL 库对 im 数据进行处理
width, height = im.size  # 获取图像尺寸
im.thumbnail((w//2, h//2))  # 图像缩放
im.filter(ImageFilter.BLUR)  # 应用模糊滤镜
im.show()
```
* 直接导出图像格式文件，支持`.png`, `.jpg`, `.jpeg`, `.bmp`格式
```python
save_path = '/temp/t.png'
dataframe.to_image(file_path=save_path)
```

### to_gif()
* to `PIL Image` 内存格式（PIL：Python Imaging Library，Python平台主流的图像处理标准库）
* to_gif() 返回由多个`PIL Image`组成的图像数组，每个元素表示gif动画的一个图像帧
```python
gif_frames = dataframe.to_gif()

# 展示第0帧和第10帧图像
gif_frames[0].show()
gif_frames[10].show()
```
* 直接导出`.gif`格式文件
* `duration`参数指定每帧图像的停留时长(ms)
```python
parsed_df.to_gif(file_path='/Downloads/dur100.gif', duration=100)
parsed_df.to_gif(file_path='/Downloads/dur500.gif', duration=500)
```

### to_nc()
* to `NetCDF4` 内存格式。`NetCDF4`(Network Common Data Format) 网络通用数据格式，主要用于存储气象数据，目前被广泛应用于大气科学、水文、环境模拟、地球物理等诸多领域。
```python
nc_dataset = dataframe.to_nc()

# 获取 NetCDF4 格式数据的维度、变量等信息
dims = nc_dataset.dimensions
var = nc_dataset.variables
range_raw = nc_dataset.variables['range_raw']
```
* 直接导出`.nc`格式文件
```python
dataframe.to_nc(file_path='/Downloads/test.nc')
```


### to_tif()
* TIF数据是一种由Google Earth和许多其他地理信息系统使用的图像数据格式
* python `GDAL`库是读写tif等大量的栅格空间数据格式的广泛应用的开源库
* to_tif() 将标准 DataFrame 转换为 `GDAL`数据集
```python
# gdal数据集类型
tif_dataset = dataframe.to_tif()

im_width = tif_dataset.RasterXSize  # 栅格矩阵的列数
im_height = tif_dataset.RasterYSize  # 栅格矩阵的行数
im_bands = tif_dataset.RasterCount  # 波段数
im_geotrans= tif_dataset.GetGeoTransform()  # 仿射矩阵信息
im_proj = tif_dataset.GetProjection()  # 投影信息
```
* 直接导出`.tiff`格式文件
```python
dataframe.to_tif(file_path='/Downloads/test.tiff')
```


### to_fits()
* FITS (Flexible Image Transport System) 是天文学界常用的数据格式，是国际天文学会(IAU)1982 年确定的世界各天文台之间用于数据传输、交换的统一标准格式
* `astropy.io`库是 python平台主流的处理fits文件的工具包，可以用于处理、分析和可视化各种类型的天文数据
* to_fits() 将标准 DataFrame 转换为 `astropy.io.fits`数据格式
```python
# fits数据集包含多个hdu单元
hdu_list = dataframe.to_fits()

# 获取每个hdu的header和data
header1 = hdu_list[1].header
data1 = hdu_list[1].data
```
* 直接导出`.fits`文件
```python
dataframe.to_fits(file_path='/Downloads/test.fits')
```

### to_html_tables()
* `.html`文件生成的标准 DataFrame，可通过`to_html_tables()`进而转换为html tables格式
* html_tables中的每一个元素都是原始`.html`中的一个`<table>`标签
```python
html_tables = dataframe.to_html_tables()
print(len(html_tables))
```
### to_pandas()
* to `pandas.dataframe`
### to_numpy()
* to `numpy.ndarray`
### to_csv()
* to `.csv` file
### to_json()
* to `.json` file
### to_excel()
* to `.xlsx` file
### to_parquet()
* to `.parquet` file



## 常用转换器下载
* `fits_transformer.zip`: http://10.0.82.50:8888/rdcn/faird/blob/master/doc/downloads/fits_transformer.zip
* `nc_transformer.zip`: http://10.0.82.50:8888/rdcn/faird/blob/master/doc/downloads/nc_transformer.zip
* `tif_transformer.zip`: http://10.0.82.50:8888/rdcn/faird/blob/master/doc/downloads/tif_transformer.zip
* `image_transformer.zip`: http://10.0.82.50:8888/rdcn/faird/blob/master/doc/downloads/image_transformer.zip
* `gif_transformer.zip`: http://10.0.82.50:8888/rdcn/faird/blob/master/doc/downloads/gif_transformer.zip
* `csv_transformer.zip`: http://10.0.82.50:8888/rdcn/faird/blob/master/doc/downloads/csv_transformer.zip
* `excel_transformer.zip`: http://10.0.82.50:8888/rdcn/faird/blob/master/doc/downloads/excel_transformer.zip
* `json_transformer.zip`: http://10.0.82.50:8888/rdcn/faird/blob/master/doc/downloads/json_transformer.zip





