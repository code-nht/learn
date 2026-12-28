# File - Path Traversal

##### Level 1

Reconnaissance&#x20;

<figure><img src=".gitbook/assets/image (63).png" alt=""><figcaption></figcaption></figure>

* loadimage.php has value $file\_name connect directly to `/var/www/html/images/` and it only check the file\_path exist to readfile. So i can spoofing the file path to read `passwd` . In this level i use `../`  to back to parent directory, in this has `/var/www/html/images/` so i need  back 4 time.
* I saw that filename take value from url so i need modify it

<figure><img src=".gitbook/assets/image (64).png" alt="" width="563"><figcaption></figcaption></figure>

* The payload

<figure><img src=".gitbook/assets/image (65).png" alt="" width="563"><figcaption></figcaption></figure>

* And we can get FLAG in proxy

<figure><img src=".gitbook/assets/image (66).png" alt=""><figcaption></figcaption></figure>

FLAG: CBJS{read\_file\_with\_path\_traversal\_7b3ae



##### Level 2

Reconnaissance

loadimages.php

<figure><img src=".gitbook/assets/image (67).png" alt=""><figcaption></figcaption></figure>

* This file not connect directly to `/var/www/html/images/` it only check file exist.

Browser when click view to make get request

<figure><img src=".gitbook/assets/image (68).png" alt=""><figcaption></figcaption></figure>

* It give a relative path for server to check. So i explore that when give a relative path It will start from the current directory containing the file `loadImage.php` (for example, `/var/www/html/`) and automatically append the rest to form: `/var/www/html/images/bomb.png`&#x20;
* But when give a absolute path it won't care the current directory, it absoluted go directly from the root directory and find the file. So i try edit file name to

<figure><img src=".gitbook/assets/image (70).png" alt=""><figcaption></figcaption></figure>

* It successfull bypass.

FLAG: CBJS{read\_file\_with\_absolute\_path\_ae7e7502}



##### Level 3

Reconnaissance

index.php

<figure><img src=".gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

* When see the php code i see the vulner in `$album = $dir . "/" . strtolower($_POST['album']);` because i see that if album or filename contain ../ it can back to parent directory and execute code.

I try ../test to name of album to back 1 time and can create new file. Then i try<img src=".gitbook/assets/image (72).png" alt="" data-size="line">

and web response all content of root directory

<figure><img src=".gitbook/assets/image (73).png" alt=""><figcaption></figcaption></figure>

FLAG : CBJS{file\_write\_lead\_to\_RCE\_so\_simple\_f6c53a15}



##### Level 4

Reconnaissance

apache config file

<figure><img src=".gitbook/assets/image (74).png" alt=""><figcaption></figcaption></figure>

* I can see file php cann't execute to run malicious.&#x20;

Register&#x20;

<figure><img src=".gitbook/assets/image (75).png" alt=""><figcaption></figcaption></figure>

* Prevent use ../../ for name to bypass

Profile

<figure><img src=".gitbook/assets/image (76).png" alt=""><figcaption></figcaption></figure>

* Change all file upload to avatar.jpg.

Game

<figure><img src=".gitbook/assets/image (77).png" alt=""><figcaption></figcaption></figure>

* Default game value = fatty-bird

<figure><img src=".gitbook/assets/image (78).png" alt=""><figcaption></figcaption></figure>

* Then open view directory and take the file game.

<figure><img src=".gitbook/assets/image (79).png" alt=""><figcaption></figcaption></figure>

* But the game value can change in url so that it appear a vulnerability when change the value to&#x20;

<figure><img src=".gitbook/assets/image (80).png" alt=""><figcaption></figcaption></figure>

* With avatar.jpg is a php file to read all file of root directory.
* It can execute php code  cuz it is request from /var/www/html/game.php. Inside game.php, PHP executes the command:

&#x20;`include './views/../upload/dd/avatar.jpg';`

* At this point, PHP automatically reads the file avatar.jpg and executes the code.

<figure><img src=".gitbook/assets/image (81).png" alt=""><figcaption></figcaption></figure>

* Similar to reading a secret file

<figure><img src=".gitbook/assets/image (82).png" alt=""><figcaption></figcaption></figure>

FLAG: CBJS{LFI+FileUpload=Bomb\_df151c3e}



##### Level 5

Reconnaissance

Docker file

<figure><img src=".gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

* Allow user www-data  read write and execute file access.log&#x20;

index.php

<figure><img src=".gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

* Also add game value to /view/ with no check ../ so it have vulner.
* I can read file passwd but it not neccesary in this level by change url to game=../../../../etc/passwd
* I also read the log file to understand the structure. I try change user-agent to write php code to log file. Then i user include() function in game to run this and response all file in root and content of secret file.

Use game=  to force  PHP interpreter is required to scan the entire `access.log` file from beginning to end to locate the opening and closing `<?php ... ?>` tags.

<figure><img src=".gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

Find secret file name

<figure><img src=".gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

Read file secret

<figure><img src=".gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

FLAG: CBJS{Wh3n\_LFI\_M3et\_L0g\_3bc9bb7e}



##### Level 6:&#x20;

Reconnaissance

Docker file

<figure><img src=".gitbook/assets/image (83).png" alt="" width="563"><figcaption></figcaption></figure>

Index.php

<figure><img src=".gitbook/assets/image (84).png" alt="" width="563"><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (85).png" alt="" width="563"><figcaption></figcaption></figure>

* It has function to unzip file zip and connect direct to `/var/www/html/upload/' . bin2hex(random_bytes(16)`&#x20;
* So we can edit entry name of zip file with python code in window

<figure><img src=".gitbook/assets/image (86).png" alt="" width="546"><figcaption></figcaption></figure>

* Then upload the server will unzip and run php code because the php file is now write in var/www/html.
* After upload we can get the file secret  name, and again step we can get content of secret file and get flag
*

    <figure><img src=".gitbook/assets/image (87).png" alt=""><figcaption></figcaption></figure>

FLAG: CBJS{extraction\_is\_very\_dangerous\_6a249f90}
