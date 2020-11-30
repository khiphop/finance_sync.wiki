
<details>
<summary>99. 文档标题</summary>

- URL
```
base_url + common/user/findlist
```


- 传入参数

字段名 | 说明  | 类型 | 必需
---|---|---|---
json | json数组 |  json    | 是


json字段 | 说明  | 类型 | 必需
---|---|---|---
fieldName |   |    |
fieldName |   |    |
 

- 请求参数结构
```json
{
    "PeerSignature":"张三分",
    "PeerAddress":"翠柏路288号",
}
```

- 请求参考
```
http://erplocal.iflying.com:8899/common/user/login?userName=luyuhong&pwd=a&fromTest=true
```



- 返回

```json
{
    "code": 700,
    "messages": "提示:操作成功",
    "data": ""
}
```


```json
{
    "code": 602,
    "messages": "参数错误:json参数错误"
}
```



- 返回字段解释

字段名 | 说明
---|---
Title | 标题

</details>
<br>
