#  Database Schema

## `users`
|    column name    |  datatype  |          details           |
|-------------------|------------|----------------------------| 
|`id`               |  string    |required                    |
|`username`         |  string    |required                    | 
|`email`            |  string    |required                    |
|`fname`            |  string    |                            |
|`lname`            |  string    |                            | 
|`to_share`         |  string    |required                    |
|`to_learn`         |  string    |required                    |
|`password_digest`  |  string    |required                    |
|`date`             |   date     |default Date.now            |

## `babble_books`
|    column name    |  datatype  |          details           |
|-------------------|------------|----------------------------|  
|`id`               |  string    |required                    |
|`title`            |  string    |required                    |
|`terms`            |  object    |required                    |  
|`userId`           |  objectId  |required, reference         |
|`date`             |   date     |default Date.now            |

## `babble_buddies`
|    column name    |  datatype  |          details           |
|-------------------|------------|----------------------------|  
|`user1_id`         |  string    |required, ref               |
|`user2_id`         |  string    |required, ref               | 
|`date`             |   date     |default Date.now            |