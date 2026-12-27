# PHP Upload

##### Level 1

Reconnaissance&#x20;

Docker file

<figure><img src=".gitbook/assets/image (34).png" alt="" width="510"><figcaption></figcaption></figure>

This Dockerfile sets up a PHP 7.3 + Apache server, imports the source code, configures strict permissions (restricting the `www-data` user to read-only access for the source code, while allowing write access—with the sticky bit set—only to the `upload/` directory), and places a flag file at `/secret.txt`.

PHP file

<figure><img src=".gitbook/assets/image (35).png" alt="" width="563"><figcaption></figcaption></figure>

PHP code is stored directly within a web directory and is associated with an accessible path; this means an executable code file can be uploaded, and when a browser accesses that file, the web server will compile and execute the code. In this context, the language being processed is PHP, so creating a PHP file can be used to bypass restrictions.

<figure><img src=".gitbook/assets/image (36).png" alt="" width="563"><figcaption></figcaption></figure>

Process:\
First, create a PHP file that points back to the root directory '/'.

<figure><img src=".gitbook/assets/image (37).png" alt=""><figcaption></figcaption></figure>

Check the web and find all the documents.

<figure><img src=".gitbook/assets/image (38).png" alt=""><figcaption></figcaption></figure>

Find zcfd6uyzoth-secret.txt, so cat zcfd6uyzoth-secret.txt to find content

<figure><img src=".gitbook/assets/image (39).png" alt=""><figcaption></figcaption></figure>

Yah, i get flag

<figure><img src=".gitbook/assets/image (40).png" alt=""><figcaption></figcaption></figure>

FLAG: CBJS{why-php-run-what?\_4cb7a22d}



##### Level 2

Reconnaissance

Web

<figure><img src=".gitbook/assets/image (41).png" alt="" width="563"><figcaption></figcaption></figure>

It also upload file

PHP file

<figure><img src=".gitbook/assets/image (42).png" alt="" width="563"><figcaption></figcaption></figure>

It have more function than level 1 with check php file name but very easy to bypass, i rename file to `kk.gg.php` because it only check index 1 after split '.'.

Code in `kk.gg.php` also same with level 1

FLAG:CBJS{wr0nGlY\_ImplEm3nt\_a7548ba4}



##### Level 3

Reconnaissance

Web

<figure><img src=".gitbook/assets/image (44).png" alt="" width="563"><figcaption></figcaption></figure>

PHP&#x20;

<figure><img src=".gitbook/assets/image (43).png" alt="" width="563"><figcaption></figcaption></figure>

It prevent rename kk.gg.php but it also overlook other name file of php. I found that Dockerfile config default apache and i found `.phtml`  used for files containing PHP code mixed with HTML. So that i change file name to `kkk.phtml`  to bypass. Php code also like level 1.

FLAGL: CBJS{bl4ck\_list?\_9b47034f}



##### Level 4

Reconnaissance

apache config file&#x20;

<figure><img src=".gitbook/assets/image (45).png" alt="" width="546"><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (47).png" alt="" width="563"><figcaption></figcaption></figure>

* This config file show that directory root'/' is block all acesss and not allow override to default file AccessFileName .htaccess.

PHP code

<figure><img src=".gitbook/assets/image (48).png" alt="" width="563"><figcaption></figcaption></figure>

* Prevent end file php phtml,phar.

Docker file

<figure><img src=".gitbook/assets/image (49).png" alt="" width="377"><figcaption></figcaption></figure>

* Allow phar/p/tml handle with php code

Process:&#x20;

Leverage override to with to .htaccess to grant permission for other file run with php code.

<figure><img src=".gitbook/assets/image (50).png" alt="" width="373"><figcaption></figcaption></figure>

So create a file .htaccess add permission for .txt to support run with php code&#x20;

<figure><img src=".gitbook/assets/image (51).png" alt="" width="335"><figcaption></figcaption></figure>

Then upload file .txt with ls and cat to read content in secret.txt

<figure><img src=".gitbook/assets/image (52).png" alt="" width="428"><figcaption></figcaption></figure>

Then i got the FLAG

FLAG: CBJS{so\_magic\_I\_wondeR\_what\_about\_other\_system?\_d4ffc87d}



##### Level 5

Reconnaissance

This level only has php code, docker file, docker config not have apache config

Docker file

<figure><img src=".gitbook/assets/image (57).png" alt=""><figcaption></figcaption></figure>

* This show that server will handle phar/p/tmll with php code

PHP code

<figure><img src=".gitbook/assets/image (53).png" alt="" width="563"><figcaption></figcaption></figure>



* This php code show it only accept type img, but it only check content type not check name so we can bypass by edit content-type and send successfully.



Process:

Use burp suite repeater to edit request, edit content-type

<figure><img src=".gitbook/assets/image (54).png" alt=""><figcaption></figcaption></figure>

* Read all file

<figure><img src=".gitbook/assets/image (55).png" alt=""><figcaption></figcaption></figure>

* Read contetn of secret file and got flag

FLAG: CBJS{why\_you\_check\_with\_useR\_input\_62fff6a6}



Level 6

Reconnaissance

Docker file

<figure><img src=".gitbook/assets/image (57).png" alt=""><figcaption></figcaption></figure>

* This show that server will execute phar/p/tmll with php code

PHP code

<figure><img src=".gitbook/assets/image (58).png" alt="" width="563"><figcaption></figcaption></figure>

* This code show that it has fileinfo\_mime\_type. FILEINFO\_MIME\_TYPE is a constant (flag) in PHP used with `finfo_open()` to instruct `finfo_file()` to return only the concise MIME type of a file (e.g., `image/png`, `image/jpeg`, `text/plain`), rather than a long descriptive string that includes encoding or charset information. But when i search i see that finfo (FILEINFO\_MIME\_TYPE) primarily examines the beginning of a file (magic bytes) to quickly infer its MIME type; it does not read or validate the entire file content. And this code don't have check file name function so i try chang the content of the img file, cut to the liitle enough to bypass.

<figure><img src=".gitbook/assets/image (59).png" alt="" width="563"><figcaption></figcaption></figure>

A little byte is png code but it also accept so i add php code to

<figure><img src=".gitbook/assets/image (60).png" alt="" width="563"><figcaption></figcaption></figure>

See in upload directory&#x20;

<figure><img src=".gitbook/assets/image (61).png" alt="" width="563"><figcaption></figcaption></figure>

And see the file secret&#x20;

<figure><img src=".gitbook/assets/image (62).png" alt=""><figcaption></figcaption></figure>

Then i cat this file and get FLAG

FLAG: CBJS{ch3ck\_mag1c\_bite\_iz\_tragic\_f39e1667}
