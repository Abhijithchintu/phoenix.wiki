sample code that has auth_interceptor middleware, this will ensure that the token passed is valid.
```js  
  const auth_interceptor = require("../middleware/internal").auth_interceptor;
    router.get('/getRelationBetween', auth_interceptor,
        async (req, res) => {
        // res.send(Relation.get_relation_between(req));
            console.log(req.internal_client_id);
        res.send({"status": "success!"});
    })
```

This is a s2s call that passes token.
```js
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