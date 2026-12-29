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
