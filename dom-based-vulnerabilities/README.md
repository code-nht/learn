# DOM-based vulnerabilities

## What is DOM-based vulnerabilities?

DOM-based vulnerabilities are a group of security vulnerabilities that occur entirely on the browser side (client-side) when JavaScript code on a website takes data from a source that the attacker can control (Source), then passes it directly into a function or attribute capable of performing dangerous actions (Sink) without checking or filtering the data.

## Example with lab DOM-based vulnerabilities.

1. DOM XSS using web messages

* In this lab when read the source i can see the function dynamically update an ad frame (id="ads") on a webpage using data sent from another website, window, or , without requiring a page reload.

<figure><img src=".gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

* But it has not check the source send the message it take the raw `e.data`—without any filtering or encoding—and pass it into `innerHTML`.&#x20;
* Modify the postMessage we can inject malicious to website
* Payload will be:

```html
<iframe src="https://0ae900f404fd275a80e66cc90020001f.web-security-academy.net/" onload="this.contentWindow.postMessage('<img src=1 onerror=print()>','*')">
```

* To fix this need to change this src to only accept from trusted and use textContent instead of innerHTML to prevent HTML tags from executing

<figure><img src=".gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

2. DOM XSS using web messages and a JavaScript URL

* In this lab the vulnerabilites happen in page navigation

<figure><img src=".gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

* The vulner happen with indexOf('http/https:') >-1. It mean every where in url have http/http it legit. So attacker can attack with the postMessage have http or https.
* The payload will be:

```html
<iframe src="https://0a9f00ef0370a7e380c1d5f4000f0041.web-security-academy.net/" onload="this.contentWindow.postMessage('javascript:print()//http:','*')">
```

* To fix this we need add function only accept messages from trusted domains and  function check protocol.

<figure><img src=".gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

3. DOM XSS using web messages and JSON.parse

* In this lab the vulnerabilites happen in video player frame (ACMEplayer)

<figure><img src=".gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

* This show that web no check where the source come, no check form url so that attacker can attack with modify postMessage send to:

```html
<iframe src="https://0aff00d503c4586e83ab8d5e004d00dd.web-security-academy.net/" onload='this.contentWindow.postMessage("{\"type\":\"load-channel\",\"url\":\"javascript:print()\"}","*")'>
```

* To fix this we need have function check the trusted src, check valid URL.

```html
<script>
    window.addEventListener('message', function(e) {
    if (e.origin !== "https://trusted-domain.com") {
        return;
    }
    var iframe = document.createElement('iframe'), ACMEplayer = {element: iframe}, d;
    document.body.appendChild(iframe);
    try {
        d = JSON.parse(e.data);
    } catch(err) {
        return;
    }
    switch(d.type) {
        case "page-load":
            ACMEplayer.element.scrollIntoView();
            break;
        case "load-channel":
            try {
                const safeUrl = new URL(d.url);
                if (safeUrl.protocol === "http:" || safeUrl.protocol === "https:") {
                    ACMEplayer.element.src = safeUrl.href;
                }
            } catch (err) {
                return;
            }
            break;
        case "player-height-changed":
            ACMEplayer.element.style.width = parseInt(d.width, 10) + "px";
            ACMEplayer.element.style.height = parseInt(d.height, 10) + "px";
            break;
    }
}, false);
</script>
```

4. DOM-based open redirection

* In this lab the vulnerabilites happen in page redirection, in back to previous page function

<figure><img src=".gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

* This has regex /url=(https?://.+)/ to check the previous page/ page will be back when click. When it has url="url" it back to and when it not appear return "/". So attacker can modify the url to make the redirect will go to the web of attacker. Example, In this lab we go to exploit server by change url to
* `https://0a6f00cd037ee0d78058b29c00c60051.web-security-academy.net/post?postId=3&url=https://exploit-0ad6000503bee07180f0b114016000d8.exploit-server.net/`
* When click back to block it auto back to exploit-server

To fix this we need:

* Redirect to the homepage (safest option): Remove the JavaScript snippet and the `url=` parameter entirely, and use a hardcoded HTML tag: `<a href="/">Back to Blog</a>`.
* Redirecting to a fixed set of pages: Pass a short name or ID (e.g., `?back=page2`) and look up the actual path in a predefined table, rather than accepting a raw URL.
* Allowing flexible internal URL redirects: Use `new URL(raw, location.origin)` to parse the input, and only proceed with the redirect if both of the following conditions are met: The `parsed.protocol` is either `http:` or `https:` (this prevents the injection of `javascript:` URIs).The `parsed.origin` matches `location.origin` (or belongs to a pre-approved whitelist of trusted origins).
* Allowing redirects to arbitrary external websites: Do not perform an automatic redirect; instead, display an intermediate warning page that clearly shows the destination domain, requiring the user to manually confirm the navigation.

5. DOM-based cookie manipulation

* This lab contains a vulnerability related to how cookies are stored in `lastViewedProduct`. It saves the entire URL from the browser into the value and server believe entire value in cookie and paste to HTML.&#x20;

<figure><img src=".gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

* So attacker can modify url with adding tag to exploit this vulnerability

```html
<iframe src="https://0ac000bb03e7351882ff4c95005900dd.web-security-academy.net/product?productId=1&'><script>print()</script>" 
    onload="if(!window.x)this.src='https://0ac000bb03e7351882ff4c95005900dd.web-security-academy.net';window.x=1;">
```

To fix this vulnerability:

* Not store entire url, only store productId
* Always treat cookies as user-controlled data — be sure to verify the format and encode any special characters.
* Set `SameSite=Lax` (or `Strict`) for cookies, and implement a `Content-Security-Policy` header (including `frame-ancestors 'none'` to prevent unauthorized sites from embedding the page via `<iframe>`, and restricting `script-src` to block inline scripts).

6. Exploiting DOM clobbering to enable XSS

* This lab contains a DOM-clobbering vulnerability. The comment functionality allows "safe" HTML. To solve this lab, construct an HTML injection that clobbers a variable and uses XSS to call the `alert()` function.
*   The home page

    <figure><img src=".gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>


* I saw that in comment function, it allow HTML

<figure><img src=".gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

* And in file loadCommentsWithDomClobbering.js have vulnerability in **Variable Declaration** when website retrieves the default avatar object from a named property on the `window` object.

<figure><img src=".gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>

*   If `window.defaultAvatar` has a truthy value, JavaScript uses this value.

    Otherwise, JavaScript uses a default object containing the path to the avatar image.
* If comment.avatar exists, the website uses escapeHTML() to process the data.
* If comment.avatar does not exist, the website uses defaultAvatar.avatar.
* The vulnerability lies in the second branch: the `defaultAvatar.avatar` value is not handled in the same way as in the first branch before being incorporated into the HTML string.
* Browsers support a mechanism known as "Named Access on the Window Object." Under this mechanism, HTML elements with an `id` attribute can be accessed via the `window` object.
* If multiple elements share the same `id`, the browser may return an `HTMLCollection` instead of a single HTML element.
* An `HTMLCollection` allows access to its contained elements using their respective `id` or `name` attributes.
*   In this lab, this mechanism can be exploited to influence:

    `window.defaultAvatar`
*   Thereby causing JavaScript to access an HTML element via:

    `defaultAvatar.avatar`
* Instead of retrieving the intended default `avatar` object, JavaScript may end up accessing a malicious HTML element.
* The payload: `<a id=defaultAvatar> <a id=defaultAvatar name=avatar href="cid:"onerror=alert(1)//">`
*   To address the vulnerability, the following measures can be taken:

    \- Do not use named properties on the `window` object as a source for critical data.

    Instead of:

    let defaultAvatar = window.defaultAvatar || { avatar: '/resources/images/avatarDefault.svg' };

    Use:

    const defaultAvatar = { avatar: '/resources/images/avatarDefault.svg' };

    \- Avoid direct HTML string concatenation.

    Use `document.createElement()` and assign data via appropriate properties.

    \- Handle comment content.

    If only text needs to be displayed, use `textContent`. If HTML support is required, use a reliable HTML sanitizer.

    \- Validate avatar URLs.

    Only allow URLs with origins and protocols that comply with the website's policy.

7. Clobbering DOM attributes to bypass HTML filters

* The blog uses the `HTMLJanitor` library to filter HTML in the comments section.

<figure><img src=".gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

\##Whitelist configuration (`loadCommentsWithHtmlJanitor.js`)

<figure><img src=".gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

* Allow `<form>` (keeps only `id` attribute) and `<input>` (keeps only `name`, `type`, `value` tags).
* The tags `<i>`, `<b>`, `<p>` have all their attributes removed.

\###Filtering mechanism (`htmlJanitor.js`)

* The `clean()` function creates a `sandbox` document (`document.implementation.createHTMLDocument('')`), assigns `root.innerHTML = html`, then calls `this._sanitize(sandbox, root)` to browse each node with `TreeWalker`. The attribute check in `_sanitize` is as follows:

<figure><img src=".gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

\###Vulnerability

* In the DOM, if a `<form>` tag contains a child tag with an `id` or `name` attribute that has the same name as an existing `form` attribute, that child tag will clobber the parent attribute. When placing `<input id=attributes>` inside `<form>`, accessing `form.attributes` will return the `<input>` tag instead of `NamedNodeMap`. Because `<input>` has no `.length` attribute, `node.attributes.length` returns `undefined`, causing the loop condition `0 < undefined` to always be `false` — the entire attribute filtering step of `<form>` is skipped.
* Even though `id` is not in the whitelist of `<input>`, `HTMLJanitor` filters the attributes of the parent tag `<form>` **first** and then recursively descends to the child tag (`this._sanitize(document, node)`). Therefore, by the time `<form>` is checked, `id=attributes` has not yet been removed and has time to invalidate the loop; then even though the `id` on `<input>` is cleaned up, the library will not return to scan `<form>` a second time.

\###Exploitation

Step 1: Insert payload into the comment section

On any post ( `postId=1`), post a comment with the content:

```html
<form id=x tabindex=1 onfocus=print()><input id=attributes>
```

Explanation of each part:

* `id=x`: mark the form to automatically focus via URL fragment `#x`.
* `tabindex=1`: allows the `<form>` tag to receive focus.
* `onfocus=print()`: trigger `print()` when the form receives focus.
* `<input id=attributes>`: clobber `form.attributes` so that `tabindex=1` and `onfocus=print()` survive `HTMLJanitor`.

<figure><img src=".gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

**We can trigger the stored XSS payload via appending `#x` in the URL:**

<figure><img src=".gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

Step 2: Automatic activation via Exploit Server

Since `onfocus` is not running automatically when the page loads, go to Exploit Server and put the following in the Body section:

```html
<iframe src="https://0ae900b703027c4080442b9600740097.web-security-academy.net/post?postId=1" onload="setTimeout(()=>this.src=this.src+'#x',500)"></iframe>
```

When the `iframe` finishes loading the post, `setTimeout` waits `500ms` (for the comment to be loaded and rendered into the DOM), then appends `#x` to the URL. The browser focuses on `<form id=x>` and calls `print()`.

\###Prevention (Remediation)

* Always check the data type/DOM object before trusting the use of properties or methods (make sure the object is the expected type).
* Use a maintained HTML filtering library with DOM Clobbering protection instead of relying on untested `node.attributes`.

