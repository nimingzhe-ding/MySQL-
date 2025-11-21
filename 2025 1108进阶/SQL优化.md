## 插入数据优化

建议使用批量
- 一次插入500-1000条，如果数量过大，则分次插入。
手动提交事务（本来是默认自动提交的）
![Pasted image 20251112205724](进阶photos/Pasted%20image%2020251112205724.png)
主键顺序插入
- 插入效率比乱序高。
![Pasted image 20251112205811](进阶photos/Pasted%20image%2020251112205811.png)
大批量插入数据使用load指令进行插入。
![Pasted image 20251112205852](进阶photos/Pasted%20image%2020251112205852.png)
![Pasted image 20251112205952](进阶photos/Pasted%20image%2020251112205952.png)
执行上面的指令可加载。
![Pasted image 20251112210131](进阶photos/Pasted%20image%2020251112210131.png)
执行上面的指令能够查看这个指令开启还是关闭的状态。
![Pasted image 20251112210241](进阶photos/Pasted%20image%2020251112210241.png)
这样就能够成功打开开关。开启从本地导入数据的开关。
![Pasted image 20251112210901](进阶photos/Pasted%20image%2020251112210901.png)
插入数据。
![Pasted image 20251112210914](进阶photos/Pasted%20image%2020251112210914.png)

## 主键优化
![Pasted image 20251112211059](进阶photos/Pasted%20image%2020251112211059.png)
![Pasted image 20251112211139](进阶photos/Pasted%20image%2020251112211139.png)
表段区页行数据字段。
### 页分裂
![Pasted image 20251112211334](进阶photos/Pasted%20image%2020251112211334.png)
![Pasted image 20251112211720](进阶photos/Pasted%20image%2020251112211720.png)
链表指针会被重新设置。
### 页合并
 ![Pasted image 20251112211843](进阶photos/Pasted%20image%2020251112211843.png)
 ![Pasted image 20251112212008](进阶photos/Pasted%20image%2020251112212008.png)
 ![Pasted image 20251112212029](进阶photos/Pasted%20image%2020251112212029.png)
### 主键设计原则
![Pasted image 20251112212146](进阶photos/Pasted%20image%2020251112212146.png)
![Pasted image 20251112212205](进阶photos/Pasted%20image%2020251112212205.png)
![Pasted image 20251112212217](进阶photos/Pasted%20image%2020251112212217.png)
- UUID生成是无序的，并且比较长。
![Pasted image 20251112212250](进阶photos/Pasted%20image%2020251112212250.png)

## `order by`优化
![Pasted image 20251112212548](进阶photos/Pasted%20image%2020251112212548.png)
using index 效率比较高。
![Pasted image 20251112213321](进阶photos/Pasted%20image%2020251112213321.png)
 ![Pasted image 20251112213647](进阶photos/Pasted%20image%2020251112213647.png)
 ![Pasted image 20251112213819](进阶photos/Pasted%20image%2020251112213819.png)
 先按第一个，再按第二个。
 ![Pasted image 20251112213915](进阶photos/Pasted%20image%2020251112213915.png)

## `groupby`优化
![Pasted image 20251112225652](进阶photos/Pasted%20image%2020251112225652.png)
![Pasted image 20251112225832](进阶photos/Pasted%20image%2020251112225832.png)
创建联合索引。
![Pasted image 20251112225949](进阶photos/Pasted%20image%2020251112225949.png)


## limit优化
![Pasted image 20251112230041](进阶photos/Pasted%20image%2020251112230041.png)
查询第一页的数据。
![Pasted image 20251112230137](进阶photos/Pasted%20image%2020251112230137.png)
大数据量，越往后性能越低。
![Pasted image 20251112230352](进阶photos/Pasted%20image%2020251112230352.png)
![Pasted image 20251112230415](进阶photos/Pasted%20image%2020251112230415.png)
使用子查询进行优化。

## `count`优化
![Pasted image 20251112230509](进阶photos/Pasted%20image%2020251112230509.png)
？优化？自己计数。
![Pasted image 20251112230634](进阶photos/Pasted%20image%2020251112230634.png)
上面是几种用法。
![Pasted image 20251112230841](进阶photos/Pasted%20image%2020251112230841.png)
查询得到的每个数据都会加1
之后进行累加。
![Pasted image 20251112231027](进阶photos/Pasted%20image%2020251112231027.png)
相对来说`count(*)`效率最高。
![Pasted image 20251112231122](进阶photos/Pasted%20image%2020251112231122.png)
## `update`优化
必须根据索引字段进行更新，不然行锁会变成表锁。
![Pasted image 20251112233440](进阶photos/Pasted%20image%2020251112233440.png)
![Pasted image 20251112233449](进阶photos/Pasted%20image%2020251112233449.png)
## 总结
![Pasted image 20251112234239](进阶photos/Pasted%20image%2020251112234239.png)
