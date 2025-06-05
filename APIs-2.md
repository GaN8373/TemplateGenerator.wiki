TemplateEngine: FreeMarker
TemplateOrder: The data will be processed in the natural (ascending) alphabetical order of the template names.

# Injected

| name           | type               | desc                                | example                                                                                             |
| -------------- | ------------------ | ----------------------------------- | --------------------------------------------------------------------------------------------------- |
| context        | Map<String,Object> | the context can be shared globally  | \${context.put("xxx", "1“)}<br><br>\${context.containsKey("xxx")}                                   |
| namespace      | string             | data from dialog                    | ${namespace}                                                                                        |
| dbms           | class              |                                     | ${dbms.isPostgres()}                                                                                |
| selectedTables | List\<TableData>   |                                     | <#list selectedTables as st></#list>                                                                |
| table          | TableData          | the table currently being processed | ${table.getRawName()}                                                                               |
| columns        | List\<ColumnData>  |                                     |                                                                                                     |
| NameUtil       | class              |                                     | ${NameUtil.toPascalCase(table.getRawName())} == "TSysUser"                                          |
| MapperUtil     | class              |                                     | // regex: `^postgres[\\s\\S]*using gin[\\s\\S]*`<br>${MapperUtil.tryTransformTo(matchName) == "gin" |
# Region Config

| key      | example                        |
| -------- | ------------------------------ |
| fileName | fileName=${table.getRawName()} |
| dir      | dir=Base/Entity                |
```ftl
#region config
fileName=${table.getRawName()}.rs
dir=base/entity
#endregion
```

# UtilAPIs
## MapperUtil

| method                        | desc                                                                                                                                                                                     | example                                                                  |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| tryTransformTo(input: String) | If you want to perform another mapping on different content, for example, if the default value is CURRENT\_TIMESTAMP, you can convert it to 'DateTime.Now' through a configured mapping. | MapperUtil.tryTransformTo(column.getRawDefaultValue()) == "DateTime.Now" |
|                               |                                                                                                                                                                                          |                                                                          |


## NameUtil

| method               | example                |
| -------------------- | ---------------------- |
| toCamelCase          | camelCase              |
| toPascalCase         | PascalCase             |
| toSnakeCase          | snake\_case            |
| toKebabCase          | kebab-case             |
| toScreamingSnakeCase | SCREAMING\_SNAKE\_CASE |

## Dbms

This is the DBMS object for com. intellij. database, which can be wrapped with APIs such as isPostgres

这是com.intellij.database的dbms对象, 可以使用isPostgres这样的包装api.

| method | result        | desc    | desc\_cn                                         | example                                                                                                                                                                                         |
| ------------- | ------- | ------------------------------------------------ | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| getName       | String  | Returning to postgres, What is the name of MySQL | 返回postgres, mysql啥的名称 | <#assign matchName = dbms.getName() + indexData.getRawStatement()><br>// regex: ^postgres\[\\\s\\\S]\*using gin\[\\\s\\\S]\*<br>\${MapperUtil.tryTransformTo(matchName)} |
| isPostgres    | Boolean |                                                  |                       | \${dbms.isPostgres()?string}                                                                                                                                                    |
| isMysql       | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isOracle      | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isBigQuery    | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isRedshift    | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isGreenplum   | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isVertica     | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isMicrosoft   | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isSybase      | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isDb2         | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isHsqldb      | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isH2          | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isDerby       | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isSqlite      | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isExasol      | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isClickHouse  | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isCassandra   | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isHive        | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isSnowflake   | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isMongo       | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isCouchbase   | Boolean |                                                  |                       |                                                                                                                                                                                 |
| isTransactSql | Boolean |                                                  |                       |                                                                                                                                                                                 |

# DataAPIs
## DbStructData
| method       | return           | desc                                 | desc_cn | example                                          |
| ------------ | ---------------- | ------------------------------------ | ------- | ------------------------------------------------ |
| getRawName   | String           | database or schema name              |         |                                                  |
| hasSchema    | Boolean          |                                      |         | \${table.getParent().hasSchema()?then("A", "B")} |
| hasDatabase  | Boolean          |                                      |         |                                                  |
| getFullTable | List\<TableData> | current database full table and view |         |                                                  |

## TableData: IRawDas\<DasTable>,IRawDb

| method                | return                | desc                                                                                                 | desc\_cn                                         | example                                                                   |
| --------------------- | --------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------- |
| getParent             | DbStructData          | the parent structure data as a DbStructData object                                                   | 获取父级结构数据。如果是 Pg，表示 schema；如果是 MySQL，表示 database。 | <#assign DbStructData=table.getParent()><br>\${DbStructData.getRawName()} |
| getColumns            | List\<ColumnData>     | get column from table                                                                                | 获取该表所有列。                                         |                                                                           |
| getIndexList          | List\<IndexData>      | get table all index                                                                                  | 获取该表所有的索引                                        |                                                                           |
| getForeignKeys        | List\<ForeignKeyData> | get foreignKeys from table                                                                           |                                                  |                                                                           |
| getInverseForeignKeys | List\<ForeignKeyData> | Obtain the foreign keys that reference the columns in this table, which are located in other tables. | 获取引用了这个表中的列的外键，这些外键在其他表中。                        |                                                                           |
| getPrimaryColumns     | List\<ColumnData>     | a list of primary key ColumnData objects                                                             | 获取有主键的列。                                         |                                                                           |
| hasTable              | Boolean               |                                                                                                      |                                                  |                                                                           |
| hasView               | Boolean               |                                                                                                      |                                                  |                                                                           |
|                       |                       |                                                                                                      |                                                  |                                                                           |


## ColumnData: IRawDas\<DasColumn>,IRawDb

| method                                  | return                     | desc                                                                                                                                                                                     | desc\_cn                                                                 | example                                                       |
| --------------------------------------- | -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------- |
| tryTransformTo(input: String)           | Nullable\<String>          | If you want to perform another mapping on different content, for example, if the default value is CURRENT\_TIMESTAMP, you can convert it to 'DateTime.Now' through a configured mapping. | 如果你想要将别的内容再做一次映射, 比如默认值是CURRENT\_TIMESTAMP, 你可以将它通过配置的映射转为"DateTime.Now" | \${column.tryTransformTo(column.getRawDefaultValue()) ! "0L"} |
| tryMapValue                             | Nullable\<String>          | getMapperType  alias, result null if fail                                                                                                                                                |                                                                          | \${column.getMapperType() ! "Guid.CreateVersion7()"}          |
| getMapperType                           | String                     | the mapped type string or 'unknow' if conversion fails                                                                                                                                   | 获取映射类型。若转换失败则返回 'unknow'                                                 |                                                               |
| getRawType                              | String                     | the raw data type string                                                                                                                                                                 | 获取原始数据类型字符串。                                                             |                                                               |
| getParent                               | TableData                  | After obtaining the column from the foreign key, it is more convenient to retrieve the table for that column                                                                             | 从外键获取到列之后，拿到那个列的表比较方便                                                    |                                                               |
| getRawDefaultValue                      | String                     | get column default value from ddl, example: md5((gen\_random\_uuid())::text)                                                                                                             | 获取默认值, 以数据库的声明为准, 例: md5((gen\_random\_uuid())::text)                    | (gen\_random\_uuid())::text                                   |
| getIndexList                            | List\<IndexWithColumnData> | a list of ColumnIndexData objects created from the dasIndex elements                                                                                                                     | 获取索引数据列表。                                                                |                                                               |
| <font color="#a5a5a5">getForeignKeyList | List\<ForeignKeyData>      | obsolete: use getForeignKeys<br>del: 3.0.0+<br><br>Get a list of foreign keys, all foreign keys in this list will contain the column                                                     | 已过时：用 getForeignKeys<br>3.0.0以上版本已删除<br><br>获取一个外键列表, 这个外键列表里的所有外键都会包含该列 |                                                               |
| getForeignKeys                          | List\<ForeignKeyData>      | Retrieve the foreign key for the column from the current table                                                                                                                           | 从当前表查找该列的外键                                                              |                                                               |
| getInverseForeignKeys                   | List\<ForeignKeyData>      | Retrieve the list of foreign keys that reference this column from other tables                                                                                                           | 从其他表查找引用了该列的外键                                                           |                                                               |
| hasPrimaryKey                           | Boolean                    |                                                                                                                                                                                          |                                                                          | IsPrimary=\${column.hasPrimaryKey()}                          |
| hasForeignKey                           | Boolean                    |                                                                                                                                                                                          |                                                                          |                                                               |
| hasIndex                                | Boolean                    |                                                                                                                                                                                          |                                                                          |                                                               |
| hasUnique                               | Boolean                    |                                                                                                                                                                                          |                                                                          |                                                               |
| hasAutoGenerated                        | Boolean                    |                                                                                                                                                                                          |                                                                          |                                                               |
| hasNotNull                              | Boolean                    |                                                                                                                                                                                          |                                                                          |                                                               |

## IndexData: IRawDas\<DasIndex>,IRawDb

| result     | method            |
| ---------- | ----------------- |
| getColumns | LIst\<ColumnData> |

## IndexWithColumnData: IRawDas\<DasIndex>,IRawDb

| method         | return            | desc                                                  | desc\_cn    | example                                        |
| -------------- | ----------------- | ----------------------------------------------------- | ----------- | ---------------------------------------------- |
| getOtherColumn | LIst\<ColumnData> | the information of other columns as a specific object | 获取其他列的相关信息。 |                                                |
| hasUnique      | Boolean           |                                                       |             |                                                |
| hasPrimary     | Boolean           |                                                       |             |                                                |

## ForeignKeyData: IRawDas\<DasForeignKey>,IRawDb

| method                                      | return            | desc                                                                                                  | desc\_cn           |
| ------------------------------------------- | ----------------- | ----------------------------------------------------------------------------------------------------- | ------------------ |
| <font color="#7f7f7f">getOtherColumn</font> | LIst\<ColumnData> | obsolete: Unclear meaning<br>del: 3.0.0+<br><br>the information of other columns as a specific object | 获取其他列的相关信息。        |
| getColumns                                  | LIst\<ColumnData> | Search for the referenced column in the table that declares this foreign key                          | 在声明了这个外键的表中查找引用的列  |
| getInverseColumns                           | LIst\<ColumnData> | Search for referenced columns outside the table that declares this foreign key                        | 在声明了这个外键的表之外查找引用的列 |

## Data Obj Shared APIs

| interface           | method             | return    | desc                                                       | desc\_cn              | example                                                 |
| ------------------- | ------------------ | --------- | ---------------------------------------------------------- | --------------------- | ------------------------------------------------------- |
| IRawDas\<T>,IRawDb | getRawDas           | DasObject | the raw DasObject                                          | 获取原始的 Das对象。          |                                                         |
| IRawDas\<T>   | getRawName               | String    | the raw name                                               | 获取原始名称。               | \${table.getRawName()}<br>\${column.getRawName()} |
| IRawDas\<T>   | getRawComment           | String    | the raw comment string                                     | 获取原始注释文本。             |                                                         |
| ------------------- |                    |           |                                                            |                       |                                                         |
| IRawDb     | getRawStatement             | String    | Returns the raw SQL statement associated with this object. | 获取原始语句, 不同的das得到不同的结果 |                                                         |

## RawStatement

### Detail Example Template

```
<#assign PascalCaseName=NameUtil.toPascalCase(table.getRawName())>

#region config
fileName=Query${PascalCaseName}.cs
dir=QueryEndpoint
#endregion

${table.getRawStatement()}
#region Columns
<#list columns as column>
    ${column.getRawStatement()}

    #region index
    <#list column.getIndexList() as indexData>
        ${indexData.getRawStatement()}
    </#list>
    #endregion
</#list>
#endregion
```

### Pg

| kind     | SQL    | remark                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------- |
| table  | create table r\_user\_role<br>    user\_id uuid not null,<br>    role\_id uuid not null,<br>    constraint service\_manage\_r\_user\_role\_pkey<br>        primary key (user\_id, role\_id)<br>);<br>comment on table r\_user\_role is '用户角色关联表';<br>comment on column r\_user\_role.user\_id is '用户ID';<br>comment on column r\_user\_role.role\_id is '角色ID';<br>alter table r\_user\_role<br>    owner to dbuser\_meta;                                                                                                                                                                                                                                                                                   |                                         |
| view   | create view v\_user\_role(user\_id, nick\_name, role\_id, role\_name) as<br>SELECT su.user\_id,<br>       su.nick\_name,<br>       sr.role\_id,<br>       sr.role\_name<br>FROM service\_manage.sys\_user su<br>         LEFT JOIN service\_manage.r\_user\_role rur ON su.user\_id = rur.user\_id<br>        LEFT JOIN service\_manage.sys\_role sr ON sr.role\_id = rur.role\_id;<br>alter table v\_user\_role<br>    owner to dbuser\_dba;<br>grant select on v\_user\_role to dbrole\_readonly;<br>grant select on v\_user\_role to dbrole\_offline;<br>grant delete, insert, update on v\_user\_role to dbrole\_readwrite;<br>grant references, trigger, truncate on v\_user\_role to dbrole\_admin; | Column and index raw statement is empty |
| column | alter table r\_user\_role<br>   add user\_id uuid not null;<br>comment on column r\_user\_role.user\_id is '用户ID'                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                                         |
| index  | create unique index service\_manage\_r\_user\_role\_pkey<br>    on r\_user\_role (user\_id, role\_id);                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                         |

