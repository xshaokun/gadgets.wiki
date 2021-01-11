`fermi.py`中内置了一些类和函数，可以方便地读取和简单处理数值模拟程序`FERMI`中的数据。同时也提供了类`Image()`，用于快速生成一些简单的图像，可以直观的查看结果。

>注：FERMI只是我所在的课题组自用的数值模拟程序，且名字只是我自己取的，非官方名。

## 读取数据

首先导入`fermi.py`模块：

    import skpy.fermi as fm

创建一个`FermiData`类：

    data = fm.FermiData(dirpath='数据所在文件夹的路径_以/结尾')

`data`就是一个`FermiData`类，其中内置了一些类方法来读取数据：

```
data.read_coord('x')      # 读取网格边界坐标
data.read_coord('xh')     # 读取网格中心坐标
data.read_var('den', 5)   # 读取denascii.out5的数据
data.read_hist('gasmass') # 读取gasmassc.out的数据
```

## 数据操作
### 获取沿某一坐标方向的一维数据

```
data = FermiData(dirpath='./data/fermi/')
xh = data.read_coord('xh)
den1 = data.read_var('den', 1)
den1_slice = fm.slice_mesh(den1, xh, direction='z', kpc=5)  # 获取R=5 kpc处沿z轴的密度分布
```

### 构建数据网格
如果要画二维分布图`pcolormesh`，需要分别构建对应的坐标网格和物理量网格，例如：

```
data = FermiData(dirpath='./data/fermi/')
xh = data.read_coord('xh')
Rh, zh = meshgrid(xh, 100, 100)   # 构建横纵坐标的网格
den1 = data.read_var('den', 1)
den1 = mesh_var(den1, 'den', xh)  # 构建密度分布的网格
```

## 其他类方法

```
.get_dvolumn()    # 计算每个网格的体积（由于是轴对称系统，实际计算的是圆环体积）
.get_theta()      # 计算每个网格中心对应的theta角（与z轴的夹角）
.get_radius('x')     # 计算每个格点到坐标原点的（径向）距离
```

### 其他函数

```
cumsum(coord, den, weight='mass', direction='r', interval=5)    # 给定某一方向，由里向外积分网格包含的气体质量，得到关于距离的分布
average(coord, var, interval=1, weights=None)   # 计算在不同半径处的平均值
```

## 画图
类`Image()`中包含了如下函数，可以快速的查看一些简单图象：

```
# 沿某一轴向的一维图
line(self, var, kprint, dir='z', offset=0, xlim=None, ylim=None, xlog=False, ylog=True)

# 数据的二维分布图
display(var, kprint, value=None, region=(100,100), cmap='jet', nolog=False, notitle=False, flip=False)

# 沿着径向的辐射加权平均分布
average(var, kprint, interval=0.1, xlog=False, ylog=True, xlim=None, ylim=None)
```

这里建议的用法是通过脚本方式：

    python fermi.py [--类参数=_类参数值_] 函数名 函数参数 [--函数关键词=_关键词值_]
    
一维分布可以同时绘制多条，但是相互间需要通过`-`分隔，且最后需要需要以命令`show`结尾。
    
例如：

    # 第三个输出时刻，密度沿z轴的分布
    python fermi.py line den 3 - show
    
    # 第三个输出时刻，密度在z=5kpc，沿R轴方向的分布
    python fermi.py line den 3 --dir='R' --offset=5 - show
    
    # 绘制两条线
    python fermi.py line den 0 - line den 0 - show
    
    # 第三个输出时刻，金属丰度在50*50kpc范围内的二维分布
    python fermi.py display z 3 --region='(50,50)' --nolog=1
    
    # 第三个输出时刻，金属丰度在50*50kpc范围内的二维分布，并保存到当前目录下
    python fermi.py --dest='./' display z 3 --region='(50,50)' --nolog=1

如果有不明白，也可以使用`-h`或`--help`查看帮助。