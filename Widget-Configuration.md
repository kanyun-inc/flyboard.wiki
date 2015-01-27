The structure of `config` field for different widget types.

## Spline

`type: 1`

`config` field:
```javascript
{
    "name": "new users in 24 hours", // name
    "limit": 100,  // the number of displayed records
    "maxThreshold": 90,  // optional, max value of Y axis
    "minThreshold": 0,   // optional, min value of Y axis
    "dataInfos": [{
         "id": 3
     },
     {
         "id": 4
     }],  // support multiple dataSources
    }
}
```

## Pie

`type: 2`

`config` field:
```javascript
{
    "name": "all users",
    "dataInfos": [{
         "id": 3
     },
     {
         "id": 4
     }],  // support multiple dataSources
}
```

## Donut

`type: 3`

`config` field: 
```javascript
{
    "name": "SMS arrival rate", // name
    "dataInfos": [{
        "id": 3
    }] // array with 1 element, only support single dataSource
}
```

## Number

`type: 4`

`config` configuration: 
```javascript
{
    "name": "all users", // name
    "dataInfos": [{
        "id": 3
    }] // array with 1 element, only support single dataSource
}
```

## Column

`type: 5`

config配置如下：
```javascript
{
    "name": "middle school users", // name
    "limit": 100, // the number of displayed records
    "dataInfos": [{
         "id": 3
     },
     {
         "id": 4
     }],  // support multiple dataSources
}
```