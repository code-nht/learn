# Injection - SQL Injection

##### Level1.php

When send user\&password i see the browser send a requestpost with php.level1. And in code level1.php. I saw the vulnerability in solve data

<img src=".gitbook/assets/Pasted image 2026-12-21 13.03.27.png" alt="" height="372" width="602">

So only change input data to this and pass login.<br>

<img src=".gitbook/assets/Pasted image 2026-12-21 13.03.30.png" alt="" height="356" width="602">

The query will be

`SELECT username FROM users WHERE username='admin’#' AND password='$password'`

It also change to admin’-- with the end string

<img src=".gitbook/assets/Pasted image 2026-12-21 13.03.32.png" alt="" height="259" width="602">

The query will be:

SELECT username FROM users WHERE username='admin’--' AND password=’’’

FLAG: CBJS{FLAG1\_4c53ccfa52e353d39550270c186ed

##### Level2.php

<img src=".gitbook/assets/Pasted image 2026-12-21 13.03.35.png" alt="" height="183" width="602">

Same with level 1. In this only change ‘ to “.

Query:

SELECT username FROM users WHERE username="admin"#” AND password="$password"

SELECT username FROM users WHERE username="admin”--” AND password=”””

FLAG: CBJS{FLAG2\_2f36c11dd2ff814a8c554f6faa1fa270}&#x20;

##### Level3.php

<br>

<img src=".gitbook/assets/Pasted image 2026-12-21 13.03.36.png" alt="" height="139" width="602">

In this has lower and md5 but not prevent, in this vulnerability not pass with “)-- only pass with “)#

Query: SELECT username FROM users WHERE username=LOWER(“admin”)#) AND password=MD5(\\"$password\\")

FLAG: CBJS{FLAG3\_886421ebee3e2ad50cb7547148ec94e8}&#x20;

##### level4.php

<img src=".gitbook/assets/Pasted image 2026-12-21 13.03.38.png" alt="" height="253" width="602">

This level has check valid input so cann’t use “” to inject sql. But it only block “, the escape character is also pass. So we do with escape “\”.

The opinion is make the query to:\
SELECT username FROM users WHERE username=LOWER("\\") AND password=MD5("")or username="admin"#”)

So the username: \ & password:)or username="admin"# \
FLAG: FORGET WRITE

##### Level5.php

<img src=".gitbook/assets/Pasted image 2026-12-21 13.03.40.png" alt="" height="272" width="602">

This show that it has function check password, so the sql inject above not useful. But the sql query also take the input data directed for username, and the login\_user and login\_password only take the row\[“username”] and \[“password”], so i use the union select to fake the data of row with opinion like&#x20;

<img src=".gitbook/assets/Pasted image 2026-12-21 13.03.43.png" alt="" height="179" width="602">

The query for this level is:&#x20;

SELECT username, password FROM users WHERE username='' union select ‘admin’,md5(‘123’)#’.

So the input for username \&password is:\
Username:' union select ‘admin’,md5(‘123’)#’

Password:123

FLAG:FORGET WRITE

##### Level 6

<figure><img src=".gitbook/assets/image (1) (1).png" alt="" width="563"><figcaption></figcaption></figure>

Src code show that it will take the content of the posts table to be the src of iframe in the web.

<figure><img src=".gitbook/assets/image (1) (1) (1).png" alt="" width="563"><figcaption></figcaption></figure>

The database show that 3 valid id with 3 link. The require we need to find secret in database. See src code level6.php can see a vulnerability appear in `SELECT content FROM posts WHERE id=$id` so to see the content of 'secret' we only need union select. Because src in iframe only take the first row so we need an invalid id in 'posts' table to take the first row null, and valid content from 'secret6'. So i change the url to : <kbd>id=(invalid:-1) union select content from secret6</kbd>

<figure><img src=".gitbook/assets/image (2) (1).png" alt=""><figcaption></figcaption></figure>

The browser will response that:

<figure><img src=".gitbook/assets/image (3) (1).png" alt="" width="563"><figcaption></figcaption></figure>

But it not problem because the secret content can see in the devtools.

<figure><img src=".gitbook/assets/image (4) (1).png" alt="" width="563"><figcaption></figcaption></figure>

Flag: CBJS{FLAG6\_546df53ce68181ec59a774523bffe280}



##### Level7.php

<figure><img src=".gitbook/assets/image (6) (1).png" alt="" width="563"><figcaption></figcaption></figure>

The src code show that the data come from advanced\_db with table users. It have prepare statement so cann't inject sqli. But other feature not prevent too.&#x20;

<figure><img src=".gitbook/assets/image (7).png" alt="" width="563"><figcaption></figcaption></figure>

Register also has prepare statement. But profile not prevent

<figure><img src=".gitbook/assets/image (8).png" alt="" width="563"><figcaption></figcaption></figure>

It take the username from the username user register. So i can inject by use username: <kbd>' union select password from users where id=21#</kbd> .Why id=21?&#x20;

<figure><img src=".gitbook/assets/image (9).png" alt="" width="563"><figcaption></figcaption></figure>

I see in database id=21 has flag :)

After register, when login we will redirect to profile page and has pre-existing vulnerability in database so only need show 'email' can see the flag

<figure><img src=".gitbook/assets/image (10).png" alt="" width="563"><figcaption></figcaption></figure>

Why i can have flag? because i see the packet in proxy,it don't have username = ??? or other it only has PHPSESSID. The username is save in server and server give me only PHPSESSID. So i can pass this challenge.

FLAG: CBJS{SeConD\_oRdEr\_SqL\_InjecTioN\_899354e7}



##### Level8.php

<figure><img src=".gitbook/assets/image (11).png" alt="" width="563"><figcaption></figcaption></figure>

&#x20;Level8.php  also use prepare statement so i cann't inject sqli.&#x20;

<figure><img src=".gitbook/assets/image (12).png" alt="" width="563"><figcaption></figcaption></figure>

Register also prevent too.

But update not prevent :>

<figure><img src=".gitbook/assets/image (13).png" alt="" width="563"><figcaption></figcaption></figure>

My opinion: change email to ' set password admin =...'

<figure><img src=".gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>

So i try change a lot and find the last payload is `',password=md5(123) where username='admin'#` .

Then i login with admin with password 123 :) and it success.

<figure><img src=".gitbook/assets/image (15).png" alt="" width="563"><figcaption></figcaption></figure>

FLAG: CBJS{FLAG8\_fef79c4bb744f62caafff670a108237f}

