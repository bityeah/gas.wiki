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
parentId | false | int | 区域id

#### 返回字段

返回字段 | 字段类型 | 说明
---|---|---
code | int | 返回结果状态
message | String | 错误信息
data | object | 数据内容
#### 接口示例

```
{
	"code": 200,
	"message": "",
	"data": {
		"username": "bityeah" 
		"id": 1
	}
}
```