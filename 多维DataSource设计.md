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

打数据时将维度信息作为参数传入。

例如：?course=english&class_time=xxx

###Widget

 | 单数据源Widget | 多数据源Widget
--- | --- | --- 
Widget | Number, Donut | Spline, Pie, Column
 方案 | 单数据源；支持对“无维度”，“单维度”，“多维度”的“聚合（Splice）”；| 多数据源；支持2种模式，（1）“单数据源拆分（Drilldown）”模式，对一个数据源按某个维度拆分数据；（2）“多数据源聚合（Splice）”模式，每个数据源支持“无维度”，“单维度”，“多维度”的聚合