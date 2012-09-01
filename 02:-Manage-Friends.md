Grab the user's access token from the database or wherever else you stored it.
<pre>
$accessToken = 'A000000Z'; 
$putio = new PutIO($accessToken);
</pre>

Get a list of current friends:
<pre>
$friends = $putio->friends->listall();
print_r($friends);
</pre>

Or a list of pending requests:
<pre>
$pendingRequests = $putio->friends->pendingRequests();
print_r($pendingRequests);
</pre>

Send a friend request to someone:
<pre>
$response = $putio->friends->sendRequest('nic0');
print_r($pendingRequests);
</pre>

Or deny someone's request:
<pre>
$response = $putio->friends->denyRequest('nic0');
print_r($pendingRequests);
</pre>

**NOTE**: Accepting friends is not supported by put.io, I suppose they did that on purpose.