# 基于SpringBoot+Vue的咖啡馆管理系统

**项目编号** `A-081`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-081，基于SpringBoot+Vue的咖啡馆管理系统」。具体材料以回复为准。

## 项目简介

随着咖啡文化的普及，越来越多的咖啡馆需要一套高效的线上管理系统来提升运营效率和客户体验。本系统基于 Spring Boot 框架开发，面向咖啡馆的日常经营管理场景，提供客户端在线点单、购物车、在线支付以及后台商品管理、订单管理、员工管理等功能，实现咖啡馆业务的信息化、数字化管理。

#### 适用角色

- **游客**　可浏览商品、查看活动，不可下单。
- **注册客户**　可下单、支付、评价、管理个人信息。
- **管理员**　管理商品、订单、员工、活动、数据统计等。
- 角色ID、角色名称、角色标识。

#### 核心功能

- **用户注册**　填写用户名、密码、邮箱完成注册，密码加密存储。

**系统首页**

- **轮播图展示**　展示咖啡馆活动、新品推荐等宣传图片。
- **热销推荐**　展示销量最高的商品列表（取前 68 个）。
- **活动公告**　展示当前正在进行的优惠活动信息。

**商品浏览与搜索**

- **商品分类展示**　按分类（如：经典咖啡、特调咖啡、甜品、茶饮、简餐）展示商品。
- **商品详情页**　展示商品大图、详细介绍、规格选择（大杯/中杯/小杯）、价格、客户评价。

- **查看购物车**　展示已加入购物车的所有商品，显示小计和总价。

**订单管理（客户端）**

- **订单支付**　点击支付按钮后进入模拟支付页面，确认后完成支付（无需对接第三方支付）。
- **我的订单**　查看所有历史订单，按状态筛选（待支付/制作中/已完成/已取消）。
- **订单详情**　查看某笔订单的商品明细、金额、下单时间、状态。

**客户评价**

- **发表评价**　订单完成后可对已购商品进行评分（15 星）和文字评价。
- **查看评价**　在商品详情页展示其他客户的评价列表。
- **我的评价**　在个人中心查看自己发表过的所有评价。

**活动宣传页**

- **活动列表**　展示所有正在进行的活动（满减、折扣、新品体验等）。
- **活动商品**　展示参与活动的商品列表，直接跳转到商品详情。

**管理员登录**

- **管理员登录**　通过管理员账号密码登录后台管理界面。
- **后台首页**　展示今日订单数、今日销售额、会员总数、商品总数等统计卡片。

- **商品列表**　分页展示所有商品信息，支持按名称搜索、按分类筛选。

**订单管理（后台）**

- **订单列表**　分页展示所有订单，支持按状态、日期范围、订单号搜索。
- **订单详情**　查看订单的完整信息：客户、商品明细、金额、支付状态、时间。
- **订单状态更新**　管理员更新订单状态：待支付 → 已支付 → 制作中 → 已完成。

- **员工列表**　展示所有员工信息（姓名、工号、职位、入职日期、状态）。

**客户管理**

- **客户列表**　分页展示所有注册客户，支持按用户名搜索。
- **查看客户信息**　查看客户的基本信息和订单记录。

- **活动列表**　展示所有活动，显示活动状态（未开始/进行中/已结束）。

- **评价列表**　查看所有客户评价，支持按商品、评分筛选。

**数据统计与分析**

- **销售趋势图**　以折线图展示近 7 天或近 30 天的销售额变化趋势。
- **商品销量排行**　以柱状图展示销量 Top 10 的商品。
- **分类销售占比**　以饼图展示各商品分类的销售额占比。
- **成交单量统计**　按日/周/月维度统计成交订单数量。

- **轮播图管理**　管理首页轮播图的图片和跳转链接。

#### 系统设计

**技术选型**

- **支付模拟**　系统内模拟支付（无需对接第三方）。
- **权限控制**　Spring Security / 拦截器。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/01.jpg)
[![演示视频 00:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/02.jpg)

[![演示视频 00:16](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/03.jpg)
[![演示视频 00:18](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/04.jpg)

[![演示视频 00:50](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/05.jpg)
[![演示视频 00:52](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/06.jpg)

[![演示视频 00:54](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/07.jpg)
[![用户登录页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/08.jpg)

[![整体首页截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/09.jpg)
[![商品列表页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-081/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-081」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
