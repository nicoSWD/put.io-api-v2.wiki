**Get a list of all current transfers**
<pre>
$transfers = $putio->transfers->listall();
print_r($transfers);
</pre>

<pre>
Array
(
    [0] => Array
        (
            [uploaded] => 0
            [estimated_time] => -1
            [peers_getting_from_us] => 0
            [extract] => 
            [current_ratio] => 
            [size] => 2523
            [up_speed] => 0
            [id] => 3100903
            [source] => http://example.com/file.ext
            [subscription_id] => 
            [status_message] => Completed
            [status] => COMPLETED
            [down_speed] => 0
            [peers_connected] => 0
            [downloaded] => 0
            [file_id] => 123456789
            [peers_sending_to_us] => 0
            [percent_done] => 100
            [tracker_message] => 
            [name] => File name
            [created_at] => 2012-09-03T11:12:03
            [error_message] => 
            [save_parent_id] => 0
            [callback_url] => 
        )

    [1] => Array
        (
            [uploaded] => 0
            [estimated_time] => 
            [peers_getting_from_us] => 0
            [extract] => 
            [current_ratio] => 
            [size] => 40162
            [up_speed] => 0
            [id] => 3102352
            [source] => http://example.com/file.ext
            [subscription_id] => 
            [status_message] => Completed
            [status] => COMPLETED
            [down_speed] => 0
            [peers_connected] => 0
            [downloaded] => 0
            [file_id] => 123456789
            [peers_sending_to_us] => 0
            [percent_done] => 100
            [tracker_message] => 
            [name] => My file
            [created_at] => 2012-09-03T16:53:00
            [error_message] => 
            [save_parent_id] => 0
            [callback_url] => 
        )
)
</pre>

**Add a new transfer (file or torrent)**
<pre>
$url = 'http://example.com/file.rar';
$folderID = 0; // Root
$extract = true; // (Optional) Extract compressed file when done
$callbackUrl = 'http://example.com/downloadFinished.php'; // (Optional) put.io will post the meta data of the file once the download finished.

$response = $putio->transfers->add($url, $folderID, $extract, $callbackUrl);
print_r($response);
</pre>

<pre>
Array
(
    [uploaded] => 0
    [estimated_time] => 
    [peers_getting_from_us] => 0
    [extract] => 
    [current_ratio] => 0
    [size] => 
    [up_speed] => 0
    [id] => 63
    [source] => http://torrent.site.com/legal_video.torrent
    [subscription_id] => 
    [status_message] => In queue
    [status] => IN_QUEUE
    [down_speed] => 0
    [peers_connected] => 0
    [downloaded] => 0
    [file_id] => 
    [peers_sending_to_us] => 0
    [percent_done] => 0
    [tracker_message] => 
    [name] => Another video
    [created_at] => 2012-03-23T05:56:30
    [error_message] => 
    [save_parent_id] => 46
)
</pre>

**Get information about a transfer**
<pre>
$transferID = 1234;
$info = $putio->transfers->info($transferID);
print_r($info);
</pre>

<pre>
Array
(
    [uploaded] => 0
    [estimated_time] => 
    [peers_getting_from_us] => 0
    [extract] => 
    [current_ratio] => 0
    [size] => 5770612938
    [up_speed] => 0
    [id] => 2291767
    [source] => http://torrent.site.com/legal_video.torrent
    [subscription_id] => 
    [status_message] => Completed
    [status] => COMPLETED
    [down_speed] => 0
    [peers_connected] => 0
    [downloaded] => 0
    [file_id] => 29957856
    [peers_sending_to_us] => 0
    [percent_done] => 100
    [tracker_message] => 
    [name] => Cat video
    [created_at] => 2012-03-27T17:46:22
    [error_message] => 
    [save_parent_id] => 0
)
</pre>

**Cancel a transfer**
<pre>
$transferID = 1234;
$response = $putio->transfers->cancel($transferID);
// Or cancel multiple:
$transferIDs = array(1234, 5678, 9012);
$response = $putio->transfers->cancel($transferIDs);
</pre>

<pre>
bool(true)
</pre>

And finally, learn how to get information [about your account](https://github.com/nicoSWD/put.io-api-v2/wiki/05:-Manage-Account).