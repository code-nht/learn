# Command Injection

#### Command injection

##### Level 1

<figure><img src=".gitbook/assets/image (98).png" alt=""><figcaption></figcaption></figure>

Connect direct to command so i can connect long with that command by `; cd /;ls;cat hqmrxrnozk_secret.txt`&#x20;

<figure><img src=".gitbook/assets/image (99).png" alt="" width="552"><figcaption></figcaption></figure>

FLAG:&#x20;

```
CBJS{Basic_Command_Injection_4bad1bb9}
```



##### Level 2

<figure><img src=".gitbook/assets/image (100).png" alt="" width="563"><figcaption></figcaption></figure>

* It onli block ; but in command has a lot other way to run multiple command. I use || and can bypass to get flag

<figure><img src=".gitbook/assets/image (101).png" alt=""><figcaption></figcaption></figure>

FLAG:&#x20;

```
CBJS{Command_Injection_Dont_need_semicolon_6eedc9d9}
```

##### Level 3

<figure><img src=".gitbook/assets/image (103).png" alt="" width="563"><figcaption></figcaption></figure>

* This lab block ; & | but i can bypass by (\` \`) or IFS

\`\`

<figure><img src=".gitbook/assets/image (104).png" alt="" width="539"><figcaption></figcaption></figure>

IFS

<figure><img src=".gitbook/assets/image (102).png" alt=""><figcaption></figcaption></figure>

FLAG:&#x20;

```
CBJS{Not_only_\;&|_but_there_are_mor_02c560d9}
```











#### 4in1

##### Level 1:

Reconnaissance

<figure><img src=".gitbook/assets/image (88).png" alt="" width="563"><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (89).png" alt="" width="522"><figcaption></figcaption></figure>

* This has passthru function and it execute a os command not a php code. So that the addslase function not escape in os command so we can inject ' to bypass and read secret\_file.

<figure><img src=".gitbook/assets/image (91).png" alt=""><figcaption></figcaption></figure>

FLAG: CBJS{FLAG1\_a594f2ca2c21fef63e0d2e077d9e73db}

##### Level 2

<figure><img src=".gitbook/assets/image (92).png" alt=""><figcaption></figcaption></figure>

* It only allow 10 character so we need to change method to cat secret\_file, the key is wildcard character "\*"

<figure><img src=".gitbook/assets/image (93).png" alt=""><figcaption></figcaption></figure>

##### Level 3

<figure><img src=".gitbook/assets/image (94).png" alt=""><figcaption></figcaption></figure>

* It has function to delete character includ space

<figure><img src=".gitbook/assets/image (95).png" alt="" width="485"><figcaption></figcaption></figure>

*   But i saw in&#x20;

    <figure><img src=".gitbook/assets/image (96).png" alt="" width="523"><figcaption></figcaption></figure>
* It also has " " so i find that in double quote has (\`) to execute Command Substitution. But it has prevent delete space too so i need to use %09 because the interpreter does not rely solely on spaces; instead, it uses the IFS (Internal Field Separator) variable to separate commands and their arguments. By default, the IFS consists of three characters: space, tab (\t / %09), and newline. Consequently, the shell treats `cd ..` exactly the same as `cd ..`.
* The payload is: username=\``cd%09..;cd%09..;cd%09..;cat<secret_file`\`

<figure><img src=".gitbook/assets/image (97).png" alt="" width="563"><figcaption></figcaption></figure>

FLAG: CBJS{FLAG\_a594f2ca2c21fef63e0d2e077d9e73db}
