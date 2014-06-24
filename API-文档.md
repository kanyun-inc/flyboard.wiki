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
    "id": 1, // 创建 project 不需要 id
    "name": "foo"
}
```
