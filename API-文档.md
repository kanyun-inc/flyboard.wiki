### records (data collector)

是否完成 | 方法 | URL | 返回值 | 参数 | 说明
--- | --- | --- | --- | ---
[ ] | POST | /api/records/:uuid | Record | - | 添加一个 record

#### Record
```json
{
    "value": 100,
    "year": 2014,
    "month": 6,
    "day": 24
}
```

### project

是否完成 | 方法 | URL | 返回值 | 参数 | 说明
--- | --- | --- | --- | --- | ---
[ ] | GET | /api/projects | Project | - | 获取所有的 project
[ ] | GET | /api/projects/:id | Project | 根据 id 获取 project
[ ] | POST | /api/projects | Project | Project | 新建一个 project
[ ] | PUT | /api/projects/:id | Project | Project | 更新 project
[ ] | DELETE | /api/projects/:id | - | - | 删除 project

#### Project
```json
{
    "id": 1, // 创建不需要 id
    "name": "foo"
}
```

### dashboard

是否完成 | 方法 | URL | 返回值 | 参数 | 说明
--- | --- | --- | --- | --- | ---
[ ] | GET | /api/dashboards | Dashboard | - | 获取所有的 dashboard
[ ] | GET | /api/dashboards/:id | Dashboard | 根据 id 获取 dashboard
[ ] | POST | /api/dashboards | Dashboard | Dashboard | 新建一个 dashboard
[ ] | PUT | /api/dashboards/:id | Dashboard | Dashboard | 更新 dashboard
[ ] | DELETE | /api/dashboards/:id | - | - | 删除 dashboard

#### Dashboard
```json
{
    "id": 1, // 创建不需要 id
    "name": "foo"
}
```

### widget

是否完成 | 方法 | URL | 返回值 | 参数 | 说明
--- | --- | --- | --- | --- | ---
[ ] | GET | /api/dashboards/:dashboardId/widgets | Widget | - | 获取所有的 dashboard
[ ] | GET | /api/dashboards/:dashboardId/widgets/:id | Widget | 根据 id 获取 dashboard
[ ] | POST | /api/dashboards/:dashboardId/widgets | Widget | Widget | 新建一个 dashboard
[ ] | PUT | /api/dashboards/:dashboardId/widgets/:id | Widget | Widget | 更新 dashboard
[ ] | DELETE | /api/dashboards/:dashboardId/widgets/:id | - | - | 删除 dashboard

#### Widget
```json
{
    "id": 1, // 创建不需要 id
    "name": "foo"
}
```

### data_sources

是否完成 | 方法 | URL | 返回值 | 参数 | 说明
--- | --- | --- | --- | --- | ---
[ ] | GET | /api/data_sources | DataSource | - | 获取所有的 data_source
[ ] | GET | /api/data_sources/:id | DataSource | 根据 id 获取 data_source
[ ] | POST | /api/data_sources | DataSource | DataSource | 新建一个 data_source
[ ] | PUT | /api/data_sources/:id | DataSource | DataSource | 更新 data_source
[ ] | DELETE | /api/data_sources/:id | - | - | 删除 data_source

#### DataSource
```json
{
    "id": 1, // 创建不需要 id,
    "uuid": "550e8400-e29b-41d4-a716-446655440000", // 创建时服务器自动生成
    "project_id": 1, 
    "name": "foo"
}
```