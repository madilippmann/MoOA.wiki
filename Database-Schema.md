## Users

| column name    	| data type    	| details               	|
|----------------	|--------------	|-----------------------	|
| id             	| integer      	| not null, primary key 	|
| username       	| varchar(50)  	| not null, unique      	|
| hashedPassword 	| varchar(50)  	| not null              	|
| firstName      	| varchar(50)  	|                       	|
| lastName       	| varchar(50)  	|                       	|
| email          	| varchar(255) 	| not null, unique      	|


## Posts

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null, foreign key 	|
| content     	| blob      	| not null              	|
| title       	| varchar(150) 	| not null              	|
| description 	| text      	|                       	|


## Followers

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null, foreign key 	|
| follower_id 	| integer   	| not null, foreign key 	|


## Comments

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| post_id     	| integer   	| not null, foreign key 	|
| user_id     	| integer   	| not null, foreign key 	|
| comment     	| text      	| not null              	|


## Likes

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null, foreign key 	|
| post_id     	| integer   	| not null, foreign key 	|