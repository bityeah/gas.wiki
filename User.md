#### 接口功能
> 描述接口功能

#### url
> /user/update

#### 支持格式
> json

#### http请求方式
> post

#### 是否需要登录
> 否

#### 请求参数

参数 | 必选 | 类型 | 说明
---|---|---|---
username | true | String | 用户名
password | true | String | 密码

#### 返回字段

返回字段 | 字段类型 | 说明
---|---|---
code | int | 返回结果状态
message | String | 错误信息
data | object | 数据内容
#### 接口示例

```
{
  "time": 1501647528640,
  "data": [
    {
      "id": 1,
      "username": "zhaohg", #用户名
      "contact": "adf",     #联系人
      "type": 1,     #用户类型 1.个人用户 2.商业用户
      "phone": "15088655457", #手机号
      "state": 1, #用户状态 0.禁用 1.正常
      "provinceId": 1, #省id
      "cityId": 1, #市id
      "areaId": 1, #区id
      "address": "11", #省市区地址
      "createTime": 1501682172000
    }
  ],
  "code": 200,
  "message": null
}
```