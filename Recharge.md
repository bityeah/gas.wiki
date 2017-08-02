#### 充值流水
> 充值流水

#### url
> /recharge/list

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
  "time": 1501666695792,
  "data": [
    {
      "id": 1, 
      "tradeNo": "1111", 
      "uid": 1, 
      "source": 1,
      "type": 1,
      "payAccount": "1111",
      "state": 1,
      "amount": 1.00,
      "payTime": 1501713481000,
      "provinceName": "北京市"
    }
  ],
  "code": 200,
  "message": null
}
```