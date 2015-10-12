### Column.Form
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
### ForeignKey.Form
| Name                     | Type                                                     | Description|
|--------------------------|----------------------------------------------------------|------------|
| ```sourceTable```        | ```String```                                             |            |
| ```sourceColumn```       | ```String```                                             |            |
| ```destinationTable```   | ```String```                                             |            | 
| ```destinationColumn```  | ```String```                                             |            | 

Example:
```json
Columns:
{
  "sourceTable":"Profile",
  "sourceColumn":"user_id",
  "destinationTable":"User",
  "destinationColumn":"id"
}
```
### TableDefinition.Form
| Name                     | Type                                                     | Description|
|--------------------------|----------------------------------------------------------|------------|
| ```tableName```          | ```String```                                             |            |
| ```columns```            | [```Column.Form[]```](#user-content-columnform)          |            |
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
### Task.Form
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
### TaskSet.Form
| Name                  | Type                                                              | Description|
|-----------------------|-------------------------------------------------------------------|------------|
| ```taskSetName```     | ```String```                                                      |            |
| ```tableDefinitions```| [```TableDefinition.Form[]```](#user-content-tabledefinitionform) |            |
| ```foreignKeys```     | [```ForeignKey.Form[]```](#user-content-foreignkeyform)           |            |
| ```tasks```           | [```Task.Form```](#user-content-taskform)                         |            |
| ```isHomework```      | ```String```                                                      |            |
Example:  
```json
TaskSet: {
  "taskSetName": "yeah namen", 
  "tableDefinitions":  [
    {
      "tableName":  "User",
      "columns":    [ 
        {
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
  "foreignKeys":       [], 
  "tasks":             [],
  "isHomework":         false,
}
```