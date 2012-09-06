**Retrieve your account information**
<pre>
$info = $putio->account->info();
print_r($info);
</pre>

<pre>
Array
(
    [username] => nic0
    [mail] => me@mail.com
    [disk] => Array
    (
        [avail] => 20849243836
        [used] => 32837847364
        [size] => 53687091200
    )
)
</pre>

**Retrieve your account settings**
<pre>
$settings = $putio->account->settings();
print_r($settings);
</pre>

<pre>
Array
(
    [default_download_folder] => 0
    [is_invisible] => 
    [hide_items_shared] => 1
    [extraction_default] => 
)
</pre>