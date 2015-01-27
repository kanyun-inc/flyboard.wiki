### dashboards

Field | Type | Description
--- | --- | ---
id | integer |
name | string (notNull) | the name of dashboard
created_at | datetime | 
updated_at | datetime |

### widgets

Field | Type | Description
--- | --- | --- 
id | integer
dashboard_id | integer (notNull) |
type | integer (notNull) | the type of widget，eg. Spline is 1, Number is 4 ( refer to [Widget Configuration](https://github.com/yuantiku/flyboard/wiki/Widget-Configuration) )
config | text(JSON) (notNull)| widget configuration ( refer to [Widget Configuration](https://github.com/yuantiku/flyboard/wiki/Widget-Configuration) )

### projects

project 用来给 data_source 分组，避免 data_source 名字冲突。

字段 | 类型 | 说明
--- | --- | ---
id | integer | 
name | string (notNull) | 项目名称
created_at | datetime | 
updated_at | datetime |
uuid | string (notNull，系统生成) | 全局唯一 id，用来标识这个数据源

### data_sources

字段 | 类型 | 说明
--- | --- | ---
id | integer
project_id | integer (notNull) | 关联 project 的 id
name | string (notNull) | 数据项说明
key | string  (notNull) | 数据项名称
config | text(JSON) | dataSource的配置，比如，维度

### records

字段 | 类型 | 说明
--- | --- | ---
id | integer
data_source_id | integer (notNull) | 关联 data_source 的 id
value | integer (notNull)
year | integer |
month | integer |
day | integer
hour | integer
minute | integer
second | integer
dim1 | string | 支持的第一个维度
dim2 | string | 支持的第二个维度