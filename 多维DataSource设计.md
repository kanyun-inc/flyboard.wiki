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

###Record

打数据时将维度信息作为参数传入。

/api/projects/dcbcca90-fdcd-11e3-bb63-0109305c3227/data_sources/login.user<b>?course=english&class_time=xxx</b>