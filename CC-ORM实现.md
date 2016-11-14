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
这样操作是不是方便很多了？ 不用编写sql 只要绑定表 和 字段 就能完成 创建 更新 删除 读取 等操作 