# 基于SpringBoot+Vue的生鲜门店损耗管理与智能补货系统

**项目编号** `NEW-028`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-028，基于SpringBoot+Vue的生鲜门店损耗管理与智能补货系统」。具体材料以回复为准。

## 项目简介

通过每日盘点记录损耗，结合历史销量、天气与促销预测未来需求，给出补货建议并跟踪执行，临期商品自动打折清货，把损耗率压到可控范围。

生鲜门店最大成本是损耗，蔬菜水果当天卖不掉就报废。补货靠店长拍脑袋，雨天订多了烂掉、周末订少了断货，损耗率长期在 10% 以上。

#### 适用角色

- **店员**　每日盘点、上报损耗、执行补货。
- **店长**　审核补货建议、设置促销、查看损耗。
- **采购**　汇总各店需求、下单给供应商。
- **区域经理**　多店对比、损耗率排名。

#### 核心功能

**盘点与损耗**

- **每日盘点**　手机扫码录入实际库存。
- **损耗归因**　分拣、过期、破损、偷盗。

**智能补货**

- **需求预测**　近 28 天销量 + 星期系数 + 天气修正。
- **建议生成**　扣除在途与库存，给出建议量。
- **店长确认**　可调整，调整需填原因。

**临期处理**

- **梯度打折**　按剩余时间自动降价。
- **清货统计**　折价售出 vs 报废的对比。

#### 业务流程与规则

**核心业务流程**

每日闭店盘点，录入实际库存与报损数量。系统按近 28 天销量、星期、天气预测次日需求。生成补货建议（含建议量与理由），店长确认。临期商品自动进入折扣区，按剩余时间梯度降价。月度统计损耗率与缺货率，评估补货准确度。

**关键业务规则**

盘点差异超过 5% 需店长复核。补货建议调整幅度超过 50% 必须填写原因。临期商品未在到期前 1 天售出自动报损。损耗率连续 3 天超过 8% 触发区域经理预警。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **生鲜商品**　相关记录包括商品名、品类、单位、保质期天数、成本价、售价、历史平均损耗率。
- **盘点记录**　相关记录包括门店、商品、盘点日期、账面库存、实际库存、损耗数量、损耗金额。
- **日销量**　相关记录包括门店、商品、日期、销量、销售额、天气。
- **补货建议**　相关记录包括门店、商品、建议日期、建议量、依据说明、店长确认量、待确认、已确认、已下单。
- **临期促销**　相关记录包括门店、商品、折扣、开始、结束、已售。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用生鲜商品、盘点记录、日销量定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-028/10.jpg)

### 功能要点

- 盘点与损耗

- 智能补货

- 临期处理

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-028」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
