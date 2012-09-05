As always, initiate <code>PutIO\API()</code> with the user's access token:
<pre>
$accessToken = 'A000000Z'; 
$putio = new PutIO\API($accessToken);
</pre>

**To get a list of files, you do this:**
<pre>
$parentID = 0; // Optional parent ID
$files = $putio->files->listall($parentID);
print_r($files);
</pre>

<pre>
Array
(
    [files] => Array
        (
            [0] => Array
                (
                    [is_shared] => 
                    [name] => Shared
                    [screenshot] => 
                    [created_at] => 2012-08-31T21:37:54
                    [parent_id] => 0
                    [is_mp4_available] => 
                    [content_type] => application/x-directory
                    [icon] => https://put.io/images/file_types/folder.png
                    [id] => 123456789
                    [size] => 0
                )

            [1] => Array
                (
                    [is_shared] => 
                    [name] => File Name
                    [screenshot] => 
                    [created_at] => 2012-08-28T10:57:13
                    [parent_id] => 0
                    [is_mp4_available] => 
                    [content_type] => application/x-directory
                    [icon] => https://put.io/images/file_types/folder.png
                    [id] => 123456789
                    [size] => 81958547
                )

        )

    [status] => OK
    [parent] => Array
        (
            [is_shared] => 
            [name] => Your Files
            [screenshot] => 
            [created_at] => 2012-08-22T09:22:38
            [parent_id] => 
            [is_mp4_available] => 
            [content_type] => application/x-directory
            [icon] => https://put.io/images/file_types/folder.png
            [id] => 0
            [size] => 871373109
        )

)
</pre>

**Download a file from your account:**
<pre>
$fileID = 1234;
$saveAs = 'my-file.mp3';

$response = $putio->files->download($fileID, $saveAs);
var_dump($response);
</pre>

<pre>
int(1)
</pre>


**Download the MP4 version of a file from your account:**
<pre>
$fileID = 1234;
$saveAs = 'my-file.mp4';

$response = $putio->files->downloadMP4($fileID, $saveAs);
var_dump($response);
</pre>

<pre>
int(1)
</pre>

**Upload a file to your account:**
<pre>
$file = 'file.jpg';
$folderID = 0; // Optional target folder ID
$response = $putio->files->upload($file, $folderID);

print_r($response);
</pre>

<pre>
Array
(
    [status] => OK
    [file] => Array
        (
            [is_shared] => 
            [name] => xxxxx.jpg
            [screenshot] => https://put.io/screenshots/xxxxxx.jpg
            [created_at] => 2012-09-01T10:42:04
            [parent_id] => 0
            [is_mp4_available] => 
            [content_type] => image/jpeg
            [icon] => https://put.io/thumbnails/xxxxxxx.jpg
            [id] => 123456789
            [size] => 83909
        )

)
</pre>

**Search for files in your account:**
<pre>
$query = 'my term';
$page = 1; // Optional page number
$files = $putio->files->search($query, $page);
print_r($files);
</pre>

<pre>
Array
(
    [files] => Array
        (
            [0] => Array
                (
                    [name] => My File 1.mp3
                    [screenshot] => 
                    [created_at] => 2012-08-31T20:28:58
                    [parent_id] => 40894510
                    [content_type] => audio/mpeg
                    [owner] => nic0
                    [icon] => https://put.io/images/file_types/audio.png
                    [id] => 123456789
                    [size] => 8304640
                )

            [1] => Array
                (
                    [name] => My File 2.mp3
                    [screenshot] => 
                    [created_at] => 2012-08-31T20:28:57
                    [parent_id] => 40894489
                    [content_type] => audio/mpeg
                    [owner] => nic0
                    [icon] => https://put.io/images/file_types/audio.png
                    [id] => 123456789
                    [size] => 8793168
                )

        )

    [status] => OK
    [next] => http://api.put.io/v2/files/search/my term/page/2
)
</pre>

**Create a new folder:**
<pre>
$folderName = 'My dir';
$response = $putio->files->makeDir($folderName);
print_r($response);
</pre>

<pre>
Array
(
    [status] => OK
    [file] => Array
        (
            [is_shared] => 
            [name] => Test
            [screenshot] => 
            [created_at] => 2012-09-01T10:48:49
            [parent_id] => 0
            [is_mp4_available] => 
            [content_type] => application/x-directory
            [icon] => https://put.io/images/file_types/folder.png
            [id] => 123456789
            [size] => 0
        )

)
</pre>

**Get information about a file or folder**
<pre>
$fileID = 1234;
$response = $putio->files->info($fileID);

print_r($response);
</pre>

<pre>
Array
(
    [status] => OK
    [file] => Array
        (
            [is_shared] => 
            [name] => 01.Papel secante.mp3
            [screenshot] => 
            [created_at] => 2012-08-31T20:28:58
            [parent_id] => 40894526
            [is_mp4_available] => 
            [content_type] => audio/mpeg
            [icon] => https://put.io/images/file_types/audio.png
            [id] => 40894527
            [size] => 7135232
        )

)
</pre>

**Delete file from your account:**
<pre>
$fileID = 123456789;
$response = $putio->files->delete($fileID);
var_dump($response);

// Or delete multiple files at once:
$fileIDs = array(123, 456, 789);
$response = $putio->files->delete($fileIDs);
</pre>

<pre>
bool(true)
</pre>

**Rename a file:**
<pre>
$fileID = 123456789;
$newName = 'New name.jpg';
$response = $putio->files->rename($fileID, $newName);
var_dump($response);
</pre>

<pre>
bool(true)
</pre>

**Move one or more files to another folder:**
<pre>
$fileID = 123456789;
$folderID = 0; // 0 = root dir
$response = $putio->files->move($fileID, $folderID);
var_dump($response);

// Or delete multiple files at once:
$fileIDs = array(123, 456, 789);
$response = $putio->files->move($fileIDs, $folderID);
</pre>

<pre>
bool(true)
</pre>

**Convert a video file to MP4**

NOTE: The file will be added to the queue, and it may take a few minutes to be done.
<pre>
$fileID = 123456789;
$response = $putio->files->convertToMP4($fileID);
var_dump($response);
</pre>

<pre>
bool(true)
</pre>

**Get the status of a file in the conversation queue**
<pre>
$fileID = 123456789;
$response = $putio->files->getMP4Status($fileID);
print_r($response);
</pre>

<pre>
Array
(
    [status] => OK
    [mp4] => Array
        (
            [status] => IN_QUEUE
        )

)
</pre>

Head over to the [Friends manager](https://github.com/nicoSWD/put.io-api-v2/wiki/03:-Manage-Friends).