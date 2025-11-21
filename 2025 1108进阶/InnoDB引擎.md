# 逻辑存储结构
![Pasted image 20251116201719](进阶photos/Pasted%20image%2020251116201719.png)
表空间（ibd文件）：一个mysql实例能够对应多个表空间，用于存储记录、索引等数据。
![Pasted image 20251116202101](进阶photos/Pasted%20image%2020251116202101.png)
![Pasted image 20251116202118](进阶photos/Pasted%20image%2020251116202118.png)
![Pasted image 20251116202142](进阶photos/Pasted%20image%2020251116202142.png)
![Pasted image 20251116202201](进阶photos/Pasted%20image%2020251116202201.png)
![Pasted image 20251116202355](进阶photos/Pasted%20image%2020251116202355.png)
# 架构
![Pasted image 20251116202444](进阶photos/Pasted%20image%2020251116202444.png)
## 内存结构
![Pasted image 20251116203054](进阶photos/Pasted%20image%2020251116203054.png)
![Pasted image 20251116203511](进阶photos/Pasted%20image%2020251116203511.png)
![Pasted image 20251116203630](进阶photos/Pasted%20image%2020251116203630.png)
![Pasted image 20251116210059](进阶photos/Pasted%20image%2020251116210059.png)
![Pasted image 20251116210322](进阶photos/Pasted%20image%2020251116210322.png)
![Pasted image 20251116210301](进阶photos/Pasted%20image%2020251116210301.png)
默认开启状态。
![Pasted image 20251116210341](进阶photos/Pasted%20image%2020251116210341.png)
## 磁盘结构

### 系统表空间

![Pasted image 20251116211044](进阶photos/Pasted%20image%2020251116211044.png)
### 独立表空间
![Pasted image 20251116211124](进阶photos/Pasted%20image%2020251116211124.png)
默认是开启的。
每一张表都有一个默认的表空间文件。
包括数据索引。
### 通用表空间
![Pasted image 20251116211221](进阶photos/Pasted%20image%2020251116211221.png)
需要通过语法进行创建才会有。
![Pasted image 20251116211255](进阶photos/Pasted%20image%2020251116211255.png)
![Pasted image 20251116211312](进阶photos/Pasted%20image%2020251116211312.png)
### 撤销表空间
![Pasted image 20251116211437](进阶photos/Pasted%20image%2020251116211437.png)
### 临时表空间
![Pasted image 20251116211457](进阶photos/Pasted%20image%2020251116211457.png)
### 双写缓冲区
![Pasted image 20251116211558](进阶photos/Pasted%20image%2020251116211558.png)
### 重做日志
![Pasted image 20251116212053](进阶photos/Pasted%20image%2020251116212053.png)
## 后台线程
![Pasted image 20251116212154](进阶photos/Pasted%20image%2020251116212154.png)

![Pasted image 20251116212226](进阶photos/Pasted%20image%2020251116212226.png)
![Pasted image 20251116212232](进阶photos/Pasted%20image%2020251116212232.png)
![Pasted image 20251116212332](进阶photos/Pasted%20image%2020251116212332.png)
![Pasted image 20251116212337](进阶photos/Pasted%20image%2020251116212337.png)
![Pasted image 20251116212424](进阶photos/Pasted%20image%2020251116212424.png)
# 事务原理
![Pasted image 20251116212619](进阶photos/Pasted%20image%2020251116212619.png)
![Pasted image 20251116212626](进阶photos/Pasted%20image%2020251116212626.png)
ACID
![Pasted image 20251116213000](进阶photos/Pasted%20image%2020251116213000.png)
## redo log
![Pasted image 20251116213056](进阶photos/Pasted%20image%2020251116213056.png)
记录单次数据的变化。
![Pasted image 20251116214349](进阶photos/Pasted%20image%2020251116214349.png)
保证事务的持久性。
## undo log
![Pasted image 20251116214430](进阶photos/Pasted%20image%2020251116214430.png)
执行失败进行回滚是需要使用undo log进行回滚。
# MVCC
多版本并发控制
![Pasted image 20251116225635](进阶photos/Pasted%20image%2020251116225635.png)
![Pasted image 20251116225759](进阶photos/Pasted%20image%2020251116225759.png)
![Pasted image 20251116225840](进阶photos/Pasted%20image%2020251116225840.png)
![Pasted image 20251116225949](进阶photos/Pasted%20image%2020251116225949.png)
## 实现原理
### 记录中的隐藏字段
![Pasted image 20251116230229](进阶photos/Pasted%20image%2020251116230229.png)
![Pasted image 20251116230527](进阶photos/Pasted%20image%2020251116230527.png)
查看对应的表空间文件。
### undo log日志
![Pasted image 20251116230711](进阶photos/Pasted%20image%2020251116230711.png)
![Pasted image 20251116231459](进阶photos/Pasted%20image%2020251116231459.png)
相当于是版本链。
### `readview`
![Pasted image 20251116231926](进阶photos/Pasted%20image%2020251116231926.png)
![Pasted image 20251116232157](进阶photos/Pasted%20image%2020251116232157.png)

![Pasted image 20251116232322](进阶photos/Pasted%20image%2020251116232322.png)
![Pasted image 20251116232346](进阶photos/Pasted%20image%2020251116232346.png)
![Pasted image 20251116232754](进阶photos/Pasted%20image%2020251116232754.png)
![Pasted image 20251116232941](进阶photos/Pasted%20image%2020251116232941.png)
找到最近一个可提交的记录。
上面是rc

![Pasted image 20251116233227](进阶photos/Pasted%20image%2020251116233227.png)
# 总结
![Pasted image 20251116233429](进阶photos/Pasted%20image%2020251116233429.png)
