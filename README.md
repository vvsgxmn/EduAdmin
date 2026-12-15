# 基于SpringBoot+Vue的教务系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向高校教学运行与学籍管理场景的智慧教务平台，针对传统高校教务中学院专业基础台账分散、手工排课易引发教师教室冲突、选课规则与容量难严格控制以及考勤成绩调课流程不透明等痛点，将组织架构建档、开课排课、学生自主选课、课堂考勤点名、成绩GPA核算与调课审批整合于统一平台，构建“基础建档—开课排课—选课履约—考评归档”的教学闭环。

系统采用 Spring Boot + Vue 3 前后端分离架构，基于 JWT 鉴权实现学生、教师与教务管理员三端权限隔离；后端强制校验选修限选两门、CAS容量扣减、节次冲突拦截及教师教室排课防冲突规则，适合作为毕业设计、课程设计与高校信息化管理系统参考。

## 主要功能模块

- **三角色统一门户认证**：支持学生、教师与教务管理员统一登录注册，基于 JWT 令牌与路由拦截器按身份分流至对应工作台，并支持个人档案与头像维护
- **学院专业与基础建档**：管理中台支持高校学院、专业、行政班级、教学楼教室及学年学期的层级化建档维护，为全校排课与学籍管理提供标准化基础数据支撑
- **智能开课与排课冲突检测**：管理员配置全校课程库并绑定学期、授课教师、教室与周次节次生成教学任务，后端自动拦截教师或教室时段冲突并校验容量下限
- **学生自主选课与强规则校验**：学生端可在选课窗口期浏览可选选修课程并执行选课或退选，系统严格执行仅选修自选、每学期限选两门、防重选及CAS防超选控制
- **学期周历课表可视化**：面向学生与教师提供结构化周历课表网格组件，直观呈现每周各节次课程名称、授课教师、上课地点及周次范围，支持按学期动态切换
- **教师授课与课堂考勤点名**：教师可在授课中心查看名下教学任务与选课学生花名册，发起课堂考勤点名登记出勤、迟到、请假与缺勤状态，学生端同步查阅考勤明细
- **成绩录入与GPA成绩单**：教师支持按平时成绩与期末成绩权重录入评定学生课程成绩，学生端实时查看官方成绩单、学分绩点与 GPA 统计，管理端支持全校成绩监督
- **线上调课申请与审批闭环**：教师因故需调整上课时间或地点时可在线提交调课申请并说明原因，教务管理员在后台审核通过或驳回后自动留存审批流转记录
- **教务首页看板与通知公告**：管理首页聚合全校师生规模、在开课程、选课人次与待审调课等核心指标，并支持向全校师生定向发布重要教务通知与考试安排公告

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus + JWT + Hutool + Lombok
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/eduadmin/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/eduadmin/%E5%AD%A6%E7%94%9F%E9%A6%96%E9%A1%B5.png" alt="学生首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/eduadmin/%E5%AD%A6%E6%9C%9F%E5%91%A8%E5%8E%86%E8%AF%BE%E8%A1%A8.png" alt="学期周历课表" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/eduadmin/%E5%AD%A6%E6%9C%9F%E8%87%AA%E4%B8%BB%E9%80%89%E8%AF%BE.png" alt="学期自主选课" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/eduadmin/%E6%95%99%E5%B8%88%E6%8E%88%E8%AF%BE%E4%B8%AD%E5%BF%83.png" alt="教师授课中心" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/eduadmin/%E8%AF%BE%E5%A0%82%E8%80%83%E5%8B%A4%E7%82%B9%E5%90%8D.png" alt="课堂考勤点名" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/eduadmin/%E7%AE%A1%E7%90%86%E9%A6%96%E9%A1%B5.png" alt="管理首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/eduadmin/%E4%B8%93%E4%B8%9A%E7%AE%A1%E7%90%86.png" alt="专业管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/eduadmin/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/eduadmin/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/eduadmin/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
