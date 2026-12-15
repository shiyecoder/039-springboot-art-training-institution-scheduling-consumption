# 艺术培训机构排课与课时消耗管理系统

**项目编号** `039`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 039，艺术培训机构排课与课时消耗管理系统」。具体材料以回复为准。

## 项目简介

系统面向音乐、美术、舞蹈等中小型培训机构，管理课程、教师、教室、学员、课包、线下收费、固定/预约排课、考勤、课时扣减、请假补课、作品档案和续费提醒。不接入在线支付与直播授课。

#### 适用角色

- **学员/家长**　查看课表、请假、预约、查看剩余课时、课堂点评和作品。
- **教师**　维护可授课时间、考勤、课堂记录、点评、作业和学员阶段评估。
- **教务人员**　建班、分班、排课、调课、处理请假补课、课时异常和教室。
- **机构管理员**　维护课程、课包、价格、教师、线下收费台账、权限和统计。

#### 核心功能

- **课包管理**　课程、总课时、有效期、赠送课时、原价、优惠和退费说明。
- **班级管理**　班级名称、课程、级别、教师、人数、固定上课时间和学员。
- **排课管理**　批量生成固定课次，一对一课程由学员在教师可用时段预约。
- **请假管理**　学员在截止前请假可保留课时，超时请假按机构规则扣减。
- **考勤扣课**　教师记录到课、请假、缺席、补课，课次复核后从对应课包扣减。
- **补课安排**　有可补资格的记录可预约补课班/时段，完成后关闭补课权益。
- **课堂记录**　教师填写授课内容、学员表现、作业和下次目标，上传作品。

排课与课时记录列表默认按“待本人处理优先、更新时间倒序”排列，并提供全部、待办、处理中、已完成和异常等快捷标签。

关联区域展示培训班级与排课与课时记录的上下游关系。点击关联编号在新页签或抽屉打开详情。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统同时校验教师可用时间、教室适用类型、学员已报课程和连堂休息要求，并对冲突给出原因及可替代时段。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

- **签到课消页**　单独呈现“教师教室学员三方冲突排课”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **课次**　待上课→进行中→待考勤复核→已完成，可转已调课/已停课。
- 课包过期或剩余课时不足时不得新预约，已确认课次需人工处理。
- 课时扣减后不直接修改余额，申诉通过时生成退回课时流水。

- **主流程**　课程建档→学员报名→班级排课→签到上课→课时扣减→结课评价。

#### 系统设计

**技术要求**

教师资质、课程封面、线下收费凭证、学员作品和课堂附件使用上传组件。排课统一校验教师、教室、班级和学员冲突，课时扣减使用事务。

#### 可演示的业务场景

**统计与验收**

统计课程热度、班级满班率、教师课时、教室利用率、到课率、请假率、剩余课时、续费预警和课时异议。验收覆盖课包生效、排课冲突、一对一预约、调课、请假规则、课时事务、补课和异议退课时。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/039/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 039」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
