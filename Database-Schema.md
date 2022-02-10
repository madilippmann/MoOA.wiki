## users

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| post_id     	| integer   	| not null, foreign key 	|
| user_id     	| integer   	| not null, foreign key 	|
| comment     	| text      	| not null              	|
| created_at  	| datetime  	| not null              	|
| updated_at  	| datetime  	| not null              	|


## posts

| column name 	| data type    	| details               	|
|-------------	|--------------	|-----------------------	|
| id          	| integer      	| not null, primary key 	|
| user_id     	| integer      	| not null, foreign key 	|
| content     	| blob         	| not null              	|
| title       	| varchar(150) 	| not null              	|
| description 	| text         	|                       	|
| created_at  	| datetime     	| not null              	|
| updated_at  	| datetime     	| not null              	|


## followers

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null, foreign key 	|
| follower_id 	| integer   	| not null, foreign key 	|


## comments

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| post_id     	| integer   	| not null, foreign key 	|
| user_id     	| integer   	| not null, foreign key 	|
| comment     	| text      	| not null              	|
| created_at  	| datetime  	| not null              	|
| updated_at  	| datetime  	| not null              	|


## likes

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null, foreign key 	|
| post_id     	| integer   	| not null, foreign key 	|