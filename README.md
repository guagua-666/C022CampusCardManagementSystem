<p><h1 align="center">22.基于swing的校园卡管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

22.基于swing的校园卡管理系统。根据项目目录中的源码整理：项目类型为Java 桌面应用。核心类包括 SchoolCardController、BeanUtils、BaseFrame、BaseWindow、CardManagerPage、ChangeValue。具体模块见下文。

### 访问与账号

- 用户名: admin  密码: 123456

### 技术实现

- 前端：Java Swing / AWT
- 后端：Java SE（桌面应用）
- 数据访问：本地文件 / 内存数据（以源码为准）
- 项目类型：Java 桌面应用

### 核心代码模块

- 核心类：SchoolCardController、BeanUtils、BaseFrame、BaseWindow、CardManagerPage、ChangeValue、ConsumeInfo、CreditInfo、DelCode、GlobalCache、Layer、LoginPage

### 主要功能

- 核心处理类 / 入口：SchoolCardController、BeanUtils、BaseFrame、BaseWindow、CardManagerPage、ChangeValue、ConsumeInfo、CreditInfo
- 数据访问与实体：BeanUtils

### 运行提示

- 注意： 界面出现乱码的话，环境变量中添加-Dfile.encoding=GB18030
- 一. schoolcard.txt文档相等于校园卡的数据表.
- 第一列: 校园卡主键
- 第二列: 校园卡密码
- 第三列: 校园卡余额
- 第四列: 校园卡挂失(1:挂失,0:未挂失)
- 第五列: 校园卡用户名
- 第六列: 校原卡是否已删除(1:删除,0:未删除)
- 二. credit.txt文档相等于充值的数据表.
- 第一列: 充值记录主键
- 第二列: 校园卡主键
- 第三列: 校园卡充值金额
- 第四列: 校园卡充值时间
- 三. consume.txt文档相等于消费的数据表.
- 第一列: 消费记录主键
- 第三列: 校园卡消费金额
- 第四列: 校园卡消费时间

## 环境

- <b>IntelliJ IDEA 2009.3</b>

- <b>JDK 1.8</b>


## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

