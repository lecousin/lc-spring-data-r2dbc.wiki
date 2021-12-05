# Schema generation

The class `SchemaBuilderFromEntities` allows to build a `RelationalDatabaseSchema` from a list of entity classes.

Then the schema can be used on a dialect (`RelationalDatabaseSchemaDialect`) to generate statements, that can be printed or executed on a database.

For example:

```java
@Component
public class MyClass {

  @Autowired
  private LcReactiveDataRelationalClient lcClient;
  
  public Mono<Void> createSchema() {
    RelationalDatabaseSchema schema = new SchemaBuilderFromEntities(lcClient).build(LcEntityTypeInfo.getClasses());
    SchemaStatements statements = lcClient.getSchemaDialect().createSchemaContent(schema);
    // print to console
    statements.print(System.out);
    // drop and create content on database
    return lcClient.dropCreateSchemaContent(schema);
  }
}
```
