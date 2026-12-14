# Cross-site request forgery

#### What is CSRF?

Cross-site request forgery (also known as CSRF) is a web security vulnerability that allows an attacker to induce users to perform actions that they do not intend to perform. It allows an attacker to partly circumvent the same origin policy, which is designed to prevent different websites from interfering with each other.

### What is the impact of a CSRF attack? <a href="#what-is-the-impact-of-a-csrf-attack" id="what-is-the-impact-of-a-csrf-attack"></a>

In a successful CSRF attack, the attacker causes the victim user to carry out an action unintentionally.

For example:

* The attacker might be able to gain full control over the user's account.
* This might be to change the email address on their account, to change their password, or to make a funds transfer.
* If the compromised user has a privileged role within the application, then the attacker might be able to take full control of all the application's data and functionality.

#### How does CSRF work?

For a CSRF attack to be possible, three key conditions must be in place:

* **A relevant action.** There is an action within the application that the attacker has a reason to induce. This might be a privileged action (such as modifying permissions for other users) or any action on user-specific data (such as changing the user's own password).
* **Cookie-based session handling.** Performing the action involves issuing one or more HTTP requests, and the application relies solely on session cookies to identify the user who has made the requests. There is no other mechanism in place for tracking sessions or validating user requests.
* **No unpredictable request parameters.** The requests that perform the action do not contain any parameters whose values the attacker cannot determine or guess. For example, when causing a user to change their password, the function is not vulnerable if an attacker needs to know the value of the existing password.

#### XSS and CSRF?

* **Similarities**: Both exploit the privileges of a logged-in victim to perform unauthorized actions.
* **Differences**: CSRF sends requests from a malicious site to a legitimate one (without being able to read the response); XSS injects code directly into the application, allowing an attacker to both issue commands and exfiltrate data—essentially enabling them to perform any action (such as accessing cookies, CSRF tokens, etc.).<br>

#### Example with Lab XSS portswigger.

1. [CSRF vulnerability with no defenses](https://portswigger.net/web-security/csrf/lab-no-defenses)&#x20;

* A CSRF vulnerability happens when the browser automatically sends an HTTP request along with session cookies, and the server does not check whether the request comes from the legitimate website or a malicious third-party site.
* Malicious third-party site containt

<figure><img src=".gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

* It allows attacker change email to attacker email with undetected by user
* <kbd>_To fix this, we need to implement unpredictable CSRF tokens for state-changing requests, along with the SameSite cookie attribute (Strict or Lax) to prevent cookies from being sent from malicious third-party sites._</kbd>

2. [CSRF where token validation depends on request method](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-request-method)

* A CSRF vulnerability occurs when the CSRF token is only validated for POST requests, while the backend data processing is overly permissive. Instead of strictly restricting input to POST requests, the application also accepts data from GET requests to update the database. This allows an attacker to easily bypass the CSRF protection simply by switching the request method to GET.
* Malicious third-party site containt

<figure><img src=".gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

* <kbd>_To fix this, only allow the POST method to update the database, and apply the SameSite cookie attribute as an additional layer of defense._</kbd>

3. [CSRF where token validation depends on token being present](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-token-being-present)

* A CSRF vulnerability occurs when the CSRF token is only validated if it exists in the request. When the token is omitted, the server skips the check and updates the database normally.
* Malicious third-party site contain

<figure><img src=".gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

* <kbd>To fix this, always require and validate the CSRF token regardless of whether it is present in the request, restrict state-changing endpoints to POST only (blocking GET and other methods), and configure the SameSite attribute on session cookies.</kbd>

4. [CSRF where token is not tied to user session](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-not-tied-to-user-session)

* A CSRF vulnerability occurs when the website check CSRF token by group valid CSRF token but it not check the valid token from which users, so that attacker can attack by use attacker CSRF token to attack.
* Malicious third-party site contain

<figure><img src=".gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

* <kbd>_To fix this, the website needs a mechanism to verify that the CSRF token belongs to the current user's session, along with configuring the SameSite attribute on session cookies._</kbd>

5. [CSRF where token is duplicated in cookie](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-duplicated-in-cookie)

* A CSRF vulnerability occurs because the server does not store or validate the CSRF token on the backend; instead, it only checks whether the `csrf` parameter in the request body matches the `csrf` cookie. Additionally, the search function suffers from an HTTP Header Injection (CRLF Injection) vulnerability because user input is reflected directly into the `Set-Cookie` header without proper sanitization. When an attacker sends a malicious payload, it injects a forged cookie into the victim's browser:

<figure><img src=".gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

* As a result, the server's response sets the `csrf` cookie to `fake` with the `SameSite=None` attribute.
* Leveraging this behavior, the malicious third-party site hosts the following exploit payload:

<figure><img src=".gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

<kbd>To fix this website need</kbd>

* <kbd>Bind the CSRF token to the user session on the server side</kbd>
* <kbd>Encode all input from user when add to HTTP Response Header</kbd>

6. [SameSite Lax bypass via method override](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-lax-bypass-via-method-override)

* A CSRF vulnerability occurs because the application does not explicitly set the `SameSite` attribute on its session cookie, causing modern browsers to apply the default `SameSite=Lax` restriction. Under `SameSite=Lax`, session cookies are still sent in cross-site `GET` requests as long as they involve a top-level navigation. Although the `/my-account/change-email` endpoint restricts direct `GET` requests, the backend framework supports HTTP method overriding via the `_method=POST` query parameter:

<figure><img src=".gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

* As a result, the server's middleware overrides the request method from `GET` to `POST` and processes the email update normally (returning `302 Found`).
* Leveraging this behavior, the malicious third-party site hosts the following exploit payload to trigger a top-level navigation:

<figure><img src=".gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

<kbd>To fix this website need</kbd>

* <kbd>Explicitly configure session cookies with SameSite=Strict</kbd>
* <kbd>Disable HTTP method overriding on GET requests so that only genuine POST requests can modify user data.</kbd>

7. [SameSite Strict bypass via client-side redirect](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-strict-bypass-via-client-side-redirect)

* A CSRF vulnerability occurs because the `/my-account/change-email` endpoint does not implement anti-CSRF tokens and accepts state-changing `GET` requests. Although the application explicitly sets `SameSite=Strict` on its session cookie to block cross-site cookie transmission, this protection can be bypassed by exploiting a Client-Side Path Traversal (CSPT) flaw in `/resources/js/commentConfirmationRedirect.js`, which dynamically constructs a redirect path using the unsanitized `postId` query parameter:
* ```
  GET /post/comment/confirmation?postId=1/../../my-account/change-email?email=pwned%40web-security-academy.net%26submit=1 HTTP/1.1
  ```
* As a result, when the confirmation page's script triggers the redirect, the browser normalizes the path traversal sequence (`/post/1/../../my-account/...`) into `/my-account/change-email?email=pwned@web-security-academy.net&submit=1`. Because this secondary navigation is initiated from within the target origin (same-site), the browser attaches the victim's `SameSite=Strict` session cookie, allowing the server to process the email update (`302 Found`).
* Leveraging this behavior, the malicious third-party site hosts the following exploit payload (with `&` URL-encoded as `%26` so `submit=1` remains nested inside the `postId` parameter):

<figure><img src=".gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

To fix this:

* &#x20;Restrict state-changing operations like `/my-account/change-email` to accept only `POST` requests protected by unpredictable anti-CSRF tokens
* &#x20;Strictly validate the `postId` parameter (e.g., enforcing numeric-only values) before constructing client-side redirect URLs.

8. [SameSite Strict bypass via sibling domain](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-strict-bypass-via-sibling-domain)

*

    A Cross-Site WebSocket Hijacking (CSWSH) vulnerability occurs because the `/chat` WebSocket handshake endpoint does not implement anti-CSRF tokens and relies solely on the `session` cookie for authentication. Once connected, sending `"READY"` causes the server to return the user's entire chat history. Although the application sets `SameSite=Strict` on its session cookie, this protection can be bypassed by chaining two additional flaws:

    * Static assets on the main domain (such as `GET /favicon.ico`) include the response header `Access-Control-Allow-Origin:`[<kbd>`https://cms-`</kbd><kbd>0a7500b403983146816d08ab00c7009f</kbd>](http://cms-0a7500b403983146816d08ab00c7009f.web-security-academy.net/)<kbd>`.web-security-academy.net](https://cms-YOUR-LAB-ID.web-security-academy.net)`</kbd>, leaking a sibling CMS subdomain.
    * The `cms-` login page is vulnerable to Reflected XSS via the `username` parameter and accepts state-changing `GET` requests:

    <figure><img src=".gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

* Because [`cms-`0a7500b403983146816d08ab00c7009f`.web-security-academy.net` ](http://cms-0a7500b403983146816d08ab00c7009f.web-security-academy.net/)and `YOUR-LAB-ID.web-security-academy.net` share the same registrable domain (`web-security-academy.net`), the browser treats requests initiated from the `cms-` subdomain as same-site. Consequently, when the XSS payload executes on the `cms-` page and opens a WebSocket connection to `/chat`, the browser attaches the victim's `SameSite=Strict` session cookie (`101 Switching Protocols`), allowing the attacker to retrieve the victim's chat messages containing their credentials (`carlos` / `2u0vezv77u4nqbforu7p`)
* Leveraging this behavior, the malicious third-party site hosts the following exploit payload (using `encodeURIComponent()` to safely nest the CSWSH script inside the `username` parameter and exfiltrate chat logs to the Exploit Server's access log):

<figure><img src=".gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>

* Accesslog response

<figure><img src=".gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

* Decode can found the password

<figure><img src=".gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

* <kbd>To fix this:</kbd>
  * <kbd>Protect the WebSocket handshake endpoint (</kbd><kbd>`/chat`</kbd><kbd>) with an unpredictable anti-CSRF token tied to the user's session, and strictly validate the</kbd> <kbd></kbd><kbd>`Origin`</kbd> <kbd></kbd><kbd>header.</kbd>
  * <kbd>HTML-encode all user-supplied input before rendering it on the</kbd> <kbd></kbd><kbd>`cms-`</kbd> <kbd></kbd><kbd>login page, and restrict</kbd> <kbd></kbd><kbd>`/login`</kbd> <kbd></kbd><kbd>to accept only</kbd> <kbd></kbd><kbd>`POST`</kbd> <kbd></kbd><kbd>requests.</kbd>
