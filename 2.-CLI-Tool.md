###### Creating a User
```
./iron -t [supertoken] create user [email]
./iron -t superToken123 create user new_user@example.com
=> User Created Successfully: UserId:  53234d9302e4142c15000001 User Email new_user@example.com User Tokens: [N3g5CnDNd5hdD4HJwBi1]
```

###### Creating a Project
```
./iron -t [UserToken] create project [project name]
./iron -t N3g5CnDNd5hdD4HJwBi1 create project my_queue_project
=> Project Created Successfully: ProjectId: 53234e0002e4142c15000003 Project Name: my_queue_project
```

There are also other utilities in case you forgot your token:

##### Get a user via email
```
./iron -t [supertoken] get user [email]
./iron -t superToken123 get user new_user@example.com
=> User retrieved Successfully: UserId:  53234d9302e4142c15000001 User Email new_user@example.com User Tokens: [N3g5CnDNd5hdD4HJwBi1]
```
