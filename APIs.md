TemplateEngine: FreeMarker
# Injected
```java
// namespace: String
${namespace}
${namespace?replace(".","::")}

// NameUtil: Obj; see h1 NameUtil

// Table: Obj; see h1 table
// columns: Collection<Column>; see h1 columns

```

# NameUtil

NameUtil.toCamelCase(String input): Converts a string to camelCase. / 将字符串转换为驼峰命名法。

NameUtil.toPascalCase(String input): Converts a string to PascalCase. / 将字符串转换为帕斯卡命名法。

NameUtil.toSnakeCase(String input): Converts a string to snake_case. / 将字符串转换为蛇形命名法。

NameUtil.toKebabCase(String input): Converts a string to kebab-case. / 将字符串转换为短横线命名法。

NameUtil.toScreamingSnakeCase(String input): Converts a string to SCREAMING_SNAKE_CASE. / 将字符串转换为大写蛇形命名法。

example:
```java
public class ${NameUtil.toPascalCase(table.getName())}
```

# Table Obj

getRawName(): String: Returns the name of the database table. / 返回数据库表的名称。

// injected getColumns(): Collection<ColumnData>: Returns a collection of column data for the table. / 返回表中列数据的集合。 

getRawComment(): String; database comment. / 数据库的注释。

getPrimaryColumns(): IList<Column>; can empty, primary column list / 可能为空列表, 主键列的集合

example:
```java
${table.getRawComment()}
```

# DbStructData
from table.getParent();
api: 
```kotlin
    fun getRawName(): String{
        return parent?.name ?: ""
    }

    fun hasSchema(): Boolean{
        return parent?.kind == ObjectKind.SCHEMA_OBJECT
    }

    fun hasDatabase(): Boolean{
        return parent?.kind == ObjectKind.DATABASE
    }
```

# Columns Collection
## column obj
getRawData(): DasColumn: Returns the raw database column object. / 返回原始数据库列对象。

getMapperType(): String: Determines and returns the mapped data type of the column. / 确定并返回列的映射数据类型。

getRawName(): String: Returns the name of the database column. / 返回数据库列的名称。

getRawComment(): String: Returns the comment of the database column. / 返回数据库列的注释。

getRawType(): String; Return database type. / 返回数据库的列类型.

hasPrimaryKey(): Boolean: Checks if the column is a primary key. / 检查该列是否为主键。

hasForeignKey(): Boolean: Checks if the column is a foreign key. / 检查该列是否为外键。

hasIndex(): Boolean: Checks if the column has an index. / 检查该列是否具有索引。

example:
```java
/**
    * ${column.getRawComment()}
    */
    <#if column.hasPrimaryKey() == true>
    [PrimaryKey]
    </#if>
    private ${column.getMapperType()} ${column.getRawName()};
```

# config example
```properties

#region config
fileName=${NameUtil.toPascalCase(table.getRawName())}.cs
dir=Entity
#endregion

```

# Template Example
```java
#region config
fileName=${NameUtil.toPascalCase(table.getRawName())}.cs
dir=Entity
#endregion


/**
* ${table.getRawComment()}
*
* @Date ${.now?string('yyyy-MM-dd HH:mm:ss')}
*/
public class ${NameUtil.toPascalCase(table.getRawName())} {

<#list columns as column >
    /**
    * ${column.getRawComment()}
    */
    <#if column.hasPrimaryKey()>
    [PrimaryKey]
    </#if>
    private ${column.getMapperType()} ${column.getRawName()};
</#list>

}
```