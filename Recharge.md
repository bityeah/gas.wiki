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
uid | false | long | 用户id
source | false | int | 支付方式：1.支付宝 2.微信 3.现金 4.银联 5.苹果支付
payType | false | int | 付款类型：1.缴费 2.预付费
state | false | String | 交易状态 0.失败 1.成功
userType | false | String | 用户类型 1.个人用户 2.商业用户 
provinceId | false | String | 省id
page | false | String | page
pageSize | false | String | pageSize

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
      "tradeNo": "1111",  #流水号
      "uid": 1,  #用户id
      "source": 1, #支付方式：1.支付宝 2.微信 3.现金 4.银联 5.苹果支付
      "type": 1, #付款类型：1.缴费 2.预付费
      "payAccount": "1111", #付款账号
      "state": 1, #交易状态 0.失败 1.成功
      "amount": 1.00, #付款金额
      "payTime": 1501713481000, #付款时间
      "provinceName": "北京市" #付款地区
    }
  ],
  "code": 200,
  "message": null
}
```