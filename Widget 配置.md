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
    "dataInfos": [{
         "id": 3
     },
     {
         "id": 4
     }],  // 多个数据源
    }
}
```

## Pie (饼图)

type: 2

config配置如下
```javascript
{
    "name": "总用户"
    "reloadInterval": 100000,
    "dataInfos": [{
         "id": 3
     },
     {
         "id": 4
     }],  // 多个数据源
}
```

## Donut (环形图)

type: 3

config配置如下
```javascript
{
    "name": "短信到达率", // 标题
    "reloadInterval": 60000, // 刷新时间间隔
    "dataInfos": [{
        "id": 3
    }] // 单数据源 id，保存为dataInfos的第一个元素
}
```

## Number(数字)

type: 4

config配置如下：
```javascript
{
    "name": "总用户数", // 标题
    "reloadInterval": 60000, // 刷新时间间隔
    "dataInfos": [{
        "id": 3
    }] // 单数据源 id，保存为dataInfos的第一个元素
}
```

## Column (柱形图)

type: 5

config配置如下：
```javascript
{
    "name": "中学用户", // 标题
    "reloadInterval": 60000, // 刷新时间间隔
    "limit": 100, //查看记录条数
    "dataInfos": [{
         "id": 3
     },
     {
         "id": 4
     }],  // 多个数据源
}
```