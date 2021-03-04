# 1.Can not update sharding key, logic table[t_XXX]
原因：作为分片键的列不能作为update语句的更新列  
解决: 使用mybatis-plus时可以在对应的分片键的列字段添加 @TableField(value = "xxx", updateStrategy = FieldStrategy.NEVER)