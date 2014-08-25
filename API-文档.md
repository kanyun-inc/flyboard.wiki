### records

方法 | URL | 返回值 | 参数 | 说明
 --- | --- | --- | --- | ---
 POST | /api/projects/dcbcca90-fdcd-11e3-bb63-0109305c3227/data_sources/login.user| Record | - | 添加一个 record，Data Collector API
GET  | /api/data_sources/:id/records 或 /api/data_sources/:id/records?limit=3 | Record | － | 返回某个data_source的所有records，limit参数可选，表示返回limit个Record
GET | /api/data_sources/:id/records | Record | - | 获取某个data_source的所有record
DELETE | /api/records/:id | - | - | 删除record

#### Record
```javascript
{
    "value": 100,
    "year": 2014, // 可选
    "month": 6, // 可选, 1-12
    "day": 24, // 可选, 1-31
    "hour": 23, // 可选, 0-23
    "minute": 12, // 可选, 0-59
    "second": 0 // 可选, 0-59
}
```

### project

 方法 | URL | 返回值 | 参数 | 说明
 --- | --- | --- | --- | ---
 GET | /api/projects | Project | - | 获取所有的 project
 GET | /api/projects/:id | Project | 根据 id 获取 project
 POST | /api/projects | Project | Project | 新建一个 project
 PUT | /api/projects/:id | Project | Project | 更新 project
 DELETE | /api/projects/:id | - | - | 删除 project

#### Project
```javascript
{
    "id": 1, // 创建不需要 id
    "name": "foo"
}
```

### dashboard

 方法 | URL | 返回值 | 参数 | 说明
 --- | --- | --- | --- | ---
 GET | /api/dashboards | Dashboard | - | 获取所有的 dashboard
 GET | /api/dashboards/:id | Dashboard ｜ － | 根据 id 获取 dashboard
 POST | /api/dashboards | Dashboard | Dashboard | 新建一个 dashboard
 PUT | /api/dashboards/:id | Dashboard | Dashboard | 更新 dashboard
 DELETE | /api/dashboards/:id | - | - | 删除 dashboard

#### Dashboard
```javascript
{
    "id": 1, // 创建不需要 id
    "name": "foo",
    "config": {
        "layout": {
            "rows": [
                {
                "columns": [
                    {
                        "span": 6, // span 取值范围是 1-12，同一个 row 中所有的 span 加合不能超过 12
                        "id": 1
                    },
                    {
                        "span": 6,
                        "id": 2
                    }
                ]
            },
            {
                "columns": [
                    {
                        "span": 12,
                        "id": 3
                    }
                ]
            }
            ]
        }
    }
}
```

以上的配置对应于以下的 layout 效果

```
+-------------------+-------------------+
|                   |                   |
|   widget 1        |     widget 2      |
|                   |                   |
|                   |                   |
+-------------------+-------------------+
|                                       |
|                                       |
|            widget 3                   |
|                                       |
|                                       |
+---------------------------------------+
```


### widget

 方法 | URL | 返回值 | 参数 | 说明
 --- | --- | --- | --- | ---
 GET | /api/dashboards/:dashboardId/widgets | Widget | - | 获取所有的 widget
 GET | /api/dashboards/:dashboardId/widgets/:id | Widget ｜ － | 根据 id 获取 widget
 POST | /api/dashboards/:dashboardId/widgets | Widget | Widget | 新建一个 widget
 PUT | /api/dashboards/:dashboardId/widgets/:id | Widget | Widget | 更新 widget
 DELETE | /api/dashboards/:dashboardId/widgets/:id | - | - | 删除 widget

#### Widget
```javascript
{
    "id": 1, // 创建不需要 id
    "type": 1, // widget 的类型，详见 widget 配置
    "dashboard_id": 1, 
    "config": {} // widget 配置
}
```
不同的 widget 有着不同的 config 结构，详情参考 [widget 配置](https://github.com/yuantiku/flyboard/wiki/Widget-%E9%85%8D%E7%BD%AE)

### data_sources

 方法 | URL | 返回值 | 参数 | 说明
 --- | --- | --- | --- | ---
 GET | /api/data_sources | DataSource | folder_id | 获取所有的 data_source;如果传递了folder_id参数，当folder_id为0，获取所有不属于任何folder的data_source，否则获取属于该folder_id的data_source
 GET | /api/data_sources/:id | DataSource  ｜ id | 根据 id 获取 data_source
 POST | /api/data_sources | DataSource | - | 新建一个 data_source
 PUT | /api/data_sources/:id | DataSource | DataSource | 更新 data_source
 DELETE | /api/data_sources/:id | - | - | 删除 data_source

#### DataSource
```javascript
{
    "id": 1, // 创建不需要 id,
    "key": "login.user",
    "project_id": 1, 
    "name": "登录用户数",
    "folder_id": 1  //可选
}
```

### folders

方法 | URL | 返回值 | 参数 | 说明
 --- | --- | --- | --- | ---
 GET  | /api/folders/:id | Folder | - | 返回某个folder
 GET  | /api/folders | Folder | - | 返回所有folders
 GET  | /api/folders/:parent_id/folders | Folder | - | 返回属于某个folder_id的所有folders
 POST | /api/folders| Folder | - | 添加一个 folder
 PUT  | /api/folders/:id | Folder | - | 更新 folder
 DELETE | /api/folders/:id | - | recursive | 删除folder。如果recursive==true, 删除属于该folder的所有子folder和data_source；否则，将其子folder和data_source修改为从属于该folder的父folder

#### Folder
```javascript
{
    "id": 1, // 创建不需要 id
    "name": xxx,
    "parent_id": 2, // 可选
}
```