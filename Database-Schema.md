## users

| column name    	| data type    	| details               	|
|----------------	|--------------	|-----------------------	|
| id             	| integer      	| not null, primary key 	|
| username       	| varchar(50)  	| not null, unique      	|
| hashedPassword 	| binary string | not null              	|
| firstName      	| varchar(50)  	| not null                      	|
| lastName       	| varchar(50)  	| not null                      	|
| email          	| varchar(255) 	| not null, unique      	|
| created_at     	| datetime     	| not null              	|
| updated_at     	| datetime     	| not null              	|


## posts

| column name 	| data type    	| details               	|
|-------------	|--------------	|-----------------------	|
| id          	| integer      	| not null, primary key 	|
| user_id     	| integer      	| not null, foreign key 	|
| path     	| varchar(255)  | not null          	        |
| title       	| varchar(150) 	| not null              	|
| description 	| text         	|                       	|
| created_at  	| datetime     	| not null              	|
| updated_at  	| datetime     	| not null              	|

* user_id references users table


## followers

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null, foreign key 	|
| follower_id 	| integer   	| not null, foreign key 	|

* user_id references users table
* follower_id references users table (another user in the same table)

## comments

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| post_id     	| integer   	| not null, foreign key 	|
| user_id     	| integer   	| not null, foreign key 	|
| comment     	| text      	| not null              	|
| created_at  	| datetime  	| not null              	|
| updated_at  	| datetime  	| not null              	|

* post_id references posts table
* user_id references users table

## likes

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null, foreign key 	|
| post_id     	| integer   	| not null, foreign key 	|

* user_id references users table
* post_id references posts table