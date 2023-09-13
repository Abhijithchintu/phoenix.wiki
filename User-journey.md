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