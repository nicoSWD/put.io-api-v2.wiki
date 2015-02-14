Grab the user's access token from the database or wherever else you stored it.
``` php
<?php

$accessToken = 'A000000Z'; 
$putio = new PutIO\API($accessToken);
```

**Get a list of current friends:**
``` php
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
``` php
$pendingRequests = $putio->friends->pendingRequests();
print_r($pendingRequests);
```

<pre>
Array
(
)
</pre>

**Send a friend request to someone:**
``` php
$userName = 'nic0';
$response = $putio->friends->sendRequest($userName);
var_dump($pendingRequests);
```

<pre>
bool(true)
</pre>

**Or deny someone's request:**
``` php
$userName = 'nic0';
$response = $putio->friends->denyRequest($userName);
var_dump($response);
```

<pre>
bool(true)
</pre>

Now learn how to [manage Transfers](https://github.com/nicoSWD/put.io-api-v2/wiki/04:-Manage-Transfers).