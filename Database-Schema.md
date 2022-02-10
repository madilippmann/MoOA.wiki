[users](https://github.com/appacademy-starters/express-project-planning-example/wiki/Database-Schema#users)

| column name    	| data type    	| details               	|
|----------------	|--------------	|-----------------------	|
| id             	| integer      	| not null, primary key 	|
| username       	| varchar(50)  	| not null, unique      	|
| hashedPassword 	| varchar(50)  	| not null              	|
| firstName      	| varchar(50)  	|                       	|
| lastName       	| varchar(50)  	|                       	|
| email          	| varchar(255) 	| not null, unique      	|


## posts

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null, foreign key 	|
| content     	| blob      	| not null              	|
| title       	| varchar(150) 	| not null              	|
| description 	| text      	|                       	|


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


## likes

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null, foreign key 	|
| post_id     	| integer   	| not null, foreign key 	|