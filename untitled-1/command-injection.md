# Command Injection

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
