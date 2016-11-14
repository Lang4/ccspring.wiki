#### C++ 实现对mysql 的面向对象的操作
我们需要指定一个实现的目标 并提供一个实现的方式。
```cc
 class Object{
 public:
    int a;
 };

// 映射到哪张表
MAPPING_TABLE(Object,"TABLE_OBJECT")
{
    BIND("a",a); // 表中的列
}

mytable<Object> tobject;
if (tobject.createOrUpdate())
{
    tobject->a = 100;
    // 保存或者更新
    tobject.saveOrUpdate(); 
}
else
{
    tobject.printErrors();
}
if (tobject->read("where a=100"))
{
    // 使用where 语句获取数据
     // 将数据库中表的数据赋值给tobject
}
else {
   tobject.printErrors();
}
if (tobject.write("where a=100"))
{
    // 使用where语句更新表
    // 将tobject 数据库中表数据更新到数据库中
}
else {
    tobject.printErrors();
}
```
这样操作是不是方便很多了？ 不用编写sql 只要绑定表 和 字段 就能完成 创建 更新 删除 读取 等操作 数据库的操作没有简单的，封装也不容易，我们提供这样的接口，必然要尽力思虑周全，保证数据库操作的健壮性，我们也设定要拥有数据库连接池，故障提示。

1. 连接池的实现
2. 类型的对应关系
3. 数据库表的内存直接标识
