+------------------+
|      Category    |
+------------------+
| - CategoryID     | <<PK>>
| - Name           |
| - Description    |
| - Created        |
| - Updated        |
+------------------+

+-----------------------------+
|    EFMigrationsHistory      |
+-----------------------------+
| - MigrationID               | <<PK>>
| - ProductVersion            |
+-----------------------------+

+----------------------------+
|        Transaction         |
+----------------------------+
| - TransactionID            | <<PK>>
| - Description              |
| - Amount                   |
| - RegisterDate             |
| - CategoryID               | <<FK>> (Category)
| - Type                     |
| - Created                  |
| - Updated                  |
+----------------------------+

+-------------------+
|       User        |
+-------------------+
| - UserID          | <<PK>>
| - Name            |
| - Email           |
| - Password        |
| - Created         |
| - Updated         |
+-------------------+
