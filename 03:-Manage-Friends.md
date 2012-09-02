Grab the user's access token from the database or wherever else you stored it.
<pre>
$accessToken = 'A000000Z'; 
$putio = new PutIO\API($accessToken);
</pre>

**Get a list of current friends:**
<pre>
$friends = $putio->friends->listall();
print_r($friends);
</pre>

<pre>
Array
(
    [status] => OK
    [friends] => Array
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

)
</pre>

**Or a list of pending requests:**
<pre>
$pendingRequests = $putio->friends->pendingRequests();
print_r($pendingRequests);
</pre>

<pre>
Array
(
    [status] => OK
    [friends] => Array
        (
        )

)
</pre>

**Send a friend request to someone:**
<pre>
$userName = 'nic0';
$response = $putio->friends->sendRequest($userName);
var_dump($pendingRequests);
</pre>

<pre>
bool(true)
</pre>

**Or deny someone's request:**
<pre>
$userName = 'nic0';
$response = $putio->friends->denyRequest($userName);
var_dump($response);
</pre>

<pre>
bool(true)
</pre>


**NOTE**: Accepting friends is not supported by put.io, I suppose they did that on purpose.

Now learn how to [manage Transfers](https://github.com/nicoSWD/put.io-API-v2-Wrapper/wiki/04:-Manage-Transfers).