#### Step 1.  Configure
***
##### DataSource

The dimensions are configured in `config` field, at least 0 dimension, and at most 3 dimensions are supported.

```javascript
{
    "config":{
        "dimensions": [      // optional
       {
            "key": "course",    // used when post new record
            "name": "COURSE",
            "type": "string"    // not need to fill in, default value
        },
       {
            "key": "class_time",
            "name": "CLASS HOUR",
            "type": "string"    // not need to fill in, default value
        },
       ...
       ]
    }
}
```

#### Step 2.  Prepare data
***
##### Record

dimension value must be included when post record, and the number of dimensions must match.

eg.
```javascript
{
    "value": 100,
    "year": 2014,
    "month": 7,
    "day": 3,
    "hour": 16,
    "minute": 0,
    "second": 0,
    "course": 'english',   // 1st dimension, the key of dimension, 'course', is used here
    "class_time": "xxx"    // 2nd dimension, the key of dimension, 'class_time', is used here
}
```

#### Step 3.  Display data
***
##### Widget

 | single DataSource Widget | Multiple DataSource Widget
--- | --- | --- 
Widget Type | Number, Donut | Spline, Pie, Column
Mode | support 1 dataSoure. (1) 1 dataSource with no dimensions; (2) 1 dataSource with dimensions, for each dimension, you can choose 'aggregation', which will sum records with different value for that dimension, or you can specified value for the dimension, which will only display record that ；| 多数据源；支持2种模式，（1）“单数据源拆分（Drilldown）”模式，对一个数据源按某个维度拆分数据；（2）“多数据源聚合（Splice）”模式，每个数据源支持“无维度”，“单维度”，“多维度”的聚合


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
        }]
    }
}
```