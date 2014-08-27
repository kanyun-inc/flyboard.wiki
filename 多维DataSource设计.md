###DataSource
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