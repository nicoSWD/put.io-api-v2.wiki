Grab the user's access token from the database or wherever else you stored it.
```
$accessToken = 'A000000Z'; 
$putio = new PutIO\API($accessToken);
```

**Get a list of current friends:**
```
$friends = $putio->friends->listall();
print_r($friends);
```

<pre>
Array
(
    [0] => Array
    (
        [avatar_url] => https://secure.gravatar.com/avatar/xxxx.jpg?s=50
        [name] => Friend 1
    )

    [1] => Array
    (
        [avatar_url] => https://secure.gravatar.com/avatar/xxxx.jpg?s=50
        [name] => Friend 2
    )

    [2] => Array
    (
        [avatar_url] => https://secure.gravatar.com/avatar/xxxx.jpg?s=50
        [name] => Friend 3
    )
)
</pre>

**Or a list of pending requests:**
```
$pendingRequests = $putio->friends->pendingRequests();
print_r($pendingRequests);
```

<pre>
Array
(
)
</pre>

**Send a friend request to someone:**
```
$userName = 'nic0';
$response = $putio->friends->sendRequest($userName);
var_dump($pendingRequests);
```

<pre>
bool(true)
</pre>

**Or deny someone's request:**
```
$userName = 'nic0';
$response = $putio->friends->denyRequest($userName);
var_dump($response);
```

<pre>
bool(true)
</pre>


**NOTE**: Accepting friends is not supported by put.io, I suppose they did that on purpose.

Now learn how to [manage Transfers](https://github.com/nicoSWD/put.io-api-v2/wiki/04:-Manage-Transfers).