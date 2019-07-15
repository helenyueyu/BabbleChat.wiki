#  Database Schema

## `users`
|    column name    |  datatype  |          details           |
|-------------------|------------|----------------------------| 
|`handle`           |  string    |required                    |
|`id`               |  string    |required                    |
|`email`            |  string    |required                    |
|`fname`            |  string    |                            |
|`lname`            |  string    |                            | 
|`to_share`         |  string    |required                    |
|`to_learn`         |  string    |required                    |
|`password_digest`  |  string    |required                    |
|`date`             |   date     |default Date.now            |