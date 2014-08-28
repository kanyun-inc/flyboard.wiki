不同的 Widget 有着不同的 config

## Spline(折线图)

type: 1

config配置如下
```javascript
{
    "name": "24小时新增用户", // 标题
    "reloadInterval": 60000, // 刷新时间间隔
    "limit": 100,  //记录条数
    "maxThreshold": 90,  //可选，Y轴心最大值
    "minThreshold": 0,   //可选，Y轴最小值
    "dataSourceId": 3,  // 数据源 id
    }
}
```

## Pie (饼图)

type: 2

配置如下
```javascript
{
    ""
}
```

## Donut (环形图)

type: 3

配置如下
```javascript
{

}
```

## Number(数字)

type: 4

配置如下：
```javascript
{
    "name": "总用户数", // 标题
    "reloadInterval": 60000, // 刷新时间间隔
    "dataSourceId": 3, // 数据源 id
}
```

## Column (柱形图)

type: 5

配置如下：
```javascript
{

}
```