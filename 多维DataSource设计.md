###DataSource

config字段中保存维度信息。

```javascript
{
    "config":{
        "dimensions": [{     //可选
            "key": "course",    //打Record时用到的维度参数名称
            "name": "课程",
            "type": "string"    //不需要填写，默认都是string
        },
       {
            "key": "class_time",
            "name": "课时",
            "type": "string"    //不需要填写，默认都是string
        },
       }]
    }
}
```

###Record

打数据时加入维度信息，如：

```javascript
{
    "value": 100,
    "year": 2014,
    "month": 7,
    "day": 3,
    "hour": 16,
    "minute": 0,
    "second": 0,
    "course": 'english',
    "class_time": "xxx"    //共2个维度，与dataSource中配置的维度个数一致，名称"course"与"class_time"，与dataSource中对应
}
```

###Widget

 | 单数据源Widget | 多数据源Widget
--- | --- | --- 
Widget | Number, Donut | Spline, Pie, Column
 方案 | 单数据源；支持对“无维度”，“单维度”，“多维度”的“聚合（Splice）”；| 多数据源；支持2种模式，（1）“单数据源拆分（Drilldown）”模式，对一个数据源按某个维度拆分数据；（2）“多数据源聚合（Splice）”模式，每个数据源支持“无维度”，“单维度”，“多维度”的聚合


Widget中保存的dimensions结构为：

```javascript
{
    "config":{
        "dataInfos":[{
            "id": 3,
            "dimensions": [{     //可选
                "key": "course",    //打Record时用到的维度参数名称
                "name": "课程",
                "type": "string"    //不需要填写，默认都是string
                },
               {
                "key": "class_time",
                "name": "课时",
                "type": "string"    //不需要填写，默认都是string
             }]
        }],
        "name": "xxx",
        ……
    }
}
```