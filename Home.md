
# BE API and Data Dependency


# APIs
## Register
http://localhost:3001/register POST
req. body:
```json
{
  "user_name": "username",
  "mobile": "1234567890",
  "password" : "P@assword1",
  "name": "namey",
  "gender": 0,
  "dob": "2020-10-10"
}
```
After registration redirect to loging page

## Login
http://localhost:3001/login POST
req body:
```json
{
	"mobile": "4040449021",
	"password": "P@assword1"
}
```
resp body:
```json
{
	"access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI4IiwiaWF0IjoxNjk0MzQ4ODg5LCJleHAiOjE2OTQzNDk0ODl9.g6kO2B2Y0uRkU0mMz2aFqtiqE32lyU0OpC-2n5TbjBQ",
	"token_type": "phoenix-oauth-1.0",
	"expires_in": 600,
	"refresh_token": "4d14113f8ff601f2ab5646f3647b1ff7693f6e9f8caf0312e9b6fadb26276ffa7f47d4727152a71109f20de225e447e4efad77876a3e0537289768f280be2981"
}
```

## oauth/profiles/basic POST INT
req body:
```json
{
	"user_ids": [
        1, 2, 3, /*..*/
    ]
}
```
resp body:
```json
{
	"profiles": [
        {
            "uid": 12,
            "user_name": "",
            "first_name": "",
            "last_name": "",
            "mobile": "",
            "email": ""
        }
        /*..*/
    ]
}
```
## people/getAllRelation?uid={:uid} GET INT
req body:
```json
{
	"oauth_user_ids": [
        1, 2, 3, /*..*/
    ]
}
```
resp body:
```json
{
    "friends": [1, 3, /*..*/],
    "blocked": [2, 5, /*..*/],
    "no_relation": [6, 8, /*..*/]
}
```
## oauth/profiles/all-details POST INT
req body:
```json
{
	"user_ids": [
        1, 2, 3, /*..*/
    ]
}
```
resp body:
```json
{
	"profiles": [
        {
            "uid": 12,
            "user_name": "",
            "first_name": "",
            "last_name": "",
            "mobile": "",
            "email": "",
            "about": "",
            /*..*/
        }
        /*..*/
    ]
}
```

## oauth/token/verfiy POST INT/EXT
req body:
```json
{
	"token": "<token>"
}
```
resp body:
```json
{
	"valid": true
}
```
## chat/friends GET EXT
## people/myProfile GET EXT
## chat/friend/{:uid} GET EXT
## people/profile/{uid} GET EXT
## people/action POST EXT
## chat/chats/search?query={:query} GET EXT
## people/friends/search?username={:query} GET EXT
## people/people/search?username={:query}&exclude_friends=true GET EXT