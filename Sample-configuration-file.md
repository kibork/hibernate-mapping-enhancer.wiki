The default behavior is to create indexes on all Foreign Keys and all column that are enums

In order to have more control and exclude specific columns please create the configuration file:

Place the following file on your class path: HibernateEnhancedMappingService.properties

### Sample
    
    # Enable or disable index generation on Foreign Keys
    org.hibernate.enhanced.EnhancedMappingService.createIndexOnForeignKeys=true
    # A coma separated list, of regular expression to filter columns from indexing. Matching     TableName.ColumnName 
    org.hibernate.enhanced.EnhancedMappingService.createIndexOnForeignKeys.excludeColumns=Domain_Users\\.users_id

    #Enable or disable index generation on enumerated columns
    org.hibernate.enhanced.EnhancedMappingService.createIndexOnEnums=true
    #A coma separated list, of regular expression to filter columns from indexing. Matching TableName.ColumnName 
    org.hibernate.enhanced.EnhancedMappingService.createIndexOnEnums.excludeColumns=


Download [sample configuration file](https://github.com/kibork/hibernate-mapping-enhancer/blob/master/src/test/resources/HibernateEnhancedMappingService.properties)