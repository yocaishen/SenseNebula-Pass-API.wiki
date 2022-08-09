# 前言

**概述**

本文档用于为SenseWukong SD设备集成API接口 V0.95版本使用说明指引。

**适用读者对象**

开发工程师、测试工程师、售前工程师。

**免责声明**

商汤的服务是按照现有技术和条件所能达到的现状提供的。商汤会尽最大努力向您提供服务，确保服务的连贯性和安全性。但商汤不能保证其所提供的服务毫无瑕疵，也无法随时预见和防范法律、技术以及其他风险。

**因网络中断、供电中断、病毒、木马、黑客攻击、第三方服务瑕疵、气象灾害等不可抗力所引起的直接或间接系统数据流失、利益损失或事业终止，商汤科技及其员工不为其担负任何责任。**

本手册所提及的产品规格及信息仅供参考，内容亦会随时升级，恕不另行通知。

**隐私保护提醒**

在使用本产品的过程中，您可能会采集人脸、手机号、身份证、邮箱等个人信息。作为个人信息的控制者，您需要遵守所在地区或国家的隐私保护法律法规要求以保障个人的合法权益。

**版本要求**

| **使用产品**        | **软件版本** | **模型版本**                                                                        |
|---------------------|--------------|-------------------------------------------------------------------------------------|
| SenseNebula Pass S7 | V1.0.5       | KM_feature_Feature_R50_BGR_Surveillance_nnie_nart_hisvp-nnie12-int8_b8_4.20.2.model |
|                     |              |                                                                                     |
|                     |              |                                                                                     |

\*仅列举截止本文发布时支持的设备版本，请以最新设备发行说明为主。

| **文档版本** | **修订日期** | **修订内容** |
|--------------|--------------|--------------|
| V1.0         | 2022/07/18   | 新建文档     |
|              |              |              |





# 调用规则

## 使用说明

API接口只有在设备使用单机模式时才能使用全部功能。



## 接口说明

采用HTTP Restful请求调用接口，具体入口地址如下：

https://HOST:PORT/

请求和返回参数格式（如不作特殊说明，请求和返回参数采用以下格式；特殊接口，将做额外的说明）：

Content-type: application/json



## 请求认证说明

访问业务接口时，需要将认证参数放入Header中。目前支持JWT 与Basic Auth两种认证方式，推荐使用JWT认证.

### JWT 认证

请求 /v1/auth/login 接口，若账户与密码认证通过则可获取到 token ，在后续的业务请求将其放入Header的 Authorization字段，格式为 Bearer \<token\> ,即类似以下格式：

Authorization: Bearer xxxxxxxxxxx

### Basic Auth 认证

为方便命令行快速调试，可使用该种认证方式，即在Header中加入Base64后的用户名和密码，放入Authorization 字段，格式为 Basic \<token\> ,即类似如下格式：

Authorization: Basic xxxxxxxxxxx

Curl命令快速调试示例：

curl -k -X GET -u username:password https://1.2.3.4:8000/v1/user/id/123



## 响应说明

所有响应均包含以下3部分（接口的具体响应参数，均为data数据字段下子字段，data中具体字段内容视对应接口而定，可为null）：

| **参数名称** | **类型** | **是否必须** | **说明**                 |
|--------------|----------|--------------|--------------------------|
| code         | int      | 是           | 响应码，正常为200        |
| msg          | string   | 是           | 详细描述，正常为OK；     |
| data         | object   | 否           | 响应消息主体，为json格式 |

成功返回示例：

```
{  
	"code": 200,  
	"msg": "OK",  
	"data": null 
} 
```



## 安全机制

-   设备端Web服务强制使用 HTTPS TLS/1.3加密，保证每次请求的数据不被窃听与篡改。
-   业务API请求，需要把相关认证参数放入HTTP的 Header中。



# API接口定义

## 1、认证管理接口

### 1.1、 /v1/auth/login 账号登录

1.  功能描述

获取JWT token。

账号密码为单机模式登录密码。

2.	请求地址

https://HOST:PORT/v1/auth/login

3.  请求方式

POST

4.  请求参数

| 名称      | 类型   | 必填 | 说明                                                |
|-----------|--------|------|-----------------------------------------------------|
| username  | string | Y    | 账户名                                              |
| password  | string | Y    | 密码                                                |
| validTime | int    | N    | Token有效期，单位分钟,有效值大于0小于1440,默认5分钟 |

请求示例：
```
{
"username": "admin",
"password": "string",
"validTime": 5
}
```

5.  响应参数

| 名称  | 类型   | 说明                                                                                             |
|-------|--------|--------------------------------------------------------------------------------------------------|
| token | string | 会话id，形如： “7a4280edd410cc367526e2687d3458ed” 该参数将作为后续其他请求的AUTH-TOKEN鉴权参数。 |

响应示例：
```
{
"code":200,
"msg":"OK",
"data":{
	"token":"3eddec1c45d3158e805a172409c881b8"
}
}
```
6.  异常响应字段见响应错误码说明章节

## 2、人员组管理接口

### 2.1、/v1/group 创建组

1.  功能描述

创建人员组，最大可创建100个组。

2.  请求地址

https://HOST:PORT/v1/group

3.  请求方式

POST

4.  请求参数

| 名称     | 类型   | 必填 | 说明                                                   |
|----------|--------|------|--------------------------------------------------------|
| type     | int    | Y    | 组类型  1：员工  2：访客 创建后不可修改                |
| group_id | int    | Y    | 由提交端设置的唯一标识id，不可重复， 大于0小于999999。 |
| name     | string | Y    | 组名称，内容长度1\~32字节，不可重复，且不能有特殊字符. |
| rule_id  | int    | N    | 绑定的通行规则id,若为0则不绑定                         |
```
{

“group_id”:1,

"type": 1,

"name": "员工A组",

“rule_id”: 1

}
```
5.  响应参数

| 名称      | 类型   | 说明                                  |
|-----------|--------|---------------------------------------|
| group_id  | int    | 组id                                  |
| type      | int    |                                       |
| name      | string |                                       |
| rule_id   | int    |                                       |
| create_at | int    | 添加时间 （格式为Unix,毫秒级 时间戳） |
| update_at | string | 更新时间 （格式为Unix,毫秒级 时间戳） |
```
{

"code": 200,

"msg": "OK",

"data": {

"group_id": 2,

"type": 1,

"name": "员工A组"

"rule_id": 1,

"create_at": "1658471422626 ",

"update_at": "1658471422626 ",

}

}
```
6.  异常响应字段见响应错误码说明章节


### 2.2、/v1/group/offset/{offset}/limit/{limit} 获取所有组信息

1.  功能描述

获取组列表。

2.  请求地址

https://HOST:PORT/v1/group/offset/{offset}/limit/{limit}

3.  请求方式

GET

4.  请求参数

| 名称   | 类型 | 必填 | 说明                                        |
|--------|------|------|---------------------------------------------|
| offset | int  | Y    | 当前页的数据偏移量，须大于等于0且小于100000 |
| limit  | int  | Y    | 当前页的数据元素限制，须大于0小于等于10     |

请求示例：

https://HOST:PORT/v1/group/offset/0/limit/3

5.  响应参数

| 名称   | 类型  | 说明                 |
|--------|-------|----------------------|
| offset | int   | 当前的偏移量         |
| limit  | int   | 当前页的元素数量限制 |
| total  | int   | 全部元素数量         |
| items  | array | 当前获取的数据元素   |

items单个元素的数据结构

| 名称      | 类型   | 说明                                  |
|-----------|--------|---------------------------------------|
| group_id  | int    | 组ID                                  |
| name      | string | 组名称                                |
| type      | int    | 组类型                                |
| rule_id   | int    | 关联的通行规则                        |
| create_at | int    | 添加时间 （格式为Unix,毫秒级 时间戳） |
| update_at | string | 更新时间 （格式为Unix,毫秒级 时间戳） |
```
{

"code": 200,

"msg": "OK",

"data": {

"limit": 2,

“offset”: 0

“total”: 100

“items”:[

{

“group_id”:1,

"name": "默认组",

"type": 1,

“rule_id”:1,

"create_at": "1658471422626 ",

"update_at": "1658471422626 ",

},
{

“group_id”:2,

"name": "B组",

"type": 1,

“rule_id”:2,

"create_at": "1658471422626 ",

"update_at": "1658471422626 "

}

]

}

}
```
6.  异常响应字段见响应错误码说明章节


###  2.3、/v1/group/id/{group_id} 修改指定组

1.  功能描述

修改指定组信息。

2.  请求地址

https://HOST:PORT/v1/group/id/{group_id}

3.  请求方式

PUT

4.  请求参数

| 名称    | 类型   | 必填 | 说明                       |
|---------|--------|------|----------------------------|
| name    | string | Y    | 组名称                     |
| type    | int    | Y    | 人员组类型，目前不支持修改 |
| rule_id | int    | Y    | 通行规则id                 |

5.  响应参数

| 名称      | 类型   | 说明                                  |
|-----------|--------|---------------------------------------|
| group_id  | int    |                                       |
| name      | string |                                       |
| type      | int    |                                       |
| rule_id   | int    |                                       |
| create_at | int    | 添加时间 （格式为Unix,毫秒级 时间戳） |
| update_at | string | 更新时间 （格式为Unix,毫秒级 时间戳） |
```
{

"code": 200,

"msg": "OK",

"data": {

“name”:”A”,

“type”:1,

“rule_id”: 1,

"create_at": "1658471422626 ",

"update_at": "1658471422626 "

}

}
```
6.  异常响应字段见响应错误码说明章节


###  2.4、/v1/group/id/{group_id} 删除组

1.  功能描述

删除组。

2.  请求地址

https://HOST:PORT/v1/group/id/{group_id}

3.  请求方式

DELETE

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称 | 类型 | 说明 |
|------|------|------|
| 无   | 无   | 无   |

6.  异常响应字段见响应错误码说明章节


### 2.5、/v1/group/id/{group_id} 获取单个组信息

1.  功能描述

获取单个组信息。

2.  请求地址

https://HOST:PORT/v1/group/id/{group_id}

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称      | 类型   | 说明                                  |
|-----------|--------|---------------------------------------|
| group_id  | int    | 人员组ID                              |
| name      | string | 人员组名称                            |
| create_at | int    | 添加时间 （格式为Unix,毫秒级 时间戳） |
| update_at | string | 更新时间 （格式为Unix,毫秒级 时间戳） |
| type      | int    | 人员组类型                            |
| rule_id   | string | 人员组绑定通行策略id                  |

6.  异常响应字段见响应错误码说明章节


### 2.6、/v1/group/id/{id}/users 获取组内人员列表

1.  功能描述

获取组内人员列表。

2.  请求地址

https://HOST:PORT/v1/group/id/{group_id}/users

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id   | int  | Y    | 组id |

5.  响应参数

| 名称  | 类型  | 说明   |
|-------|-------|--------|
| items | array | ID列表 |
```
{

"code": 200,

"msg": "OK",

"data": {

"items":[

110399,

110400

]

}

}
```
6.  异常响应字段见响应错误码说明章节


## 3、人员管理接口

### 3.1、/v1/user 添加人员

1.  功能描述

添加人员。

2.  请求地址

https://HOST:PORT/v1/user

3.  请求方式

POST

4.  请求参数

| 参数名称         | 类型    | 必填                      | 说明                              | 备注                                             |
|------------------|---------|---------------------------|-----------------------------------|--------------------------------------------------|
| name             | string  | Y                         | 人员名称                          | 长度须大于0小于等于32                            |
| user_id          | int     | Y                         | 由提交端设置的唯一标识id          | 不可重复，须大于0小于999999                      |
| type             | int     | Y                         | 1：员工 2：访客                   | 默认员工，创建后不可修改                         |
| avatar           | string  | Y (feature有值时可为空值) | 人员头像，底图                    | base64编码，限制10MB以内                         |
| feature          | string  | 否                        | 人员特征值                        | avatar与feature同时有值优先feature，限制10KB以内 |
| ic_number        | string  | 否                        | IC卡号                            |  长度限制45字节                                  |
| id_number        | string  | 否                        | 身份证号                          | 长度限制45字节                                   |
| job_number       | string  | 否                        | 人员工号                          | 长度限制45字节                                   |
| guest_time_start | int     | 否                        | 访客开始时间，Unix,毫秒级时间戳。 |                                                  |
| guest_time_end   | int     | 否                        | 访客结束时间，Unix,毫秒级时间戳。 |                                                  |
| groups           | int []  | 否                        | 绑定人员组的列表                  | 最小数量: 1 最大数量: 100 绑定的组类型不可互斥   |
| is_admin         | boolean | 是                        | 是否启用管理员权限                | 用户设备管理界面的刷脸认证                       |
| remark           | string  | 否                        | 备注                              | 小于128字节                                      |

请求示例：
```
{

“user_id”:””,

"avatar": "",

"feature": "",

"type": 1,

"remark": "",

"name": "",

"ic_number": "",

"id_number": "",

"guest_time_start": 1606123080000,

"guest_time_end": 1606123099000,

"groups": [],

" is_admin ": false

}
```
5.  响应参数

| 名称             | 类型    | 说明 |
|------------------|---------|------|
| name             | string  |      |
| user_id          | int     |      |
| type             | int     |      |
| avatar           | string  |      |
| feature          | string  |      |
| ic_number        | string  |      |
| id_number        | string  |      |
| job_number       | string  |      |
| guest_time_start | string  |      |
| guest_time_end   | string  |      |
| groups           | int []  |      |
| is_admin         | boolean |      |
| remark           | string  |      |
| create_at        | int     |      |
| update_at        | int     |      |
```
{

"code": 200,

“msg”:””,

"data": {

“user_id”:1,

"avatar": "",

"feature": "",

"type": 1,

"remark": "",

"name": "",

"ic_number": "",

"id_number": "",

"guest_time_start": 1606123080000,

"guest_time_end": 1606123099000,

"groups": [],

" is_admin ": false,

“create_at”:”1658471422626”,

“update_at”:”1658471422626”

}

}
```
6.  异常响应字段见响应错误码说明章节

### 3.2、/v1/user/id/{user_id} 删除指定人员

1.  功能描述

删除指定人员。

2.  请求地址

https://HOST:PORT/v1/user/id/{user_id}

3.  请求方式

DELETE

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

请求示例：

https://10.9.66.104:80/v1/user/id/111

5.  响应参数

| 名称 | 类型 | 说明 |
|------|------|------|
| 无   | 无   | 无   |

6.  异常响应字段见响应错误码说明章节


###  3.3、/v1/user/id/{user_id} 修改人员信息

1.  功能描述

修改人员信息。

2.  请求地址

https://HOST:PORT/v1/user/id/{user_id}

3.  请求方式

PUT

4.  请求参数

| 参数名称         | 类型    | 必填                      | 说明                              | 备注                                             |
|------------------|---------|---------------------------|-----------------------------------|--------------------------------------------------|
| name             | string  | Y                         | 人员名称                          | 长度须大于0小于等于32                            |
| type             | int     | Y                         | 1：员工 2：访客                   | 目前不支持修改                                   |
| avatar           | string  | Y (feature有值时可为空值) | 人员头像，底图                    | base64编码，限制10MB以内                         |
| feature          | string  | 否                        | 人员特征值                        | avatar与feature同时有值优先feature，限制10KB以内 |
| ic_number        | string  | 否                        | IC卡号                            |  长度限制45                                      |
| id_number        | string  | 否                        | 身份证号                          | 长度6-30位数。加密后不超过45位                   |
| job_number       | string  | 否                        | 人员工号                          | 长度限制45                                       |
| guest_time_start | string  | 否                        | 访客开始时间，Unix,毫秒级时间戳。 |                                                  |
| guest_time_end   | string  | 否                        | 访客结束时间，Unix,毫秒级时间戳。 |                                                  |
| groups           | int []  | 否                        | 绑定人员组的列表                  | 最小数量: 1 最大数量: 100 绑定的组类型不可互斥   |
| is_admin         | boolean | 是                        | 是否启用管理员权限                | 用户设备管理界面的刷脸认证                       |
| remark           | string  | 否                        | 备注                              | 小于128字节                                      |

5.  响应参数

| 名称             | 类型    | 说明 |
|------------------|---------|------|
| name             | string  |      |
| user_id          | int     |      |
| type             | int     |      |
| avatar           | string  |      |
| feature          | string  |      |
| ic_number        | string  |      |
| id_number        | string  |      |
| job_number       | string  |      |
| guest_time_start | string  |      |
| guest_time_end   | string  |      |
| groups           | int []  |      |
| is_admin         | boolean |      |
| remark           | string  |      |
| create_at        | int     |      |
| update_at        | int     |      |

6.  异常响应字段见响应错误码说明章节


### 3.4、/v1/user/id/{user_id} 查询指定人员信息

1.  功能描述

查询指定人员信息。

2.  请求地址

https://HOST:PORT/v1/user/id/{user_id}

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称           | 类型    | 说明 |
|----------------|---------|------|
| name           | string  |      |
| user_id        | int     |      |
| type           | int     |      |
| avatar         | string  |      |
| feature        | string  |      |
| ic_number      | string  |      |
| id_number      | string  |      |
| job_number     | string  |      |
| date_time_from | string  |      |
| date_time_to   | string  |      |
| groups         | int []  |      |
| is_admin       | boolean |      |
| remark         | string  |      |
| create_at      | int     |      |
| update_at      | int     |      |

成功返回示例：
```
{

"code": 200,

"msg": "OK",

"data": {

“user_id”:1,

"avatar": "",

"feature": "",

"type": 1,

"remark": "",

"name": "",

"ic_number": "",

"id_number": "",

"guest_time_start": 1606123080000,

"guest_time_end": 1606123099000,

"groups": [],

" is_admin ": false,

“create_at”:”1658471422626”,

“update_at”:”1658471422626”

}

}
```
6.  异常响应字段见响应错误码说明章节


###  3.5、/v1/user/offset/{offset}/limit/{limit} 查询人员列表

1.  功能描述

查询指定人员信息。

2.  请求地址

https://HOST:PORT/v1/user/offset/{offset}/limit/{limit}

3.  请求方式

GET

4.  请求参数

| 名称   | 类型 | 必填 | 说明                                        |
|--------|------|------|---------------------------------------------|
| offset | int  | Y    | 当前页的数据偏移量，须大于等于0且小于100000 |
| limit  | int  | Y    | 当前页的数据元素限制，须大于0小于等于10     |

5.  响应参数

| 名称  | 类型  | 说明                                   |
|-------|-------|----------------------------------------|
| items | Array | 根据所请求参数，检索得到的人员信息列表 |

items中每个元素字段说明：

| **参数名称**   | **类型** | **说明** | **备注** |
|----------------|----------|----------|----------|
| name           | string   |          |          |
| user_id        | int      |          |          |
| type           | int      |          |          |
| avatar         | string   |          |          |
| feature        | string   |          |          |
| ic_number      | string   |          |          |
| id_number      | string   |          |          |
| job_number     | string   |          |          |
| date_time_from | string   |          |          |
| date_time_to   | string   |          |          |
| groups         | int []   |          |          |
| is_admin       | boolean  |          |          |
| remark         | string   |          |          |
| create_at      | int      |          |          |
| update_at      | int      |          |          |

响应示例：
```
{

"code": 200,

"msg": "OK",

"data": {

"items": [

{

}

]

}

}
```
6.  异常响应字段见响应错误码说明章节

## 4、通行策略管理接口

### 4.1、/v1/rule 添加通行策略

1.  功能描述

添加一条通行策略。

\*\*\*门禁通行规则：

Rule规则释义，周一到周日时间段每天最多3条；特殊日计划按天设置，最多可以添加31天，每天最多也是3个时间段。

2.  请求地址

https://HOST:PORT/v1/rule

3.  请求方式

POST

4.  请求参数

| 参数名称 | 类型   | 必填 | 说明         | 备注                                                  |
|----------|--------|------|--------------|-------------------------------------------------------|
| rule_id  | int    | Y    | 通行策略id   | 由提交端设置的唯一标识id，不可重复，须大于0小于999999 |
| name     | string | Y    | 通行策略名称 | 长度须大于0小于等于32                                 |
| schedule | object | Y    | 时刻表       |                                                       |

schedule 对象字段释义：

| 名称         | 类型   | 说明                         |
|--------------|--------|------------------------------|
| onset_point  | int    | 起效时间点Unix,毫秒级时间戳  |
| expire_point | int    | 失效时间点,Unix,毫秒级时间戳 |
| mon_period   | object | 周一时刻表                   |
| the_period   | object | 周二时刻表                   |
| wed_period   | object | 周三时刻表                   |
| thur_period  | object | 周四时刻表                   |
| fri_period   | object | 周五时刻表                   |
| sat_period   | object | 周六时刻表                   |
| sun_period   | object | 周日时刻表                   |
| special_days | object | 特殊日期时刻表               |

xxx_period对象字段释义：

| 名称       | 类型   | 说明         |
|------------|--------|--------------|
| start_time | object | 当日起效时间 |
| end_time   | object | 当日失效时间 |

special_days对象字段释义：

| 名称         | 类型   | 说明                                                     |
|--------------|--------|----------------------------------------------------------|
| year         | int    | 起效时间点的年份，有效值≥0，若为0则表示每年都生效。      |
| month        | int    | 起效时间点中的月份，有效值0\~12，若为0则表示每月都生效。 |
| day          | int    | 起效时间点中的日，有效值0\~31，若为0则表示每日都生效。   |
| today_period | object |                                                          |

start_time与end_time对象字段的释义：

| 名称 | 类型 | 说明                              |
|------|------|-----------------------------------|
| hour | int  | 起效时间点中的小时值，有效值0\~23 |
| min  | int  | 起效时间点中的分钟值，有效值0\~59 |
| sec  | int  | 起效时间点中的秒数值，有效值0\~59 |

请求示例：
```
{

"rule_id": 2,

" name": "test_rule",

"schedule ": {

“onset_point”: 1658471422626,

“expire_point”: 1658471422626,

“mon_period”:[

{

“start_time”:{

“hour”:0,

“min”:0,

“sec”:0,

},

“end_time”: {

“hour”:12,

“min”:10,

“sec”:50,

},

},{

“start_time”: {

“hour”:14,

“min”:0,

“sec”:0,

},

“end_time”: {

“hour”:20,

“min”:10,

“sec”:0,

},

}

],

“the_period”:[],

“wed_period”:[],

“thur_period”:[ {

“start_time”: {

“hour”:00,

“min”:00,

“sec”:00,

},

“end_time”: {

“hour”:20,

“min”:00,

“sec”:00,

},

}],

“fri_period”:[],

“sat_period”:[],

“sun_period”:[],

“special_days”:[

{

“year”:0,

“month”:0,

“day”:12,

“today_period”:[

“start_time”: {

“hour”:00,

“min”:00,

“sec”:00,

},

“end_time”: {

“hour”:20,

“min”:00,

“sec”:00,

},

]

}

]

}

}
```
5.  响应参数

| 名称      | 类型               | 说明       |
|-----------|--------------------|------------|
| rule_id   | int                | 通行策略ID |
| name      | string             |            |
| schedule  | object             |            |
| create_at | Unix,毫秒级 时间戳 |            |
| update_at | Unix,毫秒级 时间戳 |            |
```
{

"code": 200,

"message": "OK",

"data": {

//太长了，若成功则内容就是提交值加时间戳

}

}
```
6.  异常响应字段见响应错误码说明章节

### 4.2、/v1/rule /id/{rule_id} 删除指定通行策略

1.  功能描述

删除指定通行策略。

2.  请求地址

https://HOST:PORT/v1/ rule/id /{rule_id}

3.  请求方式

DELETE

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

请求示例：

https://10.9.66.104:80/v1/ rule/id /2

5.  响应参数

| 名称 | 类型 | 说明 |
|------|------|------|
| 无   | 无   | 无   |

1.  异常响应字段说明

| code  | msg               | 说明       | 备注 |
|-------|-------------------|------------|------|
| 30100 | Not exist this id | 此id不存在 |      |

### 4.3、/v1/rule /id/{rule_id} 修改通行策略信息

1.  功能描述

修改通行策略

2.  请求地址

https://HOST:PORT/v1/rule /id/{rule_id}

3.  请求方式

PUT

4.  请求参数

| 参数名称 | 类型   | 必填 | 说明         | 备注 |
|----------|--------|------|--------------|------|
| name     | string | 是   | 通行策略名称 |      |
| schedule | object | 是   | 时刻表       |      |

请求示例：
```
{

"rule_id": 2,

" name": "test_rule",

"schedule ": {

//内容同创建rule 示例

}

}
```
5.  响应参数

| 名称 | 类型   | 说明       |
|------|--------|------------|
| id   | string | 通行策略ID |
```
{

"code": 200,

"message": "OK",

"data": {

"id": 2

}

}
```
6.  异常响应字段见响应错误码说明章节

### 4.4、/v1/rule /id/{rule_id} 查询指定通行策略

1.  功能描述

查询指定通行策略。

2.  请求地址

https://HOST:PORT/v1/ rule/id /{rule_d}

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| **参数名称** | **类型** | **说明**          | **备注** |
|--------------|----------|-------------------|----------|
| rule_id      | int      | 通行策略id        |          |
| name         | string   | 通行策略名称      |          |
| schedule     | object   | 时刻表            |          |
| create_at    | int      | Unix,毫秒级时间戳 |          |
| update_at    | int      | Unix,毫秒级时间戳 |          |

成功返回示例：
```
{

"rule_id": 2,

" name": "test_rule",

"schedule":{

//同创建返回

}

}
```
6.  异常响应字段见响应错误码说明章节

### 4.5、/v1/rule/id/{rule_id}/groups 查询指定rule绑定的group

1.  功能描述

查询指定rule绑定的group。

2.  请求地址

https://HOST:PORT/v1/rule/id/rule_id}/groups

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称  | 类型  | 说明   |
|-------|-------|--------|
| items | array | ID列表 |

6.  异常响应字段见响应错误码说明章节

### 4.6、/v1/rule/offset/{offset}/limit/{limit}查询通行策略列表

1.  功能描述

查询通行策略列表。

2\. 请求地址

https://HOST:PORT/v1/rule/offset/{offset}/limit/{limit}

3.  请求方式

GET

4.  请求参数

| 名称   | 类型 | 必填 | 说明                                        |
|--------|------|------|---------------------------------------------|
| offset | int  | Y    | 当前页的数据偏移量，须大于等于0且小于100000 |
| limit  | int  | Y    | 当前页的数据元素限制，须大于0小于等于10     |

5.  响应参数

| 名称   | 类型  | 说明                 |
|--------|-------|----------------------|
| offset | int   | 当前的偏移量         |
| limit  | int   | 当前页的元素数量限制 |
| total  | int   | 全部元素数量         |
| items  | array | 当前获取的数据元素   |

iems中每个元素字段说明：

| **参数名称** | **类型** | **说明**     | **备注** |
|--------------|----------|--------------|----------|
| rule_id      | int      | 通行策略ID   |          |
| name         | string   | 通行策略名称 |          |
| schedule     | object   | 时刻表       |          |

响应示例：
```
{

"code": 200,

"msg": "OK",

"data": {

"items": [

]

}

}
```
6.  异常响应字段见响应错误码说明章节

## 5、事件查询接口

### 5.1、事件推送协议

1.  接收方式

Websockets application/json

2.  响应结构

| 参数名称 | 类型   | 说明                             |
|----------|--------|----------------------------------|
| type     | int    | 事件类型,当前仅有0，表示识别事件 |
| data     | Object | 其他补充信息                     |

3.  接收示例

识别记录
```
{  
'type': 0,  
'data': {  
    "user": 
        {
        "name":"abc",
        "type":1, 
        "user_id":123
        },  
    "pass": true,  
    "recognizeStatus": 2,  
    "recognizeScore":0.9866757392883301,  
    “livenessScore":0.922593891620636, 
    "mask":0,  
    "trackID": 0,  
    "mode": 0,  
    " timestamp": 1659365024  
    } 
} 

```
4.  识别事件参数说明

| 参数名称        | 类型    | 说明                                                                                                                  |
|-----------------|---------|-----------------------------------------------------------------------------------------------------------------------|
| trackID         | int     | 对当前图像人脸一个临时标记的ID                                                                                        |
| recognizeStatus | int     | 当前画面中人脸的分类： 0：未知 1：非活体 2：库中人 3：陌生人 4：已识别 5：认证通过 6：认证失败                        |
| recognizeScore  | float   | 识别精度分值                                                                                                          |
| livenessScore   | float   | 活体精度分值                                                                                                          |
| mask            | int     | 是否佩戴口罩： 0 未启用 1 未戴 2 佩戴                                                                                 |
| mode            | int     | 核验模式: 0：刷脸 1：刷脸或刷卡 2：刷脸或刷卡或刷二维码 3：刷脸且刷卡 4：刷身份证 5：刷脸或刷身份证 6：刷脸且刷身份证 |
| rgbImg          | string  | Base64 后的jpeg格式的人脸抓拍图                                                                                       |
| pass            | Boolean | 是否允许通行                                                                                                          |
| user            | object  | 事件用户对象                                                                                                          |
| --name          | string  | 用户名称                                                                                                              |
| --user_id       | int     | 用户id                                                                                                                |
| --type          | int     | 用户类型                                                                                                              |



## 6、设备管理接口

### 6.1、/v1/device/info 获取设备状态信息

1.  功能描述

获取设备基础相关信息，诸如产品名称、产品型号、软件版本等。

2.  请求地址

https://HOST:PORT/v1/device/info

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称                                                                        | 类型   | 说明        |
|-----------------------------------------------------------------------------|--------|-------------|
| model                                                                       | string | 产品型号    |
| device_sn                                                                   | string | 设备序列号  |
| mac_wired | string | 有线Mac地址 |
| mac_wlan                                                                    | string | 无线Mac地址 |
| sw_ver                                                                      | string | ROM版本     |
| hw_ver                                                                      | string | 硬件版本    |
| api_ver                                                                     | string | API版本     |
|                                                                             |        |             |

响应示例：
```
{

"code": 200,

"msg": "OK",

"data": {

"model": "SensePassX",

"device_sn": "PS51HD01GC19K00028",

" mac_wired ": "AC:1D:DF:6A:A0:39",

" mac_wlan ": "",

"sw_ver": "V3.0.3",

"hw_ver": "XSV2",

"api_ver": "XSV2"

}

}
```
6.  异常响应字段见响应错误码说明章节

### 6.2、/v1/device/reboot 远程重启设备

1.  功能描述

远程重启设备。

2.  请求地址

https://HOST:PORT/v1/device/reboot

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称 | 类型 | 说明 |
|------|------|------|
|      |      |      |

响应示例：
```
{

"code": 200,

"msg": "OK",

"data": {

}

}
```
6.  异常响应字段见响应错误码说明章节

### 6.3、/v1/device/restore远程恢复出厂设置

1.  功能描述

远程恢复出厂设置。

2.  请求地址

https://HOST:PORT/v1/device/restore

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称 | 类型 | 说明 |
|------|------|------|
|      |      |      |

响应示例：
```
{

"code": 200,

"msg": "OK",

"data": {

}

}
```
6.  异常响应字段见响应错误码说明章节

### 6.4、/v1/device/door远程开门

1.  功能描述

调用接口，可以进行实现远程开门等应用。

2.  请求地址

https://HOST:PORT/v1/device/door

3.  请求方式

POST

4.  请求参数

| 名称        | 类型   | 必填 | 说明                                          |
|-------------|--------|------|-----------------------------------------------|
| open_mode   | Int    | Y    | mode 0:开门后正常延时关闭； 1：常开； 2：常关 |
| card_number | String | N    | 开门卡号                                      |

请求实例
```
{
    "open_mode" : 0,
    "card_number" :""
}
```
5.  响应参数

| 名称 | 类型 | 说明 |
|------|------|------|
|      |      |      |

响应示例：
```
{

"code": 200,

"msg": "OK",

"data": {

}

}
```
6.  异常响应字段见响应错误码说明章节

### 6.5、/v1/device/recognize获取设备识别参数

1.  功能描述

use_mode使用模式为单人模式时，设备门禁参数 mode中都有效；  
use_mode使用模式为多人模式时，设备门禁参数 mode中的“人脸”、“人脸或刷卡”有效，同时支持多重认证；

2.  请求地址

https://HOST:PORT/v1/device/recognize

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称                     | 类型    | 说明                                        | 备注                             |
|--------------------------|---------|---------------------------------------------|----------------------------------|
| use_mode                 | Int     | 使用模式： 3：单人模式；4：多人模式         |                                  |
| multi_auth_mode          | Boolean | 多重认证开关，false：关true：开             | use_mode = 4                     |
| \| -- multi_auth_timeout | Int     | 多重认证间隔(s)                             |                                  |
| liveness                 | Boolean | 活体检测，false：关true：开                 |                                  |
| liveness_threshold       | Float   | 活体检测阈值（默认0.995）                   | 0 \< x \< 1 ,默认值: 0.995000    |
| verify_threshold         | Float   | 活体检测阈值（默认0.90）                    | 0 \< x \< 1 ,默认值: 0.900000    |
| certificate_threshold    | Float   | 认证对比阈值（默认0.6）                     | 0 \< x \< 1 ,默认值: 0.600000    |
| recognition_distance     | Int     | 人脸识别距离（单位：米）                    |  0.5 \< x \< 2 ,默认值: 2.000000 |
| open_interval            | Int     | 再次识别间隔(s)                             |                                  |
| mask_detect              | Boolean | 口罩检测开关， false：关；true：开          |                                  |
| no_access_without_mask   | Boolean | 未带口罩不允许通行开关，false：关；true：开 | 开关互斥                         |
| no_access_with_mask      | Boolean | 带口罩不允许通行开关，false：关；true：开   |                                  |
响应实例
```
    {
    "code": 200,
    "msg": "OK"， 
    "data": {
        "use_mode": 3,
        "multi_auth_mode": false,
        "multi_auth_timeout": 3,
        "liveness": true,
        "liveness_threshold": 0.9950000047683716,
        "verify_threshold": 0.8999999761581421,
        "certificate_threshold": 0.6000000238418579,
        "recognition_distance": 2,
        "open_interval": 5,
        "mask_detect": false,
        "no_access_without_mask": true,
        "no_access_with_mask": false
    }
    }
```

6.  异常响应字段见响应错误码说明章节

### 6.6、/v1/device/recognize设置设备识别参数

1.  功能描述

use_mode使用模式为单人模式时，设备门禁参数 mode中都有效；  
use_mode使用模式为多人模式时，设备门禁参数 mode中的“人脸”、“人脸或刷卡”有效，同时支持多重认证；

2.  请求地址

https://HOST:PORT/v1/device/recognize

3.  请求方式

POST

4.  请求参数

| 名称                     | 类型    | 是否必须 | 说明                                        | 备注                             |
|--------------------------|---------|----------|---------------------------------------------|----------------------------------|
| use_mode                 | Int     | 是       | 使用模式： 3：单人模式；4：多人模式         |                                  |
| multi_auth_mode          | Boolean | 否       | 多重认证开关，false：关true：开             | use_mode = 4                     |
| \| -- multi_auth_timeout | Int     | 否       | 多重认证间隔(s)                             |                                  |
| liveness                 | Boolean | 是       | 活体检测，false：关true：开                 |                                  |
| liveness_threshold       | Float   | 是       | 活体检测阈值（默认0.995）                   | 0 \< x \< 1 ,默认值: 0.995000    |
| verify_threshold         | Float   | 是       | 活体检测阈值（默认0.90）                    | 0 \< x \< 1 ,默认值: 0.900000    |
| certificate_threshold    | Float   | 是       | 认证对比阈值（默认0.6）                     | 0 \< x \< 1 ,默认值: 0.600000    |
| recognition_distance     | Int     | 是       | 人脸识别距离（单位：米）                    |  0.5 \< x \< 2 ,默认值: 2.000000 |
| open_interval            | Int     | 是       | 再次识别间隔(s)                             |                                  |
| mask_detect              | Boolean | 否       | 口罩检测开关， false：关；true：开          |                                  |
| no_access_without_mask   | Boolean | 否       | 未带口罩不允许通行开关，false：关；true：开 | 开关互斥                         |
| no_access_with_mask      | Boolean | 否       | 带口罩不允许通行开关，false：关；true：开   |                                  |
请求实例
```
{
        "use_mode": 3,
        "multi_auth_mode": false,
        "multi_auth_timeout": 3,
        "liveness": true,
        "liveness_threshold": 0.9950000047683716,
        "verify_threshold": 0.8999999761581421,
        "certificate_threshold": 0.6000000238418579,
        "recognition_distance": 2,
        "open_interval": 5,
        "mask_detect": true,
        "no_access_without_mask": true,
        "no_access_with_mask": false
}
```
5.  响应参数

| 名称 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| 无   | 无   | 无   | 无   |



6.  异常响应字段见响应错误码说明章节

### 6.7、/v1/device/access获取设备门禁参数

1.  功能描述

获取设备门禁配置。

2.  请求地址

https://HOST:PORT/v1/device/access

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称                    | 类型    | 说明                                                                                                                                       | 备注    |
|-------------------------|---------|--------------------------------------------------------------------------------------------------------------------------------------------|---------|
| open_door_type          | Int     | 开门方式， 0：本地继电器， 1:网络继电器， 2：韦根接口26(24) 3: 韦根接口26(8+16)， 4：韦根接口32， 5：韦根接口34,  6: 本地继电器+韦根接口34 |         |
| keep_door_open_duration | Int     | 保持开门状态的时长，即从发出开门命令到发出关门命令的时间间隔（单位：s）取值范围：【1，30】，默认6s                                         |         |
| gpio_a                  | Int     | GPIO A-输出口，1-无，2-门铃，3-报警器                                                                                                      |         |
| gpio_b                  | Int     | GPIO B-输入口，1-无，2-门磁，3-出门按钮，4-消防信号                                                                                        |         |
| gpio_c                  | Int     | GPIO C-输入口，1-无，2-门磁，3-出门按钮，4-消防信号                                                                                        |         |
| wigan_input             | Int     | 韦根输入口， 1-无，2：韦根26(8+16bit ID）；3：韦根26 （24bit ID）;4：韦根32；5：韦根34；                                                   |         |
| tamper                  | Boolean | 设备防拆报警开关，false：关，true：开                                                                                                      |         |
| force_open              | Boolean | 强制开门告警开关                                                                                                                           |         |
| network_relay_address   | String  | 网络继电器ip地址                                                                                                                           |         |
| door_sensor_timeout     | Int     | 门磁超时时长(单位s)                                                                                                                        |  默认3  |

响应实例
```
{

  "code": 200,

  "msg": "OK"，

  "data": {

​    "open_door_type": 0,

​    "keep_door_open_duration": 6,

​    "gpio_a": 1,

​    "gpio_b": 1,

​    "gpio_c": 1,

​    "wigan_input": 4,

​    "tamper": **true**,

​    "force_open": **true**,

​    "network_relay_address": "127.0.0.1",

​    "door_sensor_timeout": 3

  }

}
```
6.  异常响应字段见响应错误码说明章节

### 6.8、/v1/device/access设置设备门禁参数

1.  功能描述

获取设备门禁配置。

2.  请求地址

https://HOST:PORT/v1/device/access

3.  请求方式

POST

4.  请求参数

| 名称                    | 类型    | 是否必须 | 说明                                                                                                                                       | 备注 |
|-------------------------|---------|----------|--------------------------------------------------------------------------------------------------------------------------------------------|------|
| open_door_type          | Int     | 是       | 开门方式， 0：本地继电器， 1:网络继电器， 2：韦根接口26(24) 3: 韦根接口26(8+16)， 4：韦根接口32， 5：韦根接口34,  6: 本地继电器+韦根接口34 |      |
| keep_door_open_duration | Int     | 否       | 保持开门状态的时长，即从发出开门命令到发出关门命令的时间间隔（单位：s）取值范围：【1，30】，默认6s                                         |      |
| gpio_a                  | Int     | 否       | GPIO A-输出口，1-无，2-门铃，3-报警器                                                                                                      |      |
| gpio_b                  | Int     | 是       | GPIO B-输入口，1-无，2-门磁，3-出门按钮，4-消防信号                                                                                        |      |
| gpio_c                  | Int     | 是       | GPIO C-输入口，1-无，2-门磁，3-出门按钮，4-消防信号                                                                                        |      |
| wigan_input             | Int     | 是       | 韦根输入口，1-无，2：韦根26(8+16bit ID）；3：韦根26 （24bit ID）;4：韦根32；5：韦根34；                                                    |      |
| tamper                  | Boolean | 是       | 设备防拆报警开关，false：关，true：开                                                                                                      |      |
| force_open              | Boolean | 是       | 强制开门告警开关                                                                                                                           |      |
| network_relay_address   | String  | 是       | 网络继电器ip地址                                                                                                                           |      |
| door_sensor_timeout     | Int     |          | 门磁超时时长(单位s)                                                                                                                        |      |

请求实例
```
{
        "open_door_type": 0,
        "keep_door_open_duration": 6,
        "gpio_a": 1,
        "gpio_b": 1,
        "gpio_c": 1,
        "wigan_input": 4,
        "tamper": true,
        "force_open": true,
        "network_relay_address": "127.0.0.1",
        "door_sensor_timeout": 3
    }
```
5.  响应参数

| 名称 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| 无   | 无   | 无   | 无   |



6.  响应字段见响应错误码说明章节

### 6.9、/v1/device/functions获取设备功能参数

1.  功能描述

获取设备功能配置。

2.  请求地址

https://HOST:PORT/v1/device/functions

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称            | 类型    | 说明                                                                                                                  | 备注 |
|-----------------|---------|-----------------------------------------------------------------------------------------------------------------------|------|
| device_run_type | Int     | 设备运行状态配置， 1：运行；2：停机                                                                                   |      |
| mode            |         | 核验模式: 0：刷脸 1：刷脸或刷卡 2：刷脸或刷卡或刷二维码 3：刷脸且刷卡 4：刷身份证 5：刷脸或刷身份证 6：刷脸且刷身份证 |      |
| strong_hint     | Boolean | 炫酷模式开关，false：关；true：开                                                                                     |      |
| avatar_status   | Int     | 展示头像 0：不展示头像 1：展示头像 2.展示个性化头像                                                                   |      |
| name_status     | Int     | 展示姓名： 0：不展示姓名 1：展示姓名 2：展示加密姓名                                                                  |      |
| record          | Boolean | 事件记录存储开关，false：关；true：开                                                                                 |      |
| record_image    | Boolean | 事件记录图片存储开关，false：关；true：开                                                                             |      |
| alarm_record    | Boolean | 告警记录存储开关，false：关；true：开                                                                                 |      |

响应实例
```
{

  "code": 200,

  "msg": "OK"，
  
  "data": {

​    "device_run_type": 1,

​    "mode": 0,

​    "strong_hint": **true**,

​    "avatar_status": 1,

​    "name_status": 1,

​    "record": **true**,

​    "record_image": **true**,

​    "alarm_record": **true**

  }

}
```
6.  异常响应字段见响应错误码说明章节

### 6.10、/v1/device/functions设置设备功能参数

1.  功能描述

获取设备功能配置。

2.  请求地址

https://HOST:PORT/v1/device/functions

3.  请求方式

POST

4.  请求参数

| 名称            | 类型    | 是否必须 | 说明                                                                                                                  | 备注    |
|-----------------|---------|----------|-----------------------------------------------------------------------------------------------------------------------|---------|
| device_run_type | Int     | 否       | 设备运行状态配置， 1：运行；2：停机                                                                                   |         |
| mode            | Int     | 是       | 核验模式: 0：刷脸 1：刷脸或刷卡 2：刷脸或刷卡或刷二维码 3：刷脸且刷卡 4：刷身份证 5：刷脸或刷身份证 6：刷脸且刷身份证 | 默认 0  |
| strong_hint     | Boolean | 否       | 炫酷模式开关，false：关；true：开                                                                                     |         |
| avatar_status   | Int     | 是       | 展示头像 0：不展示头像 1：展示头像 2.展示个性化头像                                                                   | 默认 1  |
| name_status     | Int     | 是       | 展示姓名： 0：不展示姓名 1：展示姓名 2：展示加密姓名                                                                  | 默认 1  |
| record          | Boolean | 是       | 事件记录存储开关，false：关；true：开                                                                                 |         |
| record_image    | Boolean | 是       | 事件记录图片存储开关，false：关；true：开                                                                             |         |
| alarm_record    | Boolean | 是       | 告警记录存储开关，false：关；true：开                                                                                 |         |

请求实例
```
{
        "device_run_type": 1,
        "mode": 0,
        "strong_hint": true,
        "avatar_status": 1,
        "name_status": 1,
        "record": true,
        "record_image": true,
        "alarm_record": true
    }
```

5.  响应参数

| 名称 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| 无   | 无   | 无   | 无   |

6.  异常响应字段见响应错误码说明章节

### 6.11、/v1/device/system获取设备系统参数

1.  功能描述

获取设备当前配置。

2.  请求地址

https://HOST:PORT/v1/device/system

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称                 | 类型    | 说明                                          | 备注 |
|----------------------|---------|-----------------------------------------------|------|
| language_type        | Int     | 多语言，1：简体中文2：英文，3,繁体中文        |      |
| sound_volume         | Int     | 系统音量（0-100）                             |      |
| screen_brightness    | Int     | 屏幕亮度（0-100）                             |      |
| auto_reboot          | Boolean | 自动重启，false：关true：开                   |      |
| reboot_time          | String  | 自动重启时间                                  |      |
| standby_open         | Boolean | 待机是否开启，false-不开启，true-开启         |      |
| standby_touch_wakeup | Boolean | 待机触摸唤醒, false-不开启，true-开启         |      |
| wait_time            | Int     | 待机时间（单位：分钟）取值【1-10】，默认1     |      |
| sleep_time           | Int     | 休眠时间（单位：分钟）取值【3-30】，默认3     |      |
| touch_recognition    | Boolean | 触摸识别开关， false-不开启，true-开启        |      |
|  return_time         | Int     | 触摸识别完成返回时间（s） 取值【3-30】，默认5 |      |
| timeout              | Int     | 触摸识别超时时间（s） 取值【3-30】，默认5     |      |
| short_exposure       | Int     | 防闪烁， 0:无;  50:50hz;  60:60hz             |      |

响应实例
```
{
  "code": 200,

  "msg": "OK"，

  "data": {

​    "language_type": 1,

​    "sound_volume": 100,

​    "screen_brightness": 100,

​    "auto_reboot": **true**,

​    "reboot_time": "02:00:00",

​    "standby_open": **true**,

​    "standby_touch_wakeup": **false**,

​    "wait_time": 1,

​    "sleep_time": 3,

​    "touch_recognition": **false**,

​    "touch_recognition_return_time": 5,

​    "touch_recognition_timeout": 5,

​    "short_exposure": 0

  }

}
```
6.  异常响应字段见响应错误码说明章节

### 6.12、/v1/device/system设置设备系统参数

1.  功能描述

获取设备当前配置。

2.  请求地址

https://HOST:PORT/v1/device/system

3.  请求方式

POST

4.  请求参数

| 名称                          | 类型    | 是否必须 | 说明                                          | 备注 |
|-------------------------------|---------|----------|-----------------------------------------------|------|
| language_type                 | Int     | 是       | 多语言，1：简体中文2：英文，3,繁体中文        |      |
| sound_volume                  | Int     | 否       | 系统音量（0-100）                             |      |
| screen_brightness             | Int     | 否       | 屏幕亮度（0-100）                             |      |
| auto_reboot                   | Boolean | 是       | 自动重启，false：关true：开                   |      |
|  reboot_time                  | String  | 是       | 自动重启时间                                  |      |
| standby_open                  | Boolean | 是       | 待机是否开启，false-不开启，true-开启         |      |
| standby_touch_wakeup          | Boolean | 是       | 待机触摸唤醒, false-不开启，true-开启         |      |
| wait_time                     | Int     | 是       | 待机时间（单位：分钟）取值【1-10】，默认1     |      |
| sleep_time                    | Int     | 是       | 休眠时间（单位：分钟）取值【3-30】，默认3     |      |
| touch_recognition             | Boolean | 否       | 触摸识别开关， false-不开启，true-开启        |      |
| touch_recognition_return_time | Int     | 否       | 触摸识别完成返回时间（s） 取值【3-30】，默认5 |      |
| touch_recognition_timeout     | Int     | 否       | 触摸识别超时时间（s） 取值【3-30】，默认5     |      |
| short_exposure                | Int     |          | 防闪烁， 0:无;  50:50hz;  60:60hz             |      |

请求实例
```
{
        "language_type": 1,
        "sound_volume": 100,
        "screen_brightness": 100,
        "auto_reboot": true,
        "reboot_time": "02:00:00",
        "standby_open": true,
        "standby_touch_wakeup": false,
        "wait_time": 1,
        "sleep_time": 3,
        "touch_recognition": false,
        "touch_recognition_return_time": 5,
        "touch_recognition_timeout": 5,
        "short_exposure": 0
    }
```
5.  响应参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

6.  异常响应字段见响应错误码说明章节

### 6.13、/v1/device/custom获取设备自定义参数

1.  功能描述

获取设备自定义当前配置。

2.  请求地址

https://HOST:PORT/v1/device/custom

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称                    | 类型    | 说明                        | 备注 |
|-------------------------|---------|-----------------------------|------|
| welcome_tip             | String  | 主欢迎语（视频流界面）      |      |
| verify_success_tip      | String  | 提示语（验证成功）          |      |
| verify_fault_tip        | String  | 提示语（验证失败）          |      |
| unauthorized_user_tip   | String  | 重点人名单提示语            |      |
| show_custom_logo        | Boolean | 是否展示logo                |      |
| custom_picture_for_logo | String  | 自定义logo图片(base64编码)  |      |
| custom_picture_for_idle | String  | 自定义待机图片(base64编码)  |      |
| voice_broadcast         | Boolean | 语音播报，false：关true：开 |      |

响应参数
```
{

  "code": 200,

  "msg": "OK"，
  "data": {

​    "welcome_tip": "",

​    "verify_success_tip": "",

​    "verify_fault_tip": "",

​    "unauthorized_user_tip": "",

​    "show_custom_logo": **true**,

​    "custom_picture_for_logo": "",

​    "custom_picture_for_idle": "",

​    "voice_broadcast": **true**

  }

}
```
6.  异常响应字段见响应错误码说明章节

### 6.14、/v1/device/custom设置设备自定义参数

1.  功能描述

获取设备当前配置。

2.  请求地址

https://HOST:PORT/v1/device/custom

3.  请求方式

POST

4.  请求参数

| 名称                    | 类型    | 是否必须 | 说明                        | 备注                |
| ----------------------- | ------- | -------- | --------------------------- | ------------------- |
| welcome_tip             | String  |          | 主欢迎语（视频流界面）      |                     |
| verify_success_tip      | String  |          | 提示语（验证成功）          |                     |
| verify_fault_tip        | String  |          | 提示语（验证失败）          |                     |
| unauthorized_user_tip   | String  |          | 重点人名单提示语            |                     |
| show_custom_logo        | Boolean |          | 是否展示logo                |                     |
| custom_picture_for_logo | String  |          | 自定义logo图片(base64编码)  |                     |
| custom_picture_for_idle | String  |          | 自定义待机图片(base64编码)  | S7： 1024X600分辨率 |
| voice_broadcast         | Boolean |          | 语音播报，false：关true：开 |                     |

请求实例
```
{
        "welcome_tip": "欢迎使用",
        "verify_success_tip": "",
        "verify_fault_tip": "",
        "unauthorized_user_tip": "",
        "show_custom_logo": true,
        "custom_picture_for_logo": "",
        "custom_picture_for_idle": "",
        "voice_broadcast": true
    }
```
5.  响应参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

6.  异常响应字段见响应错误码说明章节

### 6.15、/v1/device/time获取设备时间

1.  功能描述

获取设备当前时间。

2.  请求地址

https://HOST:PORT/v1/device/time

3.  请求方式

GET

4.  请求参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

5.  响应参数

| 名称           | 类型    | 说明                                                    | 备注                                 |
|----------------|---------|---------------------------------------------------------|--------------------------------------|
| local_time     | String  | 设备当前时间，unix时间戳(ms),13位                       |                                      |
| manual_mode    | Boolean | 是否手动设置时间 false:自动获取时间 ture: 手动修改时间  | 默认false; 非手动模式通过ntp自动配置 |
| time_zone      | String  | 设备时区,{-11, 12}                                      | 默认 8                               |
| server_address | String  | ntp服务器地址                                           | 需要指定http或https                  |

响应实例：
```
{

  "code": 200,

  "msg": "OK"，
  
  "data": {

​    "local_time": 1660038271259,

​    "manual_mode": **false**,

​    "time_zone": 8,

​    "server_address": "https://link.bi.sensetime.com/sl"

  },

}
```
6.  异常响应字段见响应错误码说明章节

### 6.16、/v1/device/time设置设备时间

1.  功能描述

设置设备当前时间。

2.  请求地址

https://HOST:PORT/v1/device/time

3.  请求方式

POST

4.  请求参数

| 名称           | 类型    | 是否必须 | 说明                                                    | 备注                                  |
|----------------|---------|----------|---------------------------------------------------------|---------------------------------------|
| local_time     | Long    | N        | 设备当前时间，Unix,毫秒级时间戳(ms),13位                |                                       |
| manual_mode    | Boolean | N        | 是否手动设置时间 false:自动获取时间 ture: 手动修改时间  | 默认false;  非手动模式通过ntp自动配置 |
| time_zone      | String  | N        | 设备时区,{-11, 12}                                      | 默认 8                                |
| server_address | String  | N        | ntp服务器地址                                           |                                       |

请求实例
```
{
        "local_time": 1660038297736,
        "manual_mode": false,
        "time_zone": 8,
        "server_address": "https://link.bi.sensetime.com/sl"
    }
```
5.  响应参数

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 无   | 无   | 无   | 无   |

6.  异常响应字段见响应错误码说明章节

## 7、版本升级

### 7.1、/v1/device/upgrade 升级

1.  功能描述

上传文件至设备端并升级。

2.  请求地址

https://HOST:PORT/v1/upload/file

3.  请求方式

POST

4.  请求参数

请求体采用表单样式，请求头Content-Type参数设置如下：

Content-Type: multipart/form-data

请求体中，提交固件数据：

firmware：指定固件数据；

请求示例：



5.  响应参数

| 名称 | 类型 | 说明 |
|------|------|------|
| 无   | 无   | 无   |

6.  异常响应字段见响应错误码说明章节

# 响应错误码说明

| Code码 | 描述                                                                                   | 备注                                                 |
|--------|----------------------------------------------------------------------------------------|------------------------------------------------------|
| 200    | OK                                                                                     | 请求成功                                             |
| 401    | Unauthorized                                                                           | 表示用户没有权限（令牌、用户名、密码错误）           |
| 403    | Forbidden                                                                              | 服务器理解请求客户端的请求，但是拒绝执行此请求       |
| 500    | Internal Server Error                                                                  | 服务器遇到一个意外情况，无法完成请求                 |
| 1000   | Account Not Exist                                                                      |                                                      |
| 1001   | Password Wrong                                                                         |                                                      |
| 1002   | ValidateTime Error                                                                     | token有效期1-1440分钟，默认5分钟                     |
| 10000  | Invalid value of type                                                                  | type字段无效                                         |
| 10001  | Invalid value of id                                                                    | id字段无效,要求为整形且应在4字节整形范围内           |
| 10002  | Invalid value of group_id                                                              | 要求为整形且应在4字节整形范围内                      |
| 10003  | Invalid value of user_id                                                               | 要求为整形且应在4字节整形范围内                      |
| 10004  | Invalid value of rule_id                                                               | 要求为整形且应在4字节整形范围内                      |
| 10005  | Length limit 32 bytes of name, cannot support special character                        | name字段要求长度1到32字节，且无特殊字符              |
| 10006  | Invalid value of offset or limit                                                       | offset或limit字段要求为整形且应在4字节整形范围内     |
| 10007  | Length limit 45 bytes of ic_number, only support character [a-z][A-Z][0-9][ - , . / ]  | 要求1到4字节，且无特殊字符                           |
| 10008  | "Length limit 45 bytes of id_number, only support character [a-z][A-Z][0-9][ - , . / ] | 1到4字节，且无特殊字符                               |
| 10009  | Length limit 45 bytes of job_number, only support character [a-z][A-Z][0-9][ - , . / ] | 1到4字节，且无特殊字符                               |
| 10010  | Length limit 128 bytes of remark                                                       | 要求128字节以内.                                     |
| 10011  | Length limit 10 KB of feature                                                          | 暂不支持10K以上的特征值                              |
| 10012  | Length limit 10 MB of avatar                                                           | 暂不支持7.5MB大小以上的图片                          |
| 10013  | Invalid value of onset_point or expire_point                                           | 不可为0                                              |
| 10014  | Invalid value of year                                                                  | 不可为0                                              |
| 10015  | Invalid value of month                                                                 | 要求有效月                                           |
| 10016  | Invalid value of day                                                                   | 要求为有效日                                         |
| 10017  | Invalid value of hour                                                                  | 要求为有效的小时                                     |
| 10018  | Invalid value of min                                                                   | 要求为有效的分钟                                     |
| 10019  | Invalid value of sec                                                                   | 要求为有效的秒                                       |
| 10020  | Invalid value of period, up to 3 of period"                                            | 上限3个                                              |
| 10021  | Invalid value of special day, up to 31 of special_days                                 | 上限31个                                             |
| 10022  | The id does not exist                                                                  |                                                      |
| 10023  | The rule_id does not exist                                                             |                                                      |
| 10024  | The group_id does not exist                                                            |                                                      |
| 10025  | The user_id does not exist                                                             |                                                      |
| 10026  | The group type not match with user type                                                | 要求添加绑定的user和group的type相同                  |
| 10027  | The number has reached the limit                                                       | 创建已达上限                                         |
| 10028  | Already exist of name                                                                  |                                                      |
| 10029  | Already exist of group_id                                                              |                                                      |
| 10030  | Already exist of user_id                                                               |                                                      |
| 10031  | Already exist of rule_id                                                               |                                                      |
| 10032  | Extract user feature failed                                                            | 特征值入库失败，可能是特征值格式错误                 |
| 10033  | Decode Base64 image failed                                                             | 图片入库失败，可能是图片损坏或图片中入库人脸未达标准 |
| 50000  | Get device info failed                                                                 | 获取设备信息失败                                     |
| 50100  | Can't restart device                                                                   | 无法重启.                                            |
| 50200  | Can't restore device r                                                                 | 无法还原                                             |
| 60000  | Content Type Error                                                                     | 请求类型错误                                         |
| 60001  | Form data miss,or file size should less than 500MB                                     | 表单内容缺失或未达标准                               |
| 60002  | File format error                                                                      | 固件格式错误，可能是固件已损坏                       |
| 60003  | Not enough storage space                                                               | 要求至少有预留800M的存储空间供升级                   |

