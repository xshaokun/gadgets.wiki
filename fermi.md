通过`fermi.py`中内置的函数，可以方便地读取和简单处理数值模拟程序`FERMI`中的数据。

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
count_enclosed(coord, den, weight='mass', direction='r', interval=5)    # 给定某一方向，由里向外积分网格包含的气体质量，得到关于距离的分布
average(coord, var, interval=1, weights=None)  # 计算在不同半径处的平均值
```