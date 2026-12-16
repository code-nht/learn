# Clickjacking

## What is clickjacking?

Clickjacking is an interface-based attack in which a user is tricked into clicking on actionable content on a hidden website by clicking on some other content in a decoy website. The attacker embeds the target website within a transparent , overlaying it atop a deceptive interface (such as a "Claim your gift" button or a "Play video" prompt). When a victim clicks on this fake page, they are, in fact, inadvertently clicking on sensitive functional buttons—such as those for changing an email address, transferring funds, or deleting an account—on the legitimate website hidden beneath.

## Example with lab clickjacking

1. Basic clickjacking with CSRF token protection

* To solve this lab we only need modify the link of the "click me" to "delete", the body will be&#x20;

<figure><img src=".gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

2. Clickjacking with form input data prefilled from a URL parameter

* This lab has data prefilled from a URL parameter so we need change a little in attack.

<figure><img src=".gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

* It will fill the email content into web

<figure><img src=".gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

* Open Burp clickbandit to create the malicious link with right locate to update email and finish lab

<figure><img src=".gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

3. Clickjacking with a frame buster script

* This lab also has prefilled but it also has a frame buster script&#x20;

```
                       <script>
                        if(top != self) {
                            window.addEventListener("DOMContentLoaded", function() {
                                document.body.innerHTML = 'This page cannot be framed';
                            }, false);
                        }
                        </script>
```

*   So we need to add sanbox to make iframe to valid<br>

    <figure><img src=".gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

3. Exploiting clickjacking vulnerability to trigger DOM-based XSS

* The web application has a feedback function at /feedback that receives parameters on the URL as values ​​for the corresponding form inputs.&#x20;
*

    <figure><img src=".gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>


* When submitting the form, you will see a message containing the value of the name parameter.

<figure><img src=".gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

* Reading the HTML source code, there is a js file that handles this /resources/js/submitFeedback.js. Specifically, sink innerHTML is used to print this line with source as name.

<figure><img src=".gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

* That name is the name I input. It can be seen that there is no validation mechanism → DOM XSS may be involved.

<figure><img src=".gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

*   So try xss payload \<img src=1 onerror = print() we wil run print function

    <figure><img src=".gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>


* Go to exploit server align it so that click me corresponds to submit feedback to solve the lab

<figure><img src=".gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>

5. Multistep clickjacking

* In this lab we need to align 2 action to finish cuz the delete button need a confirm button

<figure><img src=".gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (13).png" alt="" width="375"><figcaption></figcaption></figure>

* So we need 2 node and payload is

<figure><img src=".gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>
