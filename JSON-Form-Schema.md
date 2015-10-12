### Column
| Name                     | Type                                                     | Description|
|--------------------------|----------------------------------------------------------|------------|
| ```columnName```         | ```String```                                             |            |
| ```data_type```          | ```String```                                             |            |
| ```primaryKey```         | ```Boolean```                                            |            | 
| ```notNull```            | ```Boolean```                                            |            | 
| ```datagenSet```         | ```Number```                                             |            | 

Example:
```json
Columns:
{
  "columnName": "FirstName",
  "data_type":  "Varchar(255)",
  "primaryKey": false,
  "notNull":    true,
  "datagenSet": 1
}
```

### TableDefinition
| Name                     | Type                                                     | Description|
|--------------------------|----------------------------------------------------------|------------|
| ```tableName```          | ```String```                                             |            |
| ```columns```            | [```Columns[]```](#user-content-column)                  |            |
| ```extension```          | ```String```                                             |            | 
Example:
```json
TableDefinition:
{
  "tableName":  "User",
  "columns":    [ 
    {
        "columnName": "FirstName",
        "data_type":  "Varchar(255)",
        "primaryKey": false,
        "notNull":    true,
        "datagenSet": 1
    }
  ],
  "extension":  "INSERT INTO User(FirstName) Values ('Kéqz');"
}
```
### Task
| Name                     | Type                                                     | Description|
|--------------------------|----------------------------------------------------------|------------|
| ```taskSet```            | ```Number ```                                            |            |
| ```taskText```           | ```String```                                             |            |
| ```refStatement```       | ```String```                                             |            |
| ```evalstrategy```       | ```Number```                                             |[SET, LIST] |
| ```points```             | ```Number```                                             |            |
| ```requiredterm```       | ```Number```                                             |[WITH, AS, SELECT, FROM, JOIN, ON, WHERE, GROUP BY, HAVING, ORDER BY, COUNT, SUM, LEFT OUTER JOIN, RIGHT OUTER JOIN, AVG, MAX, MIN] |

Example:  
```json
Task:
{
  "taskSet":            1,
  "taskText":           "Find all user",
  "refStatement":       "SELECT * FROM User",
  "evalstrategy":       Number,
  "points":             1,
  "requiredterm":       Number,
}

```
### TaskSet
| Name                     | Type                                                     | Description|
|--------------------------|----------------------------------------------------------|------------|
| ```tableDefinitions```   | [```TableDefinition[]```](#user-content-tabledefinition) |            |
| ```foreignKeys```        | [```ForeignKey[]```](#user-content-foreignkey)           |            |
| ```tasks```              | [```Task```](#user-content-task)                         |            |
| ```isHomework```         | ```String```                                             |            |
Example:  
```json
TaskSet: { 
  "id":                 1,
  "tableDefinitions":  [
    {
      "id":         13,
      "tableName":  "User",
      "columns":    [ 
        {
          "id":         12,
          "columnName": "FirstName",
          "data_type":  "Varchar(255)",
          "primaryKey": false,
          "notNull":    true,
          "foreignKey":  null,
          "datagenSet": 1
        }
      ],
      "extension":  "INSERT INTO User(FirstName) Values ('Kéqz');"
    }
  ],
  "tasks":              Task[],
  "isHomework":         false,
}
```
