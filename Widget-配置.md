不同的 Widget 有着不同的 config

## Number

type: 1

Number 显示一个数字以及一个折线图。

配置如下
```javascript
{
    "name": "24小时新增用户", // 标题
    "dataSourceId": 3, // 数据源 id
    "reloadInterval": 60000, // 刷新间隔
    "limit": 1440 // 折线图中最大的数据点个数
}
```