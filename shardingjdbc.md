## 1.Can not update sharding key, logic table[t_XXX]
原因：作为分片键的列不能作为update语句的更新列  
解决: 使用mybatis-plus时可以在对应的分片键的列字段添加 

```
@TableField(value = "xxx", updateStrategy = FieldStrategy.NEVER)
```



## 2.单表分页查询提示表找不到，无法正确解析逻辑表

原因：使用PageHelper.doSelectPageInfo分页查询情况下默认会自动做查询数量的处理，如果原sql包括了分组查询，该sql查询数量会自动嵌套子查询select count(0) from (xxxxx) table_count，导致数量查询的sql出现子查询，参见shardingjdbc[SQL :: ShardingSphere (apache.org)](https://shardingsphere.apache.org/document/current/cn/features/sharding/use-norms/sql/)，要求子查询中使用WHERE条件时，必须包含分片键，当外层查询中也包含分片键时，子查询和外层查询中的分片键必须保持一致；

解决:PageHelper.doSelectPageInfo分页查询情况下设置count为false,单独查询出总数，手动设置到PageInfo对象

## 3.启动报错 is valid,需要添加以下组件

```java
@Configuration
public class DataSourceHealthConfig extends DataSourceHealthContributorAutoConfiguration {

    @Value("${spring.datasource.druid.validation-query:select 1}")
    private String defaultQuery;

    public DataSourceHealthConfig(Map<String, DataSource> dataSources, ObjectProvider<DataSourcePoolMetadataProvider> metadataProviders) {
        super(dataSources, metadataProviders);
    }

    @Override
    protected AbstractHealthIndicator createIndicator(DataSource source) {
        DataSourceHealthIndicator indicator = (DataSourceHealthIndicator) super.createIndicator(source);
        if (!StringUtils.hasText(indicator.getQuery())) {
            indicator.setQuery(defaultQuery);
        }
        return indicator;
    }
}
```