#### 接口功能
> 省市区

#### url
> /region/list

#### 支持格式
> json

#### http请求方式
> get

#### 是否需要登录
> 否

#### 请求参数

参数 | 必选 | 类型 | 说明
---|---|---|---
parentId | true | int | 区域id 等于0查省list

#### 返回字段

返回字段 | 字段类型 | 说明
---|---|---
code | int | 返回结果状态
message | String | 错误信息
data | object | 数据内容
#### 接口示例

```
{
  "time": 1501664400756,
  "data": [
    {
      "id": 1,
      "name": "北京",
      "parentId": 0,
      "pinyin": "beijing",
      "suffix": "市",
      "zipCode": "110000",
      "code": "010",
      "sort": 1,
      "level": 1
    },
    {
      "id": 12,
      "name": "浙江",
      "parentId": 0, #父id
      "pinyin": "zhejiang",
      "suffix": "省",
      "zipCode": "330000", #邮政编码
      "code": "", #区号
      "sort": 12, #排序
      "level": 1  #等级
    }
  ],
  "code": 200,
  "message": null
}
```