# 信号和槽机制? 提问次数7

答:信号和槽机制是`Qt`中特有的一种机制,其本质是通过一种观察者设计模式的实现,其中`信号`通常是用于触发`槽函数`的一种特殊函数,不需要实现因为它是由底层的元对象系统管理的,而`槽函数`需要我们自己来实现,因为这是我们需要实现的功能,其中信号由`emit`触发,槽函数由信号的触发而调用,两者之间联系的建立是使用`connect`函数,它是源自于其父类`QObject`,使用它的时候需要在类的最开始位置声明`Q_OBJECT`宏,而且当前类还必须要继承`QObject`或者它子类,然后通过connect进行绑定,connect函数有五个参数,其中第一个参数为信号的发出者,第二个为发出的信号,第三个为信号的接收者,第四个为当信号触发时,需要执行的槽函数,第五个参数是关联的类型,其分类有:自动关联,直接关联,唯一关联,队列关联,阻塞队列关联.

# 信号和槽机制类似于哪种设计模式? 提问次数: 3

观察者模式

# Qt中你在哪些地方使用过多线程? 提问次数: 2

比如当我们制作一些游戏的时候比如声音和动画特效同步的时候,以及使用定时器执行定时任务

# `Qt`中连接数据库的过程,以及如何显示数据? 提问次数: 2次

1. ## 获取所有可以使用的驱动字符串列表
2. ## 声明一个`QSqlDatabase`对象
3. ## 遍历数据库驱动字符串列表,如果当前的字符串等于我们需要的驱动就使用当前的字符串来初始化`QSqlData`对象,使用`QSqlDatabase::addDatabase(驱动名称);`
4. ## 然后设置数据库的配置信息比如主机名,端口,用户,密码,数据库名等
5. ## 然后就可以使用QSqlDatabase对象的open()判断是否打开数据库
6. ## 如果打开就正常进行数据库操作,没有的话就调试是不是驱动,以及配置信息或者代码出错
7. ## 显示数据的话可以使用`QSqlQuery`对象的`exec(SQL字符串)`来执行基本的`SQL`语句,可以使用:
   1. ### QSqlTableModel ： 创建一个可编辑的表格式数据模型（注意：只能应用于单表）
      1. 使用步骤的话就是先创建模型关联模式数据表,比如`auto stuModel = new QSqlTableModel(this);`
      2. 然后设置使用的数据表,比如`stuModel->setTable("表名");`
      3. 设置好之后我们就可以执行查询操作,显示数据了,比如:`stuModel->select();`
      4. 然后也可以直接将查询出来的数据填充到表格视图中: `ui->stuTableView->setModel(stuModel);`
   2. ### QTableView ：常见一个表格视图，可以将 QSqlTableModel 创建的模型自动填充到表格中
   3. ### QSqlRelationalTableModel ：创建关联数据类型的数据模型
      1. 先创建关联表模型对象,比如:`auto stuTableModel = new QSqlRelationalTableModel(this);`
      2. 然后使用`setTable("表名");`来设置使用的第一张表
      3. 然后使用`setRelation(6, QSqlRelation("dept", "dno", "dname"));`来设置关联信息第一个参数是当前表中用来关联的列名,而第二个参数则使用过一个`QSqlRelation()`来创建一个新的`QSqlRealtion`来设置关联关系,第一个参数是表名,第二个是这个表用来关联的列名,第三个参数是要替换成的列名

# `Qt`动态展示怎么实现动态? <mark style="color:red;">提问次数: 1次</mark>

1. ## 使用信号和槽机制
   1. 设置一个数据变化的信号
   2. 当数据发生变化时触发这个信号
   3. 然后触发对应的槽函数重新设置数据或者效果
2. ## 使用定时器周期性刷新

```cpp
// 创建一个定时器
QTimer* timer = new QTimer(this);

// 连接定时器的timeout信号到槽函数
connect(timer, &QTimer::timeout, this, &MyClass::updateDataAndRefreshView);

// 启动定时器
timer->start(1000); // 每隔1000毫秒（1秒）触发一次timeout信号
```

# 怎么实现上位机和终端的通讯? 提问次数: 1

# `Qt`中事件处理机制有哪些?都有什么用? <mark style="color:red;">提问次数: 1次</mark>

# `Qt`中动态展示有哪些实现思路? <mark style="color:red;">提问次数: 1次</mark>

# `Qt`中的预编译都做了什么,`MOC`的作用是什么? <mark style="color:red;">提问次数: 1次</mark>

# `Qt`中的`Qmake`有了解过吗? <mark style="color:red;">提问次数: 1次</mark>

# 说一下`Qt`中的委托? <mark style="color:red;">提问次数: 1次</mark>

# `STL`和`Qt`的区别是什么? <mark style="color:red;">提问次数: 1次</mark>

# C++语法中函数一定要实现，在Qt中的信号为什么不需要定义 <mark style="color:red;">提问次数: 1次</mark>

# 在项目中具体怎么使用`QChart`绘制图表 <mark style="color:red;">提问次数: 1次</mark>

# 在`Qt`中使用过多线程了吗? <mark style="color:red;">提问次数:1次</mark>

# 在`Qt`中 如何绘制三维图? <mark style="color:red;">提问次数:1次</mark>

# 对象树是什么? <mark style="color:red;">提问次数:1次</mark>

# 信号槽和普通函数的区别是什么?<mark style="color:red;">提问次数1次</mark>

# 如何实现一个鼠标的点击事件?<mark style="color:red;">提问次数1</mark>

