![Pasted image 20251105175715](基础photos/Pasted%20image%2020251105175715.png)
## SQL的分类
![Pasted image 20251105175739](基础photos/Pasted%20image%2020251105175739.png)
### DDL
![Pasted image 20251105180635](基础photos/Pasted%20image%2020251105180635.png)

![Pasted image 20251105181712](基础photos/Pasted%20image%2020251105181712.png)

一些功能

![Pasted image 20251105181749](基础photos/Pasted%20image%2020251105181749.png)

![Pasted image 20251105181850](基础photos/Pasted%20image%2020251105181850.png)
上面是查询表结构

![Pasted image 20251105182610](基础photos/Pasted%20image%2020251105182610.png)

![Pasted image 20251105182734](基础photos/Pasted%20image%2020251105182734.png)
![Pasted image 20251105183029](基础photos/Pasted%20image%2020251105183029.png)
![Pasted image 20251105183556](基础photos/Pasted%20image%2020251105183556.png)
	![Pasted image 20251105184011](基础photos/Pasted%20image%2020251105184011.png)


![Pasted image 20251105184215](基础photos/Pasted%20image%2020251105184215.png)
![Pasted image 20251105185126](基础photos/Pasted%20image%2020251105185126.png)
![Pasted image 20251105185153](基础photos/Pasted%20image%2020251105185153.png)

`alter table emp rename to employ`

```sql
drop table if exists tb_user;//删除表名（常用）
truncate table employee;//删除指定表，并创建一个新表
```

![Pasted image 20251105185737](基础photos/Pasted%20image%2020251105185737.png)

### DML
![Pasted image 20251105204255](基础photos/Pasted%20image%2020251105204255.png)
#### 插入数据
![Pasted image 20251105204422](基础photos/Pasted%20image%2020251105204422.png)
![Pasted image 20251105204447](基础photos/Pasted%20image%2020251105204447.png)
![Pasted image 20251105204748](基础photos/Pasted%20image%2020251105204748.png)
`select * from employee`
通过这种方式也能够直接调用显示出表格
上面演示的是插入指定字段
![Pasted image 20251105205042](基础photos/Pasted%20image%2020251105205042.png)
上面演示的是插入全部数据
![Pasted image 20251105205133](基础photos/Pasted%20image%2020251105205133.png)
上面是插入多条数据

#### 修改数据
![Pasted image 20251105205256](基础photos/Pasted%20image%2020251105205256.png)
`update employee set name = 'ding' where id = 1;`
`update employ set name = 'ding',gender = '男' where id = 1;`
上面是两种的修改方式
![Pasted image 20251105205535](基础photos/Pasted%20image%2020251105205535.png)

#### 删除数据
![Pasted image 20251105210525](基础photos/Pasted%20image%2020251105210525.png)

删除某一个字段使用update然后将其变为`null`
`delete from employee where gender = '女'`
`delete from employee`
![Pasted image 20251105210658](基础photos/Pasted%20image%2020251105210658.png)
上面是删除
### DQL
![Pasted image 20251105212538](基础photos/Pasted%20image%2020251105212538.png)
![Pasted image 20251105212637](基础photos/Pasted%20image%2020251105212637.png)
#### 基本查询

![Pasted image 20251105213514](基础photos/Pasted%20image%2020251105213514.png)
![Pasted image 20251105214442](基础photos/Pasted%20image%2020251105214442.png)
![Pasted image 20251105214501](基础photos/Pasted%20image%2020251105214501.png)
![Pasted image 20251105214506](基础photos/Pasted%20image%2020251105214506.png)
![Pasted image 20251105214551](基础photos/Pasted%20image%2020251105214551.png)
![Pasted image 20251105214617](基础photos/Pasted%20image%2020251105214617.png)
distinct能去除重复字段

#### 条件查询
![Pasted image 20251105214744](基础photos/Pasted%20image%2020251105214744.png)

```sql
select * from emp where age = 88;//查询年龄为88的员工
select * from emp where age <=20;//查询年龄小于等于20的员工信息
select * from emp where idcard is null;//员工没身份证
!=,<>//两种不等于的判断方式

```
![Pasted image 20251105215617](基础photos/Pasted%20image%2020251105215617.png)
上面为查询年龄，三个相同结果的不同方式。
![Pasted image 20251105215750](基础photos/Pasted%20image%2020251105215750.png)
相当于是or的用法、
![Pasted image 20251105215945](基础photos/Pasted%20image%2020251105215945.png)
特殊方式查询：模糊匹配
#### 聚合函数
![Pasted image 20251105220127](基础photos/Pasted%20image%2020251105220127.png)
![Pasted image 20251105220135](基础photos/Pasted%20image%2020251105220135.png)
所有null值不参与计算
```sql
select count(*) from emp;//统计数量
select count(idcard) from emp;
//统计平均值
select avg(age) from emp;

```
![Pasted image 20251105220536](基础photos/Pasted%20image%2020251105220536.png)
![Pasted image 20251105220559](基础photos/Pasted%20image%2020251105220559.png)
上面是求和
#### 分组查询
![Pasted image 20251105232056](基础photos/Pasted%20image%2020251105232056.png)
![Pasted image 20251105232244](基础photos/Pasted%20image%2020251105232244.png)
基本的分组操作（上面）
![Pasted image 20251105232435](基础photos/Pasted%20image%2020251105232435.png)
正常分组
![Pasted image 20251105232610](基础photos/Pasted%20image%2020251105232610.png)

#### 排序查询
![Pasted image 20251105233318](基础photos/Pasted%20image%2020251105233318.png)
升序和降序
![Pasted image 20251105233415](基础photos/Pasted%20image%2020251105233415.png)

#### 分页查询
![Pasted image 20251105233618](基础photos/Pasted%20image%2020251105233618.png)
![Pasted image 20251105233701](基础photos/Pasted%20image%2020251105233701.png)
![Pasted image 20251105233732](基础photos/Pasted%20image%2020251105233732.png)
#### 综合案例
![Pasted image 20251105233911](基础photos/Pasted%20image%2020251105233911.png)
![Pasted image 20251105233948](基础photos/Pasted%20image%2020251105233948.png)
#### 执行顺序
![Pasted image 20251105234032](基础photos/Pasted%20image%2020251105234032.png)
上面是编写顺序
![Pasted image 20251105234052](基础photos/Pasted%20image%2020251105234052.png)
上面是执行顺序
#### 总结
![Pasted image 20251105234630](基础photos/Pasted%20image%2020251105234630.png)
### DCL
![Pasted image 20251105234806](基础photos/Pasted%20image%2020251105234806.png)
![Pasted image 20251105235024](基础photos/Pasted%20image%2020251105235024.png)
默认为这几个
#### 创建用户
![Pasted image 20251105235311](基础photos/Pasted%20image%2020251105235311.png)
两种创建方式，不同权限
#### 修改密码
![Pasted image 20251105235450](基础photos/Pasted%20image%2020251105235450.png)
![Pasted image 20251105235509](基础photos/Pasted%20image%2020251105235509.png)
删除用户
![Pasted image 20251105235521](基础photos/Pasted%20image%2020251105235521.png)
#### 权限控制
![Pasted image 20251105235556](基础photos/Pasted%20image%2020251105235556.png)
#### 查询权限
![Pasted image 20251105235637](基础photos/Pasted%20image%2020251105235637.png)
#### 授予权限
![Pasted image 20251105235655](基础photos/Pasted%20image%2020251105235655.png)
#### 撤销权限
![Pasted image 20251105235707](基础photos/Pasted%20image%2020251105235707.png)
![Pasted image 20251106000042](基础photos/Pasted%20image%2020251106000042.png)
![Pasted image 20251106000056](基础photos/Pasted%20image%2020251106000056.png)
#### 总结
![Pasted image 20251106000234](基础photos/Pasted%20image%2020251106000234.png)
