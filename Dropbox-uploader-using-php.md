Create a Dropbox app from here Dropbox-app .You will get the key and secret needed for the app.



Install composer 

[root@localhost ~/dropbox-uploader]# php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

[root@localhost ~/dropbox-uploader]# ls
composer-setup.php

[root@localhost ~/dropbox-uploader]# php -r "if (hash_file('SHA384', 'composer-setup.php') === 'e115a8dc7871f15d853148a7fbac7da27d6c0030b848d9b3dc09e2a0388afed865e6a3d6b3c0fad45c48e2b5fc1196ae') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
Installer verified

[root@localhost ~/dropbox-uploader]# php composer-setup.php 
All settings correct for using Composer
Downloading 1.2.1...

Composer successfully installed to: /root/dropbox-uploader/composer.phar
Use it: php composer.phar

[root@localhost ~/dropbox-uploader]# ls
composer-setup.php      composer.phar

[root@localhost ~/dropbox-uploader]# rm composer-setup.php 

Install php dropbox sdk

[root@localhost ~/dropbox-uploader]# cat > composer.json

{
"require": {
  "dropbox/dropbox-sdk": "1.1.*"
}
}


[root@localhost ~/dropbox-uploader]# ls
composer.phar   composer.json


Create file app-info.json using your key and secret that you got  when you created the Dropbox App.  

[root@localhost ~/dropbox-uploader]# vi app-info.json 

{
  "key": "yourkey",
  "secret": "yoursecret"
}


Get Access Token

[root@localhost ~/dropbox-uploader]# cat > get-auth.php

 

<?php
require_once "dropbox-sdk/Dropbox/autoload.php";
use \Dropbox as dbx;

$conf_file = "/root/dropbox-uploader/app-info.json";
$appInfo = dbx\AppInfo::loadFromJsonFile($conf_file);
$webAuth = new dbx\WebAuthNoRedirect($appInfo, "PHP-Example/1.0");
$authorizeUrl = $webAuth->start();

echo "1. Go to: " . $authorizeUrl . "\n";
echo "2. Click \"Allow\" (you might have to log in first).\n";
echo "3. Copy the authorization code.\n";
$authCode = \trim(\readline("Enter the authorization code here: "));


list($accessToken, $dropboxUserId) = $webAuth->finish($authCode);
print "Access Token: " . $accessToken . "\n";

?>

[root@localhost] ~/dropbox-uploader]# php get-auth.php
1. Go to: https://www.dropbox.com/1/oauth2/authorize?locale=&client_id=i91eidxnbn2pa3h&response_type=code
2. Click "Allow" (you might have to log in first).
3. Copy the authorization code.
Enter the authorization code here: enter-your-auth-code-here
Access Token: access-token-will-be-printed-here

Note down the access token printed .

Uploader script

Place this script in the dropbox-uploader directory

<?php 

require_once "vendor/dropbox/dropbox-sdk/lib/Dropbox/autoload.php";
use \Dropbox as dbx;

$accessToken="your-access-token-here";
$dropbox_path = "/";

if ( $argc < 2 ) {
    echo "Usage: $argv[0] path-to-file dropbox-upath" . "\n";
    echo "dropbox-upath defaults to root directory -> /" . "\n"; 
    exit(0);
}

if ( $argc == 3 )  {
    $dropbox_path = $argv[2];
    print "Dropbox directory ->  $dropbox_path \n";
}

$upfile = $argv[1];
$pattern = ' /^\//';

if ( ! preg_match($pattern,$upfile ))  {
    echo "Assuming $upfile is in current directory" . "\n";
    $upfile =  getcwd()   .   "/" . "$upfile";
    
}
$upfile_to_dropbox = explode( '/', $upfile);
$upfile_to_dropbox = end($upfile_to_dropbox);
if ( ! file_exists($upfile)) {
    echo "$upfile don't exists ?" . "\n";
    exit(1);
    
}

else {

    echo "upload file local path -> $upfile" . "\n";

    try {
        $fp = fopen($upfile, "rb+");
    }
    catch ( Exception $e ) {
        echo "can't open $upfile" . $e->getMessage() . "\n";
        exit(1);
    }

    $size = filesize($upfile);
    $dbxClient = new dbx\Client($accessToken, "PHP-Example/1.0");
    upload_to_dropbox($dbxClient,$size,$upfile_to_dropbox,$dropbox_path,$fp);

}


function upload_to_dropbox($client,$fsize,$upfile_to_dropbox,$dropbox_path,$fp)
{

    define('CHUNK_SIZE', 1024 * 10240);
    $dropbox_file = "";
    if ( ! preg_match ( "/\/$/",$dropbox_path  ))  {
    $dropbox_file = "$dropbox_path" . "/" .  "$upfile_to_dropbox";
    }
    else {
        $dropbox_file = "$dropbox_path" . "$upfile_to_dropbox";
    }
    echo "Uploading $upfile_to_dropbox  $fsize bytes  to ->" . "$dropbox_file" . "\n";
    if ( $fsize <   104857600 )  {
        try {
            $result = $client->uploadFile($dropbox_file, dbx\WriteMode::add(), $fp,$fsize);
        }

    catch ( Exception $e ) {
        echo "upload to Dropbox failed" . $e->getMessage() . "\n";
        exit(0);
    }
        print_r($result);
        fclose($fp);

    }

    else {
        echo "Filie size greater than 100MB -- Uploading in chunks" . "\n";
        echo "Uploading.......please wait"  . "\n";
        $result = $client->uploadFileChunked($dropbox_file,dbx\WriteMode::add(),$fp,$fsize,CHUNK_SIZE);
        print_r($result);
    }
        
}

?>

 

Example usage

$ php uploader.php files.tar.gz /backup

Dropbox directory -> /backup
Assuming files.tar.gz is in current directory
upload file local path -> /usr/home/bsd/dropbox-uploader/web-2016-10-19.tar.gz
Uploading files.tar.gz 70994237 bytes to ->/backup/files.tar.gz
Array
(
[read_only] =>
[revision] => 19
[bytes] => 70994237
[thumb_exists] =>
[rev] => 134f33e028
[modified] => Wed, 19 Oct 2016 17:41:31 +0000
[mime_type] => application/octet-stream
[size] => 67.7 MB
[path] => /backup/files.tar.gz
[is_dir] =>
[modifier] =>
[root] => dropbox
[id] => id:dfkdlfkAFA
[client_mtime] => Wed, 19 Oct 2014 17:41:30 +0000
[icon] => page_white_compressed
)


