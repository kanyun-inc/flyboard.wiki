### dashboards

Field | Type | Description | Generation
--- | --- | --- | ---
id | integer | >auto generation | system auto
name | string (notNull) | the name of dashboard | 
created_at | datetime | | system auto
updated_at | datetime | | system auto

### widgets

Field | Type | Description | Generation
--- | --- | ---  | ---
id | integer | | system auto
dashboard_id | integer (notNull) | dashboard that the widget belongs to | 
type | integer (notNull) | the type of widget，eg. Spline is 1, Number is 4 ( refer to [Widget Type](https://github.com/yuantiku/flyboard/wiki/Widget-Type) ) | 
config | text(JSON) (notNull)| widget configuration ( refer to [Widget Type](https://github.com/yuantiku/flyboard/wiki/Widget-Type) ) |

### projects

data_source and dashboard must belong to a project. data_sources and dashboards of different projects are not related.

Field | Type | Description | Generation
--- | --- | --- | ---
id | integer | | system auto
name | string (notNull) | the name of project | 
created_at | datetime | | system auto
updated_at | datetime | | system auto
uuid | string (notNull, system auto generate) | unique id globally，to indicate the dataSource | system auto

### data_sources

Feild | Typ | Description | system auto
--- | --- | --- | ---
id | integer | | system auto
project_id | integer (notNull) | 关联 project 的 id | 
name | string (notNull) | 数据项说明 | 
key | string  (notNull) | 数据项名称 |
config | text(JSON) | configuration of dataSource, eg. dimensions ( refer to [DataSource Dimension](https://github.com/yuantiku/flyboard/wiki/DataSource-Dimension) )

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