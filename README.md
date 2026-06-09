# 尚马AIAgent课程

# 第一阶段：Java 筑基篇

> 目标：掌握 Java 编程基础与数据库核心，独立完成 CRUD 操作，理解数据库设计规范。

## 1. Java 语言基础

### 1.1 Java 入门

- 软件分类
- Java 语言发展史
- Java 平台概述
- JRE、JDK、JVM 概念与关系
- Java 跨平台特性原理
- JDK 下载与安装配置
- 环境变量（JAVA_HOME / Path）配置
- HelloWorld 程序编写、编译、运行
- 常用 DOS 命令
- Java 编码规范
- IDE（IntelliJ IDEA）安装与基本使用
- IDEA 快捷操作
- 关键字概念与特点
- 注释
- 字面量类型
- 转义字符
- 常见码表

### 1.2 变量与运算符

- 变量概述与定义格式
- 标识符命名规则与规范
- 数据类型分类
- 基本数据类型
- 类型转换
- 运算符
- 运算符优先级
- Scanner 键盘录入

### 1.3 流程控制语句

- 顺序结构
- 选择结构
- 循环结构
- 循环嵌套
- 跳转控制
- 死循环与循环标签

### 1.4 数组

- 数组定义格式与初始化
- 数组元素访问
- 数组遍历
- 数组内存图
- 数组常见异常
- 二维数组定义与遍历
- 数组常见操作
- 冒泡排序与选择排序

### 1.5 方法

- 方法概述与定义格式
- 方法调用
- 方法参数传递
- 方法重载
- 方法递归
- 文档注释与 JavaDoc

## 2. 面向对象编程

### 2.1 面向对象基础

- 面向对象思想概述
- 类的定义
- 对象的创建与使用
- 对象内存图
- 成员变量与局部变量的区别
- private 关键字与封装
- this 关键字
- 构造方法
- 标准 JavaBean 编写

### 2.2 面向对象进阶

- 封装
- 继承
- 继承中成员变量与成员方法的访问特点
- 方法重写
- super 关键字
- 继承中构造方法的访问特点
- final 关键字
- static 关键字
- 多态
- instanceof 类型判断
- 抽象类
- 接口
- 接口的多实现与接口继承
- 默认方法与静态方法
- 内部类
- 单例模式

### 2.3 面向对象项目实战

- 幸运抽奖系统
- 人机猜拳游戏
- 迷你共享单车系统

## 3. Java 核心 API

### 3.1 Object 类与 String 类

- Object 类概述（所有类的父类）
- toString() 方法
- equals() 方法
- hashCode() 方法
- 浅克隆 / 深克隆
- String 类
- String 构造方法
- String 常用方法
- String 常量池机制
- StringBuilder 与 StringBuffer
- 字符串拼接效率对比

### 3.2 包装类、数学类、日期类

- 装箱与拆箱
- 基本类型与 String 的相互转换
- Integer 缓存机制
- Math 类常用方法
- BigInteger 与 BigDecimal
- Date 类
- SimpleDateFormat 日期格式化
- Calendar 类
- LocalDate / LocalTime / LocalDateTime
- DateTimeFormatte
- Period 与 Duration 日期间隔计算

### 3.3 异常与枚举

- 异常概述与体系
- 运行时异常与编译时异常
- try-catch-finally 异常处理
- throws 声明异常
- throw 抛出异常
- 自定义异常类
- 异常链
- 枚举定义与使用
- 枚举的常用方法
- 枚举构造方法与成员

## 4. 集合框架

### 4.1 集合基础

- 集合Collection / Map
- Collection 接口常用方法
- Iterator 迭代器
- 增强 for 循环
- List 接口
- ArrayList 底层原理
- LinkedList 底层原理
- 数据结构基础

### 4.2 集合进阶

- Set 接口
- HashSet 底层原理
- LinkedHashSet
- TreeSet/红黑树
- 自然排序
- 比较器排序
- Collections 工具类
- 泛型概述与使用
- 泛型通配符
- 类型擦除

### 4.3 Map 映射

- Map 键值对
- HashMap 底层原理
- HashMap 的 put / get 过程
- HashMap 扩容机制
- LinkedHashMap
- TreeMap
- Hashtable
- Properties 集合
- Map 的遍历方式

## 5. IO 流与文件操作

### 5.1 IO 流基础

- File 类
- IO 流分类
- 字节流、字节缓冲流
- 字符流、字符缓冲流
- 编码与解码
- 转换流

### 5.2 IO 流进阶

- 对象序列化与反序列化
- transient 关键字
- serialVersionUID
- 打印流
- 标准输入输出流
- Properties 与配置文件读写
- 文件夹的递归删除
- 文件过滤器

### 5.3 Lombok、JUnit

- Lombok 常用注解
- JUnit 单元测试

### 5.4 Stream

- Stream 的获取方式
- Stream 中间操作
- Stream 终端操作
- Stream 收集器

## 6. 多线程

### 6.1 线程基础

- 进程与线程概念
- 线程创建
- 线程常用方法
- 线程生命周期
- 线程安全问题产生原因
- synchronized 同步代码块/同步方法
- Lock 锁
- 死锁

### 6.2 线程进阶

- 线程通信
- 生产者消费者模式
- 线程池概述与好处
- Executors 创建线程池
- ThreadPoolExecutor 自定义线程池
- 线程池工作流程
- 线程池拒绝策略
- Callable + 线程池提交
- volatile 关键字
- Atomic 原子类
- CountDownLatch / CyclicBarrier / Semaphore
- ConcurrentHashMap
- JDK17 新特性

## 7. 反射与注解

### 7.1 反射

- Class 类与获取 Class 对象的三种方式
- 反射获取构造方法 / 成员变量 / 成员方法
- 反射创建对象
- 反射操作私有成员
- 反射在框架中的应用
- 反射实现任意对象的克隆

### 7.2 注解

- 注解概述与作用
- 常见内置注解
- 元注解
- 自定义注解
- 注解处理器

## 8. MySQL 数据库

### 8.1 MySQL 基础

- 数据库概述与安装
- SQL 分类（DDL / DML / DQL / DCL）
- DDL：数据库操作 / 表操作
- DML：数据操作
- DQL：单表查询 / 聚合函数 / 分组查询 / 多表查询 / 子查询

### 8.2 MySQL 进阶

- 约束（主键 / 外键 / 唯一 / 非空 / 默认 / 检查）
- 表关系（一对一 / 一对多 / 多对多）
- 数据库三大范式
- 事务（ACID 特性）
- 事务隔离级别
- 事务并发问题
- 索引概述与分类
- 索引底层原理
- 索引优化
- SQL 优化
- 视图
- 存储过程与函数
- 触发器
- 数据库备份与恢复

### 8.3 MySQL 练习

- 多表联查综合练习
- 复杂 SQL 语句编写
- 选做题（进阶 SQL 难题）

## 9. JDBC 数据库连接

### 9.1 JDBC 基础

- Java 连接数据库的标准 API
- JDBC 核心接口
- JDBC 连接数据库步骤
- DriverManager 驱动管理
- Statement 执行 SQL
- ResultSet 结果集处理
- JDBCUtils 工具类封装

### 9.2 JDBC 进阶

- PreparedStatement
- 批处理
- 事务管理
- 数据库连接池
- SQL 注入攻击与防御
- DAO 设计模式
- 三层架构（表现层 / 业务层 / 持久层）

## 10 网络

- ip地址
- 端口号
- UDP协议
- 网络聊天
- TCP协议
- 网络文件传递

------

# 第二阶段：Web 全栈开发篇

> 目标：掌握SpringBoot框架，掌握Vue前端框架，掌握Raw Code LLM

## 1、核心框架

### 1.1 Maven

- Maven 安装与配置
- Maven 仓库
- Maven 坐标
- Maven 依赖管理
- Maven 生命周期
- Maven 插件
- Maven 聚合与继承
- Maven 常见问题与解决方案

### 1.2 SpringBoot基础

- SpringBoot 概述
- 项目创建方式
- SpringBoot 父工程
- 启动器
- 启动类
- 嵌入式服务器
- 配置文件
- YAML 语法
- 多环境配置
- 属性注入
- SpringBoot 自动配置原理
- 启动流程源码分析

### 1.3 SpringMVC

- SpringMVC 执行流程
- 基于注解的 SpringMVC 配置
- 请求参数接收
- 日期类型转换
- 文件参数
- 返回值处理
- RESTful 风格支持
- 静态资源处理
- 中文乱码解决
- 请求转发与重定向
- 拦截器（Interceptor）与过滤器的区别
- 拦截器配置与使用场景
- 全局异常处理
- 数据校验
- JSON 序列化配置
- 跨域处理

### 1.4 Spring 高级特性

- AOP 扩展与涉及注解
- AOP 实战
- 声明式事务概念与核心原理
- 事务注解详解
- 事务传播行为详解
- Bean 生命周期
- 核心容器原理

### 1.5 SpringBoot进阶

- SpringBoot 整合 Druid 连接池与监控
- SpringBoot 整合 Lombok
- SpringBoot 整合 日志
- SpringBoot Actuator 健康监控
- SpringBoot Admin 可视化监控
- 自定义 starter
- 热部署
- 项目打包部署

## 2. 持久层框架

### 2.1 MyBatis

- MyBatis 环境搭建
- MyBatis 核心配置文件
- 映射文件
- CRUD 操作
- 参数传递
- 结果映射
- 动态 SQL
- 多表查询
- 延迟加载
- MyBatis 注解开发
- 分页插件
- MyBatis 缓存机制
- MyBatis 缓存策略
- 自定义 TypeHandler
- MyBatis Generator
- MyBatis 日志配置
- 批量操作性能优化

### 2.2 MyBatis-Plus

- MyBatis-Plus 概述
- 环境搭建与配置
- 实体类映射
- 主键策略
- BaseMapper 通用 CRUD
- 条件构造器
- 条件方法
- 分页插件
- 分页查询
- 逻辑删除
- 自动填充
- 乐观锁
- 代码生成器
- 多数据源配置
- MyBatis-Plus 与 MyBatis 共存

### 2.3 Redis 基础

- NoSQL 概念与 Redis 概述
- Redis 安装与启动
- Redis 五大数据类型（String /Hash /List /Set /SortedSet）
- Redis 通用命令
- Redis 配置文件（redis.conf）
- Redis 持久化：RDB（快照）与 AOF（追加文件）
- RDB 与 AOF 的优缺点对比与混合持久化
- SpringBoot 整合 Redis

### 2.4 阶段练习

- 知识点整合

## 3、通信

### 3.1 WebSocket实时通信

- WebSocket vs HTTP 轮询 vs SSE 对比
- SpringBoot 整合 WebSocket
- 多人聊天室实现
- 前端 WebSocket 集成
- 心跳机制与断线重连

### 3.2 定时任务

- 异步任务
- 异步任务线程池配置
- 定时任务
- Cron 表达式详解
- 定时任务应用场景
- 分布式定时任务
- SpringBoot 整合 XXL-JOB

### 3.3 云存储&Excel操作

- SpringBoot 文件上传
- 前端 FormData 上传
- OSS 文件下载
- OSS 对象存储集成
- EasyExcel 导入导出

### 3.4 远程接口调用

- RestTemplate 概述与使用
- GET / POST 请求发送
- 请求头设置与参数传递
- 响应处理
- 远程调用异常处理
- 连接池配置
- 开放平台 API 调用实战
- Hutool 工具类简化 HTTP 调用

### 3.5 JSON Web Token

- Token 认证 vs Session 认证对比
- JWT 概述与构成
- JWT 生成与解析
- JWT 有效期与刷新 Token 机制
- JWT 在前后端分离项目中的使用
- 拦截器校验 JWT
- JWT 安全性注意事项

## 4、RAW Code LLM

### 4.1 大模型协议

- OpenAI 兼容 Chat Completions API 格式
- 请求体
- 响应 JSON 解析
- API Key 认证方式
- 国产模型支持（通义千问 / DeepSeek / 豆包，均兼容 OpenAI 格式）

### 4.2 RestTemplate 调用实战

- 构造请求体 → 设置请求头 → 发送 POST → 解析响应
- 异常处理
- **实战**：远程同步每日新闻

### 4.3 流式响应手动解析

- stream: true 的 SSE 协议格式
- BufferedReader 逐行读取流式响应
- 手动解析 delta.content
- **实战**：控制台打字机效果输出 AI 回答

### 4.4 工具类封装

- 封装 LLMHttpClient（同步 + 流式）
- 简化版 Spring AI Alibaba ChatClient

## 5. 前端基础

### 5.1 Web 基础

- HTML5 核心标签
- CSS3 核心

### 5.2 JavaScript基础

- JavaScript 概述
- JS 引入方式
- 变量 / 数据类型 / 运算符 
- 流程控制
- 函数定义 / 参数 / 返回值 / arguments
- 作用域
- 对象 / 内置对象
- 数组常用方法 / 字符串常用方法
- DOM 获取元素 / 操作元素
- DOM 节点操作
- DOM 事件
- 常用事件 / 事件对象 / 事件流

### 5.3 JavaScript进阶

- localStorage 与 sessionStorage
- Cookie 基础
- JSON 数据格式
- Ajax 基础
- Fetch API
- Promise异步编程
- async / await
- ES6+ 新特性

## 6. 前端框架

### 6.1 Vue.js 基础

- Vue 概述与 MVVM 模式
- Vue 实例与生命周期
- 模板语法
- 常用指令
- 计算属性
- 侦听器
- 样式绑定
- 事件处理与修饰符
- 表单输入绑定
- 组件基础
- 插槽
- 动态组件与异步组件
- 组合式 API
- Vue Router
- Pinia 状态管理

### 6.2 Vite 构建工具

- 快速冷启动 / HMR
- Vite 项目创建
- Vite 配置
- 资源处理与路径别名
- 环境变量与模式
- 代理配置
- 构建与部署

### 6.3 Element Plus UI 组件库

- Element Plus 概述与安装
- 布局组件 / 基础组件 / 表单组件 / 数据展示组件 / 导航组件 / 反馈组件
- 实战：使用 Element Plus 搭建管理后台页面

### 6.4 AI智能陪聊页面

- AI 对话接口调用
- 文字陪聊/文生图/图生图/文生视频/图生视频

## 7. 运维基础

### 7.1 Git

- Git 工作流程
- 核心命令
- 分支管理与冲突解决
- Gitee 远程仓库
- IDEA 可视化 Git 操作

### 7.2 Linux

- Rocky Linux 虚拟机安装
- 常用命令
- vi / vim 编辑器基本操作
- 软件安装
- SSH 远程连接与密钥配置
- Java项目发布

### 7.3 Docker基础

- Docker 概述
- Docker 核心概念
- Docker 安装
- Docker 镜像操作
- Docker 容器操作
- Docker 数据卷
- DockerFile
- 使用 DockerFile 构建自定义镜像

### 7.4 Nginx

- 高性能 HTTP 和反向代理服务器
- Nginx 安装与启动
- Nginx 配置文件
- 虚拟主机配置
- 反向代理配置
- 负载均衡配置
- 动静分离配置
- 静态文件服务器搭建
- 发布前端项目

## 8. 陪玩平台

### 8.1 项目概述

构建一个在线陪玩服务平台，含两大角色：

- **真人陪玩师**：经过认证的专业陪玩，提供游戏陪玩 / 语音聊天 / 才艺表演等服务
- **AI 智能人**：基于大模型的虚拟陪玩，永不掉线，能聊天、生成图片

### 8.2 技术栈

- **后端**：SpringBoot + MyBatis-Plus + Redis + JWT
- **前端**：Vue3 + Vite + ElementPlus + Pinia + Axios
- **AI 聊天**：Spring AI Alibaba ChatClient
- **实时通信**：WebSocket
- **部署**：Docker + Nginx

### 8.3 核心功能模块

- 用户模块
- 陪玩模块
- 实时聊天模块
- AI 图片生成
- AI 短视频生成

# 第三阶段： 微服务&SpringAIAlibaba

> 目标：掌握微服务架构、掌握SpringAI、掌握企业中间件

## 1、SpringCloudAlibaba

### 1.1 Docker 进阶

- Docker Network
- 容器间通信（--link / 自定义网络）
- Docker Compose 多容器编排
- docker-compose.yml 文件详解
- Docker Compose 常用命令
- Docker Compose 一键部署微服务
- Docker 仓库

### 1.2 微服务基本概念

- 单体架构 vs 分布式架构 vs 微服务架构
- 集群概念
- 分布式概念
- CAP 理论
- BASE 理论
- 微服务拆分原则（单一职责 / 高内聚低耦合 / 独立部署）
- 微服务优缺点

### 1.3 Nacos

- Nacos 概述与安装
- 服务注册与发现
- 服务提供者与消费者
- Nacos 配置管理

### 1.4  LoadBalancer

- 负载均衡概述
- 负载均衡策略
- Spring Cloud LoadBalancer
- 自定义负载均衡策略

### 1.5 OpenFeign

- 声明式 HTTP 客户端
- OpenFeign 基本使用
- @FeignClient
- Feign 日志配置 /  超时配置
- Feign 与 RestTemplate 对比
- Feign 请求拦截器

### 1.6 Gateway 网关

- Spring Cloud Gateway 核心概念
- Gateway 路由配置
- Gateway 断言工厂
- Gateway 过滤器
- Gateway 跨域配置
- Gateway 限流

### 1.7 Sentinel 

- 流量防卫兵
- Sentinel 控制台部署
- 流控规则 / 降级规则 / 热点规则 / 系统规则 / 授权规则
- @SentinelResource 注解
- Sentinel 持久化

### 1.8 Seata

- 分布式事务
- Seata 概述与架构
- AT 模式原理
- Seata 整合 Spring Boot
- @GlobalTransactional 注解
- 分布式事务实战场景

### 1.9 SpringSecurity

- 安全认证服务
- Security整合Gateway权限拦截
- Feign 拦截器传递 Token
- 网关层统一鉴权

## 2、中间件

### 2.1 Redis 进阶

- Redis 6.x 新特性
- Redis 主从复制深入
- 哨兵模式深入
- Cluster 集群深入
- Redis 与数据库一致性方案深入
- RDB/AOF混合持久化
- Redis 性能优化

### 2.2 RocketMQ 基础

- 消息队列概述
- RocketMQ 核心概念
- RocketMQ 部署
- RocketMQ 消息发送
- RocketMQ 消息消费
- 消息顺序
- 消息过滤
- 延迟消息
- 整合SpringCloud

### 2.3 ElasticSearch 

- 分布式全文搜索引擎
- ES 核心概念
- ES 安装与配置
- Kibana 可视化工具
- IK 分词器安装与配置
- 索引操作 / 文档操作
- DSL 查询 / 复合查询
- 聚合查询 / 分页查询
- 拼音分词器
- 自动补全
- 自定义文档得分
- 高亮显示
- 地理位置查询
- SpringBoot 整合 ElasticSearch
- ElasticsearchRestTemplate
- ES 与 MySQL 数据同步方案

### 2.4 ShardingJDBC 

- 分库分表概念
- 分库分表产生原因
- 分片键选择原则
- MySQL 主从同步原理
- 主从同步延迟问题与解决方案
- ShardingJDBC 概述
- 环境搭建与依赖配置
- 水平分表配置
- 水平分库配置
- 分片算法
- 广播表配置
- 绑定表配置
- 读写分离配置
- 分布式主键
- 分布式事务整合

## 3、Spring AI Alibaba AI Agent

### 3.1 快速入门

- API-Key 获取
- 系统环境变量配置
- 依赖配置
- ChatClient
- 同步调用
- 流式输出

### 3.2  @Tool 注解

- `@Tool` 注解概念
- 工具声明即文档
- 返回值规范
- @Tool 与 Function Calling 的关系
- 从简单工具到标准协议的演进
- 多个 Tool 组合成能力包

### 3.3 Advisor 链式处理

- CallAdvisor：同步调用流程
- StreamAdvisor：流式调用流程
- Advisor 链洋葱模型+ @Order 优先级规则
- 内置 Advisor 类型
- 实战：日志记录+ 内容安全
- 注册方式

### 3.4 RAG-Milvus 向量数据库

- RAG 核心思想
- Embedding 
- 相似度计算
- 主流向量库对比
- Milvus 核心概念
- 索引类型
- 相似度度量
- Docker Compose 一键部署
- 混合架构：Milvus（向量）+ MySQL
- Spring AI 集成

### 3.5 RAG-Elasticsearch 向量库

- dense_vector 字段映射 + kNN 检索
- 混合检索（BM25 全文关键词 + 向量语义双重召回）
- 索引创建 / 文档向量插入 / kNN 搜索 / 混合检索
- ES 作为 RAG 知识库的向量存储方案

### 3.6 RAG-Graph RAG（知识图谱）

- 图结构知识组织
- Spring AI + Neo4j + Milvus
- Neo4j 安装
- 实体识别 / 关系抽取 / 图谱检索 / 向量检索融合
- 实体增删改 / 关系管理 / 可视化数据查询
- 可视化关系图谱

### 3.7 RAG-Agentic RAG

- LLM 自主判断是否需要检索
- Tools搭配LLM实现AgenticRAG

### 3.8 RAG-优化

- Query Rewriting
- Re-ranking
- 管道流程对比
- 成本分析

### 3.9 ETL Pipeline 文档管道

- 数据仓库 ETL介绍
- Document 数据模型
- DocumentReader / DocumentTransformer / DocumentWriter
- Reader 实现
- Transformer 实现
- VectorStore/ LoggingDocumentWriter
- ETL → RAG 完整数据流
- 三种流水线模式：离线批处理 / 在线实时 / 增量同步
- Word/PDF转知识库
- ETL 定期刷新
- 完整能力矩阵：12 个 ETL 场景

### 3.10 Wiki 知识编译

- obsidianmd
- 本地Wiki知识库搭建
- Karpathy 核心理念
- Wiki三层架构
- 关系发现
- 接口录入知识库数据
- YAML Frontmatter 解析 / Wikilink 解析 
- 死链清理 / 图数据生成
- 知识可视化页面

### 3.11 MCP 协议

- MCP Server介绍
- LLM Host → MCP Client → MCP Server
- MCP Server
- 简化数据源
- 实战MCP 自动路由

### 3.12 ChatMemory

- 短期记忆
- 会话隔离
- Redis 持久化
- MySQL 关键词记忆
- Token 爆炸问题
- 记忆管理策略
- 滑动窗口 + 增量摘要
- 上下文组装顺序

### 3.13 多模态

- 多模态概念
- Spring AI Alibaba 多模态模型支持
- 图片理解
- 火山引擎生图
- 通义万相生图
- 多模态 RAG：图文混合文档的向量化与检索

### 3.14 Agent-AI 自主决策

- Agent 循环ReAct 范式
- 智能知识路由
- LLM 四种角色
- Spring AI Alibaba 的 Agent 抽象

### 3.15 Agent 编排- Function Calling

- 工具注册
- 多工具协同
- Skill 机制
- 实战案例

### 3.16 Multi-Agent 多智能体协作

- Multi-Agent 概念
- Orchestrator 调度模式
- Router Agent → Worker Agent
- Agent 间通信协议 / 任务分解与委托 / 多 Agent 结果投票/仲裁

## 4、短剧智能推荐与剧情分析平台

### 4.1 项目概述

构建一个短剧智能服务平台，核心包含两大模块：

- **短剧服务**：短剧信息的 CRUD、分类管理、评分系统、用户收藏与浏览记录
- **AI 智能对话**：用户通过对话框与 AI 交互，实现智能推荐和剧情分析

### 4.2 技术架构

- 微服务拆分
- Nacos 注册与配置中心
- Gateway 统一入口 + Sentinel 流量控制
- OpenFeign 服务间调用
- RocketMQ 异步处理
- ElasticSearch 短剧全文搜索
- Docker Compose 一键部署全部微服务

### 4.3 短剧服务模块

- 短剧 CRUD
- 分类管理
- 用户评分与评论
- 用户收藏 / 浏览历史记录
- Redis 缓存热门短剧列表 / 排行榜

### 4.4 智能对话模块

- 智能推荐短剧
- 剧情分析助手
- MCP 协议扩展

# 第四阶段：Python & 智能体

> 目标：掌握Python基础，掌握LangChain，掌握LangGraph

## 1. Python 核心

### 1.1 Python 入门与环境

- Python 发展史与应用场景
- Python 开发环境搭建
- PyCharm 安装、设置字体、快捷键、常用设置、调试

### 1.2 Python 基础知识

- 注释、变量以及数据类型
- 标识符和关键字
- 输入函数、输出函数
- 运算符
- 程序类型转换

### 1.3 分支和循环

- if 判断语句、运算符
- if-else 语句
- while 循环
- for 循环
- break、continue

### 1.4 字符串和列表

- 字符串输入与输出
- 下标和切片
- 字符串常见函数
- 列表（list）、列表的循环遍历
- 列表的增删改查、嵌套、切片

### 1.5 字典和元组

- 字典的增删改查与遍历
- 访问元组、修改元组
- 集合（set）

### 1.6 函数

- 函数定义与类型
- 函数参数与返回值
- 函数嵌套
- 局部变量与全局变量
- 递归函数、匿名函数（lambda）

### 1.7 文件操作

- 文件的打开与关闭
- 文件的读写
- 文件读写应用

### 1.8 面向对象

- 定义类、类的构成
- `__init__()` 方法
- 创建对象、理解 self
- 封装（私有方法 / 私有属性）
- `__del__()` 方法
- 继承与多继承
- 多态
- 类属性与实例属性
- 静态方法和类方法

## 2. LangChain 框架与 RAG 技术

### 2.1 LangChain 框架概述

- LangChain 框架概述
- LangChain 的安装与调用

### 2.2 Model I/O

- Message（消息处理）
- Prompt Template（提示词模板）
- Output Parsers（输出解析器）
- Function Calling（函数调用）

### 2.3 Chains与 LCEL

- Chains 的设计理念
- SequentialChain（顺序链）
- RouterChain（路由链）
- LCEL（LangChain Expression Language）
- LCEL vs 旧式 Chain 对比
- RunnablePassthrough / RunnableLambda / RunnableParallel
- 实战：用 LCEL `prompt | llm | output_parser` 一行链式调用替代多行代码

### 2.4 Memory

- Memory 模块的设计理念
- 自定义 Memory 模块
- 内置的 Memory 模块

### 2.5 Agents

- 基于 LangChain 的 Agent 抽象
- 自定义基于 ReAct 范式的 Agents
- 使用 LangChain 定义的 ReAct 策略

### 2.6 Retrieval

- Source 与 Data Loaders（数据加载器）
- Text Splitters（文本分割器）
- Text Embedding Models（文本嵌入模型）
- Vector Store（向量存储）

### 2.7 实战案例：电商商品智能问答助手

- 知识库构建
- RAG 检索增强
- Memory 记忆
- 工具扩展
- 对接到电商项目

## 3. LangGraph 智能体框架

### 3.1 LangGraph 入门

- 从链式到图状的思维转变

### 3.2 图的核心要素

- State（状态）
- Node（节点）
- Edge（普通边：固定跳转）
- Conditional Edge（条件边：根据 LLM 输出动态决定下一步路由，是图状智能体区别于链式智能体的核心机制）
- 循环与迭代：Agent 可以反复执行 Tool → 观察 → 再执行，直到满足退出条件

### 3.3 Graphs

- 图的构建与编译

### 3.4 Memory

- 图中的持久化状态与记忆机制

### 3.5 Agents

- 使用 LangGraph 构建更鲁棒、更可控的智能体

### 3.6 高级应用

- 流式输出（Streaming）技术
- 提升用户体验，减少响应等待时间

### 3.7 实战案例：电商售后工单处理 Agent

-  意图识别
-  数据库查询 Tool
-  知识库 RAG Tool
-  工单生成 Tool
-  Conditional Edge
-  图中记忆
-  体现核心差异
-  接入电商项目

## 4、智能体平台实战

- 企业私有知识库搭建

## 5、面试辅导

## 6、模拟面试



# 尚马AIAgent课程- 各阶段天数

> 前期估算，会根据每个班的实际情况动态调整。

---

## 第一阶段：Java 筑基篇（34天）

| 分类               | 知识点                                              | 估天 |
| ------------------ | --------------------------------------------------- | :--: |
| 1. Java 语言基础   | 入门 + 变量运算符 + 流程控制 + 数组 + 方法          | 7天  |
| 2. 面向对象编程    | 基础 + 进阶(封装/继承/多态/接口/枚举/Lombok) + 项目 | 5天  |
| 3. Java 核心 API   | Object/String + 包装/数学/日期 + 异常/枚举          | 4天  |
| 4. 集合框架        | 集合基础 + 泛型/Map                                 | 3天  |
| 5. IO 流与文件操作 | IO流 + Lombok/JUnit/Stream                          | 2天  |
| 6. 多线程          | 基础 + 进阶 + JDK17新特性                           | 3天  |
| 7. 反射与注解      | 反射 + 注解                                         | 2天  |
| 8. MySQL 数据库    | 基础 + 进阶(约束/范式/事务/索引)                    | 4天  |
| 9. JDBC 数据库连接 | 核心 + 进阶(连接池/DAO/三层架构)                    | 3天  |
| 10.网络            | TCP协议 + UDP协议 + 网络通讯                        | 1天  |
| 第一阶段合计       |                                                     | 34天 |

---

## 第二阶段：Web 全栈开发篇（35天）

| 分类            | 知识点                                                       | 估天 |
| --------------- | ------------------------------------------------------------ | :--: |
| 1、核心框架     | Maven + SpringBoot基础 + SpringMVC + Spring高级 + SpringBoot进阶 | 8天  |
| 2、持久层框架   | MyBatis + MyBatis-Plus + Redis基础 + 知识点整合              | 6天  |
| 3、通信         | WebSocket + 定时任务 + 云存储 + Excel + RestTemplate + JWT   | 4天  |
| 4、RAW Code LLM | 大模型协议 + RestTemplate调用 + 流式解析 + 工具类封装        | 1天  |
| 5、前端基础     | HTML/CSS + JS基础 + JS进阶                                   | 2天  |
| 6、前端框架     | Vue.js + Vite + ElementPlus + AI陪聊页面                     | 4天  |
| 7、运维基础     | Git + Linux + Docker + Nginx                                 | 4天  |
| 8、陪玩平台     | 真人陪玩师 + AI智能人 全栈项目实战                           | 6天  |
| 第二阶段合计    |                                                              | 35天 |

---

## 第三阶段：微服务 & SpringAIAlibaba（33天）

| 分类                       | 知识点                                                       | 估天 |
| -------------------------- | ------------------------------------------------------------ | :--: |
| 1、SpringCloudAlibaba      | Docker进阶 + 微服务概念 + Nacos + LoadBalancer + OpenFeign + Gateway + Sentinel + Seata + SpringSecurity（9个子模块） | 5天  |
| 2、中间件                  | Redis高级/集群  + ElasticSearch + RocketMQ + ShardingJDBC    | 7天  |
| 3、Spring AI Alibaba Agent | 入门 / Tools / Advisor / Milvus / RAG-ES / RAG-Graph / RAG-Agentic / RAG优化 / ETL / Wiki / MCP / ChatMemory / 多模态 / Agent决策 / Function Calling / Multi-Agent | 13天 |
| 4、短剧项目                | 短剧服务 + AI智能推荐 + 剧情分析 + MCP扩展                   | 8天  |
| 第三阶段合计               |                                                              | 33天 |

---

## 第四阶段：Python & 智能体（30天）

| 分类              | 知识点                                                       | 估天 |
| ----------------- | ------------------------------------------------------------ | :--: |
| 1、Python核心     | 入门/基础/分支循环/字符串列表/字典元组/函数/文件/面向对象（8个子模块） | 5天  |
| 2、LangChain框架  | 概述 / Model I/O / Chains+LCEL / Memory / Agents / Retrieval / 电商问答实战（7个子模块） | 9天  |
| 3、LangGraph框架  | 入门 / 核心要素(含条件边) / 图构建 / Memory / Agents / 流式输出 / 售后Agent实战（7个子模块） | 9天  |
| 4、智能体平台实战 | 企业私有知识库搭建                                           | 4天  |
| 5、面试辅导       |                                                              | 1天  |
| 6、模拟面试       |                                                              | 2天  |
| 第四阶段合计      |                                                              | 30天 |

---

## 全会汇总

| 阶段     | 天数  | 核心主题                                                     |
| -------- | :---: | ------------------------------------------------------------ |
| 第一阶段 | 33天  | Java 筑基（语法/OOP/API/集合/IO/多线程/反射/MySQL/JDBC）     |
| 第二阶段 | 35天  | Web 全栈（SpringBoot/MP/Redis/JWT/Vue3/Docker/AI入门）       |
| 第三阶段 | 33天  | 微服务 + AI Agent（CloudAlibaba/RocketMQ/ES/Spring AI全链路/短剧项目） |
| 第四阶段 | 30天  | Python 智能体（Python语法/LangChain/LangGraph/平台实战）     |
| 总计     | 131天 | 约 6 个月（平均每月23天）                                    |