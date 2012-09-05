Welcome to the put.io API v2 Wrapper wiki!
==========================================
This is a lightweight PHP wrapper for [put.io's OAuth API](https://api.put.io/v2/docs/) (version 2). It supports all features that their API provides, and it's very easy to use.

If there's something you don't like, something that doesn't work, or something you simply think that can be improved, [send me a pull request](https://github.com/nicoSWD/put.io-api-v2/pull/new/master)!

**Here are some examples:**

Create a new instance:
```php
require 'PutIO/Autoloader.php';
$putio = new PutIO\API($accessToken);
// Or:
$putio = new PutIO\API();
$putio->oauth->setOAuthToken($accessToken);
```

From now on, this is all it takes to get a list of your available files.
```php
$files = $putio->files->listall();

print_r($files);
```

And this is as easy as downloading a file gets.
```php
$fileID = 1234;
$saveAs = 'downloads/my-file.jpg';

$putio->files->download($fileID, $saveAs);
```

Uploading a file to your account is equally easy.
```php
$file = 'path/to/my/File.jpg';
$putio->files->upload($file);
```

Take a look at the [pages](https://github.com/nicoSWD/put.io-api-v2/wiki/_pages) for more code examples.