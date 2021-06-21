## Users
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|user_name| varchar(50)| not null, unique |
| email| varchar(50)|not null, unique|
| hashed password| varchar(50)|not null|
|created_at | datetime| not null|
|updated_at | datetime| not null|

<br>
<br>

## Docks
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|dock_name| varchar(50)| not null |
| address| text |not null|
| city| varchar(50)|not null|
| state| varchar(50)|not null|
| price|decimal(10,2)|not null|
| lat|integer|not null|
| lng|integer|not null|
| user_id|integer| fk, not null|
|created_at | datetime| not null|
|updated_at | datetime| not null|

* user_id references users table
<br>
<br>


## Reviews
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
| rating|integer|not null|
| review| text ||
| user_id|integer| fk, not null|
| dock_id|integer| fk, not null|
| price|decimal(10,2)|not null|
|created_at | datetime| not null|
|updated_at | datetime| not null|

* user_id references users table
* dock_id references docks table
<br>
<br>


## Reservations
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
| start_date|datetime|not null|
| end_date| datetime |not null|
| user_id|integer| fk, not null|
| dock_id|integer| fk, not null|
| price|decimal(10,2)|not null|
|created_at | datetime| not null|
|updated_at | datetime| not null|

* user_id references users table
* dock_id references docks table
<br>
<br>

## images
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
| dock_id|integer| fk, not null|
| url|varchar|not null|
|created_at | datetime| not null|
|updated_at | datetime| not null|
* dock_id references docks table
<br>
<br>




