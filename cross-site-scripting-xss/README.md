---
description: svg,canonical link tag,custom tag
---

# Cross-site scripting (XSS)

## 1.What is Cross-site scripting (XSS)?&#x20;

Cross-site script is  a web security vulnerability that allow attacker run malicious JavaScript to get data from user like cookie session, username, password,.... If victim user has privileged access within the application, then the attacker might be able to gain full control over all of the application's functionality and data

## 2.How does XSS work?

Cross-site scripting works by manipulating a vulnerable web site so that it returns malicious JavaScript to users. When the malicious code executes inside a victim's browser, the attacker can fully compromise their interaction with the application.

## 3.What are the types of XSS attacks?

**3.1.Reflected XSS**

Where the malicious script comes form the current HTTP request. It need interact of users to run malicious by click phishing link in mail, groupchat,...

<figure><img src=".gitbook/assets/image (3).png" alt="" width="563"><figcaption></figcaption></figure>

**3.2.Stored XSS**

Where the malicious script stored in websites database. It only need people open website and load malicious database. Example, Malicious in comment, data of survey,...

<figure><img src=".gitbook/assets/image (2).png" alt="" width="563"><figcaption></figcaption></figure>

**3.3.DOM-based XSS**

where the vulnerability exists in client-side code, not in server-side code.

<figure><img src=".gitbook/assets/image (4).png" alt="" width="563"><figcaption></figcaption></figure>



### **4.  Vulnerabilites**

#### **4.1. Vulnerabilities: Direct HTML tag injection and bypassing tag/event filters:**

* **Reflected / Stored XSS into HTML context with nothing encoded**: We can directly insert the tag into a parameter or comment.  &#x20;

&#x20;     `#<script>alert(1)</script>`.&#x20;

* **Reflected XSS into HTML context with most tags and attributes blocked** : When common tags (, \<img>, \<svg>) and auto-running events are blocked, use an \<iframe> pointing to the original page and trigger the onresize event by changing the frame size.&#x20;

&#x20;     _`#<iframe src="(url)/?search=%22%3E%3Cbody%20onresize=print()%3E"    onload="this.style.width='100px'"></iframe>.`_&#x20;

* **Reflected XSS into HTML context with all tags blocked except custom ones**: When all tags blocked we only use custom tag combine with onfocus &#x20;

&#x20;    `#`_`<xss id=x tabindex=1 onfocus=alert(document,cookie)></xss>`_&#x20;

&#x20;    Since custom-defined tags cannot receive focus by default, the `tabindex=1` attribute makes such a tag a focusable element.

* **Reflected XSS with some SVG markup allowed:** We can use burpsuite intruder to test tag and event.\
  &#x20;`#<svg><animatetransfrom onbegin=alert(1)>`

**To patch the vulnerabilities mentioned above:**&#x20;

* Use HTML Entity Encoding: Convert all characters `<, >, &, ", '` into their HTML equivalents `(&lt;`, `&gt;`, `&amp;`, `&quot;`, `&#x27;)` before outputting them to the interface.
* Use Allowlist Sanitization: Only allow some safe text tag(`<b>`, `<i>`, `<p>`) while stripping out all event-handler attributes `on*`

#### 4.2. Vulnerabilities: HTML attribute context escaping group.

* **Reflected XSS into attribute with angle brackets HTML-encoded:** The `<` and `>` symbols are encoded as `&lt;`, `&gt;`, so it is not possible to close the current tag or open a new one. Use autofocus to force the browser to automatically place the cursor in an  field upon page load includes onfocus=alert(1) to trigger the code immediately

&#x20;     `" autofocus onfocus=alert(1) x="`

* **Stored XSS into `href` attribute with double quotes HTML-encoded:** When double quotes HTML-encoded but the user data is placed directly into the href="..." attribute of the tag link. Don't need escape from quotation marks, we only need simply use the `javascript:`pseudo-protocol to turn the link into a command that executes code the moment a user clicks on the name of a comment author.

&#x20;     `javascript:alert(1)`

* **Stored XSS into `onclick` event with quotes and backslash escaped:** When quotes and backslash escaped but Browsers always HTML-decode the contents of attribute values ​​before passing the resulting string to the JavaScript interpreter for execution. Consequently, `&apos;` bypasses server-side filters; the browser then decodes it back into an actual `'` character, which breaks out of the string and triggers the execution of `-alert(1)-`.

&#x20;      `(url)&apos;alert&apos;`

**To patch the vulnerabilities mentioned above:**&#x20;

* Attribute Context Encoding: Always wrap HTML attribute values in standard double quotes (`"..."`) and encode all non-alphanumeric characters (especially `"` to `&quot;` and `'` to `&#x27;`).
* URL Protocol Whitelisting: For URL-accepting attributes (`href`, `src`, `action`), validate on the backend that the value begins strictly with `http://`, `https://`, or a relative `/`, rejecting `javascript:` and `data:` schemes.
* Separate Data from Inline Events: Never concatenate user input directly inside inline event handlers like `onclick="..."`. Store data in `data-*` attributes (e.g., `data-url="..."`) and read it safely via `element.dataset.url` in an external `.js` file.

#### 4.3. Vulnerabilities: Breaking Out of JavaScript Contexts

* **Reflected XSS into a JavaScript string with angle brackets HTML encoded:** The variable is placed inside a JS string: `var searchTerms = 'INPUT';`. We only need

&#x20;     `'-alert(1)-'` &#x20;

&#x20;     to run alert(or malicious code). The first `'` terminates the string, the `-` operator chains the `alert(1)` expression, and the trailing `'` reopens a string literal to cleanly absorb the existing `';` and prevent a `SyntaxError`.

* **Reflected XSS into a JavaScript string with single quote and backslash escaped:** Even though `'` and `\` are escaped, the browser's HTML parser operates at a higher precedence than the JavaScript engine.Upon encountering the closing `</script>` tag inside a JS string literal, the HTML parser immediately terminates the script block and parses the subsequent &#x20;

&#x20;     `<script>alert(1)</script>` .

* **Reflected XSS into a JavaScript string with single quotes escaped (Double-escape):** The server escapes `'` by prepending a backslash (`\'`), but fails to escape backslashes themselves. Only submit `\'` to run malicious code since \ release \\.

&#x20;     `\' -alert(1)//`

**To patch the vulnerabilities mentioned above:**&#x20;

* **JavaScript Unicode Escaping**: Unicode-escape all non-alphanumeric characters as `\uXXXX` (e.g., `'` ->`\u0027`, `\` -> `\u005c`, `<` -> `\u003c`, `/` -> `\u002f`) before embedding values into JavaScript strings. This prevents both quote breakouts and premature `</script>` tag closures.

#### 4.4. Vulnerabilities: DOM-Based XSS (Client-Side Sources: URL, Hash, jQuery, `eval`)

* **DOM XSS in `document.write` sink using source `location.search`:** Client-side JavaScript reads `location.search` and concatenates it directly into `document.write('<img src="...&search=' + query + '">')`

&#x20;    `"><svg onload=alert(1)>`

* **DOM XSS in `innerHTML` sink using source `location.search`:** Per the HTML5 specification, `<script>` tags inserted via `element.innerHTML` do not execute. Using an `<img>` tag with an invalid source (`src=1`) forces the browser to immediately trigger the `onerror` handler.

&#x20;    `<img src=1 onerror=alert(1)>`

* **DOM XSS in jQuery anchor `href` attribute sink:**&#x54;he application passes the `returnPath` parameter from `location.search` directly into `$('#backLink').attr("href", ...)`. Supplying `javascript:` executes arbitrary JS when the user clicks the back link.

&#x20;     `javascript:alert(document.cookie)`

* **DOM XSS in jQuery selector sink using a `hashchange` event:**&#x20;

&#x20;    `<iframe src="(url)" onload="this.src+='<img src=x onerror=print()>'"></iframe>`

* **Reflected DOM XSS (JSON response + `eval`):** The server's JSON response escapes `"` as `\"` without escaping `\`. Submitting `\"` produces `\\"` in the JSON output, freeing the double quote to break out of the string inside client-side `eval('var searchResultsObj = ' + xhr.responseText)`

&#x20;    `\"-alert(1)}//`

**To patch the vulnerabilities mentioned above:**

* **Use Safe DOM Sinks:**
  * Replace `innerHTML`, `outerHTML`, and `document.write()` with `textContent` or `innerText` when inserting plain text.
  * Replace `eval()` with `JSON.parse()` when deserializing JSON responses.
  * Never pass raw URL or hash strings directly into jQuery's `$()` selector; use `document.getElementById()` instead.
* **Client-Side URL Validation:** Validate dynamic URLs using `const url = new URL(input, location.origin)` and verify that `url.protocol === 'http:' || url.protocol === 'https:'` before assigning to `.href`.

#### 4.5. Vulnerabilities: AngularJS & Client-Side Template Injection (CSTI)

* Reflected XSS into AngularJS expression: when the application attaches ng-app Double curly braces `{{ ... }}` trigger expression evaluation, and `$on.constructor` resolves to JavaScript's global `Function` constructor to compile and invoke `'alert(1)'`

&#x20;     `{{$on.constructor('alert(1)')()}}`

## Example with labs Cross-site scripting.

#### <mark style="color:$primary;">1. Exploiting cross-site scripting to steal cookies</mark>

##### <mark style="color:$secondary;">1.1. Background</mark>

This lab contains a stored XSS vulnerability in the blog comments function. A simulated victim user views all comments after they are posted. To solve the lab, exploit the vulnerability to exfiltrate the victim's session cookie, then use this cookie to impersonate the victim.

##### <mark style="color:$secondary;">2.2.Exploit</mark>

Vulneraility in the blog comments so i try <>/' in comment to check how input value store in browser

<figure><img src=".gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

It is located with no encode. Then i try \<script>\</script> to check can use \<script> to run malicious ?

&#x20;

<figure><img src=".gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

It also run. Capture packet in burp so that this browser need `csrf` so i search to write malicious&#x20;

<figure><img src=".gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>

And then victim auto write comment with cookie

<figure><img src=".gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

Change cookie in browser to login with victim account

<figure><img src=".gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

#### _<mark style="color:$primary;">2.</mark>_<mark style="color:$primary;">Exploiting cross-site scripting to capture passwords</mark>

#### <mark style="color:$secondary;">2.1.Background</mark>

This lab contains a stored XSS vulnerability in the blog comments function. A simulated victim user views all comments after they are posted. To solve the lab, exploit the vulnerability to exfiltrate the victim's username and password then use these credentials to log in to the victim's account.

#### <mark style="color:$secondary;">2.2.Exploit</mark>

This lab have the same vulnerability with 1. We only modify the \<script>\</script> to auto write the comment with username and password.

<figure><img src=".gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

Give the payload above we will give the username & password

<figure><img src=".gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>

#### _<mark style="color:$primary;">3.</mark>_ _<mark style="color:$primary;">DOM XSS in document.write sink using source location.search inside a select element</mark>_

#### <mark style="color:$secondary;">3.1.Background</mark>

This lab contains a DOM-based cross-site scripting vulnerability in the stock checker functionality. It uses the JavaScript `document.write` function, which writes data out to the page. The `document.write` function is called with data from `location.search` which you can control using the website URL. The data is enclosed within a select element.

To solve this lab, perform a cross-site scripting attack that breaks out of the select element and calls the `alert` function.

#### <mark style="color:$secondary;">3.2.Exploit</mark>

Home page:

<figure><img src=".gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

View details (check stock):

<figure><img src=".gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

Inspect and see:

<figure><img src=".gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

First it check from url "storeId". But when i clicked "Check stock" url not change like product=1\&storeId=london. it only have productId=2&#x20;

<figure><img src=".gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

Then, i use burpsuite to catch packet when click "check stock" it also have storeId. I also try to change storeId in this packet but nothing happen. Cause it only the reponse from server to check number of products.<br>

<figure><img src=".gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

Then, I try change url by ad storedID and complete this lab

<figure><img src=".gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$primary;">2.DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded</mark>

<mark style="color:$primary;">2.1. Background</mark>
