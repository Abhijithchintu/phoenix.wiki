# User Journey Backend

```
any user
    >> Welcome Screen - login or register
new user
    >> auth/register >> auth/login >> Homepage
registered user
    >> auth/login >> Homepage

Login
    auth/login - will return token (in response body) that can be passed to any service in header or body
Verify Token
    auth/token/verify - can be used to check the validity of token
Refresh Token
    auth/token/refresh - can be used to get a new toke using refresh token
Logout - Invalidate Token
    auth/token/invalidate - both token and refresh token should be passed. and both will be deactivated

Homepage
    > chat/friends - paginated - will return list of users(with uids) + last message from them (can be used to render sidebar)
        {
            chat >> mysql > table: relations {id, uid, friends, block}
                  >> people > /getAllRelation?uid={:uid} GET
            chat content >> mongodb > { id, sender_id, message, timeStamp} >> query: get page_size rows, group by friend_id limit 1, limit 10;
            mysql table > user > {uid, username, first_name, last_name} 
                >> oauth/profiles/basic POST
                    {
                        profilesList: [123, 235, ...uids]
                    }
        }
    > people/myProfile - returns details of the logged in user
        >> table > user > {.. user details} 
            >> oauth/profiles/all-details
    >> chat with a user
        > chat - socket - TBD
        > chat/friend/{:uid} - paginated - will return chats ordered by created_at desc
            >> mongodb query
        > people/profile/{uid} - detials of passed uid
            >> add/remove friend or block user
            /people/action
            dependency: oauth/all-details
    
    >> search users / friends
        > chat/chats/search?query={:query}
            dependency: oauth/profiles/basic
            + mongodb query (limitation for last 20 days)
        > people/friends/search?username={:query}
            dependency: oauth/all-details
        > people/people/search?username={:query}&exclude_friends=true
            dependency: oauth/all-details

Authorization
    fe_interceptor
    Oauth >> /token/verfiy >> cache in redis

Microservices Authorization
    const auth_interceptor = require("../middleware/internal").auth_interceptor;
    router.get('/getRelationBetween', auth_interceptor,
        async (req, res) => {
        // res.send(Relation.get_relation_between(req));
            console.log(req.internal_client_id);
        res.send({"status": "success!"});
    })

    router.get('/friends', async (req, res) => {
    const internal = require("../middleware/internal");
    const token = internal.generate_internal_client_token();
    const response = await fetch("http://localhost:3003/getRelationBetween", {
        method: "GET",
        headers: {
        "Content-Type": "application/json",
        'jwt-token': token,
        }
    });
    const jsonData = await response.json();
    console.log(jsonData);
    res.send(jsonData);

    })
```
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