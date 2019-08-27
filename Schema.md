## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`email`           | string    | not null, indexed, unique
`booking_id`      | integer   |  
`review_id`       | integer   |


## `spots`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`location  `      | string    | not null, 
`name      `      | string    | not null, indexed, unique
`max_capacity`    | integer   | not null
`daily_cost   `   | integer   | not null
`check_in_time`   | datetime  | not null
`check_out_time`  | datetime  | not null 
`availability`    | boolean   | not null


## `bookings`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`spot_id   `      | integer   | not null, indexed, foreign key
`user_id     `    | integer   | not null, indexed, foreign key
`total_cost   `   | integer   | not null
`check_in_time`   | datetime  | not null
`check_out_time`  | datetime  | not null 
`guest_number`    | integer   | not null


## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`body   `         | text      | not null
`user_id     `    | integer   | not null, indexed, foreign key
`spot_id   `      | integer   | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null 