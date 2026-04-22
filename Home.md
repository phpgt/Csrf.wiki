This library handles [CSRF protection](https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)) automatically for you, including generating tokens, injecting them into all forms in the page and then verifying that a valid token is present whenever a POST request is received.

This repository provides the moving parts for that flow:

- `TokenStore` generates, stores, verifies and spends tokens.
- `HTMLDocumentProtector` injects tokens into HTML forms and exposes them through a `<meta>` tag for client-side retrieval.
- Exception types tell us whether the token was missing, invalid, or already used.

The package is designed to be used standalone in any PHP project.

> [!NOTE]
> When using PHP.GT/WebEngine, this library's functionality is automated wherever a `<form method="post">` is used - so there's nothing you need to manually set up or check/validate in WebEngine applications.

## What this library does

- Generates random token strings.
- Stores tokens in memory or in a session-backed store.
- Injects hidden `<input>` fields into `POST` forms.
- Adds or updates a `<meta name="csrf-token">` tag in the page `<head>`.
- Verifies submitted tokens and marks them as spent after use.
- Allows custom token store implementations.

## A minimal example

```php
use GT\Csrf\HTMLDocumentProtector;
use GT\Csrf\SessionTokenStore;
use Gt\Session\SessionArrayWrapper;

session_start();
$session = new SessionArrayWrapper($_SESSION);
$tokenStore = new SessionTokenStore($session);

if($_SERVER["REQUEST_METHOD"] === "POST") {
	$tokenStore->verify($_POST);
}

$html = <<<HTML
<!doctype html>
<html>
	<head>
		<title>Contact</title>
	</head>
	<body>
		<form method="post">
			<label>
				Your message
				<textarea name="message"></textarea>
			</label>
			<button>Send</button>
		</form>
	</body>
</html>
HTML;

$protector = new HTMLDocumentProtector($html, $tokenStore);
$protector->protect();
echo $protector->getHTMLDocument();
```

The same `SessionTokenStore` is used in both directions:

1. Before handling a `POST`, verify the submitted token.
2. Before sending HTML to the browser, inject the next token.

That is the whole flow in this package.

---

Start with [[Quick start]] to build the full request and response cycle from scratch.
