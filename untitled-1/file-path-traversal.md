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

<figure><img src=".gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

* When see the php code i see the vulner in `$album = $dir . "/" . strtolower($_POST['album']);` because i see that if album or filename contain ../ it can back to parent directory and execute code.

I try ../test to name of album to back 1 time and can create new file. Then i try<img src=".gitbook/assets/image (72).png" alt="" data-size="line">

and web response all content of root directory

<figure><img src=".gitbook/assets/image (73).png" alt=""><figcaption></figcaption></figure>

FLAG : CBJS{file\_write\_lead\_to\_RCE\_so\_simple\_f6c53a15}

