
## 一、GraphQL背景介绍
存在问题：
* 移动端、PC端展示数据量差异大；
* 业务修改，则需要调整接口； 
* 对于前端而言，组件化开发容易产生“结构过于复杂、数据来源不清晰，代码的可读性变差进而导致维护起来不方便”

基于这些，Facebook于2015年开源了GraphQL
## 二、与REST相比优点：

**1、提高开发速度**

减少了发出请求数，以单个调用来获取所需数据比使用多个请求要容易得多，不仅减少了延迟，还能够降低服务器的压力，加快前端的渲染速度。 此外，GraphQL具有自文档的特点，所以可以省去查找文档了解如何使用API的时间。

**2、提升开发者体验**

GraphQL让端开发者花更少的时间思考如何获取数据。在使用Apollo 时，只需要在UI中声明数据。数据和UI放在一起，阅读代码和编写代码都变得更方便了。 GraphQL之于数据，就如React之于UI。

**3、将复杂的API进行简化和标准化**

GraphQL使开发者可以按照需求自由组合和嵌套对象。对于每个对象都能够获得所需的数据，不多也不少。

**4、提升安全性**

GraphQL需要进行schema验证，而且是强类型的，因为这是它规范的一 部分。同时静态验证也提升了工程师在重构时的信心。此外，GraphQL为客户端提供了控制，它可以频繁更新，而不会因为引入了新类型造成重大变更。另外，因为引入了schema， 所以GraphQL是一种无版本的API。

**5、未来发展与支持**

由Facebook创建，并得到Github，Twitter和AirBnB等行业巨头支持，因此GraphQL作为应用程序系统关键技术的地位应该还是可靠的，无论现在还是将来。

## 三、GraphQL开发
* **服务本身提供的就是针对具体功能的接口，接口只有单一的调用方，不存在想要获取的数据结构不固定的情况，或者说是一次性接口，发布完成后不用再迭代的，那么没必要使用 GraphQL。**
* **服务本身是基础服务，供多方调用，需求不一但对外有统一的输出模型的情况下（如：Github 开放接口，无法确定每个调用者需求是什么），可以使用 GraphQL。**

1、类型介绍
- 内置的标量类型有5种：
整数(Int)、 浮点数(Float)、字符串(String)、布尔值(Boolean)和唯一标识符(ID)，同时还支持自定义标量类型；枚举(enum)类型也是标量类型，它允许字段返回一组限制性字符串集。
- 对象类型：
schema中定义的一个或多个字段的组，定义了应当返回的JSON对象的形式。
- 联合类型

2、使用介绍

GraphQL中操作数据，分为三种，分别是：

query（查询）、mutation（更改）、subscription（订阅） 

API的接口概括起来有CRUD（创建、获取、更改、删除）四类。
query可以覆盖R（获取）的功能，mutation可以覆盖（CUD创建、更改、删除）的功能。

3、开发工具（GraphiQL和GraphQL Play ground）

推荐：([GraphQL Playground](https://www.graphqlbin.com/v2/new))

在开发中开启：

apollo-server中设置（playground:true）

4、文档规范

* 1.字段（Fields）
* 2.参数（Arguments）
* 3.别名（Aliases）
* 4.片段（Fragments）
* 5.操作类型和操作名称（Operation type & name）query、mutation、 subscription

* 6.变量和默认变量（variables）

* 7.指令/自定义指令
存在两个指令：
- @include(if: Boolean) 仅在参数为 true 时，包含此字段。
- @skip(if: Boolean) 如果参数为 true，跳过此字段。

但是在**指令**的支持和使用上，规范和实现是有冲突的。


5、实际应用
 * 后端（apollo-server）：详见项目代码

 * 客户端（apollo-client/ajax/fetch）：详见项目代码

## 四、后续项目中应用发展&问题





