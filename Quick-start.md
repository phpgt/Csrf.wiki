In this guide we will set up a small standalone PHP page that uses a session-backed token store, verifies incoming `POST` requests, and injects the next token into the HTML response.

> [!NOTE]
> In WebEngine projects, the same building blocks are used, but request handling, document rendering and session access are usually already available elsewhere in the application. This page shows the package in isolation, using plain PHP techniques.

## 1. Install the package

```bash
composer require phpgt/csrf
```

## 2. Create a token store

For real web requests we need a store that survives between one page render and the next form submission, so `SessionTokenStore` is the usual starting point.

```php
use GT\Csrf\SessionTokenStore;
use GT\Session\SessionArrayWrapper;

session_start();
$session = new SessionArrayWrapper($_SESSION);
$tokenStore = new SessionTokenStore($session);
```

## 3. Verify incoming `POST` data

Before processing the form, verify the submitted token:

```php
use GT\Csrf\Exception\CsrfException;

if($_SERVER["REQUEST_METHOD"] === "POST") {
	try {
		$tokenStore->verify($_POST);
	}
	catch(CsrfException $exception) {
		http_response_code(403);
		exit("Invalid CSRF token");
	}
}
```

If the request body is empty, `verify()` does nothing. If there is `POST` data but no CSRF token, or the token is not valid, an exception is thrown.

## 4. Build the HTML response

```php
$html = <<<'HTML'
<!doctype html>
<html>
	<head>
		<title>Contact form</title>
	</head>
	<body>
		<form method="post">
			<label>
				Email
				<input name="email" type="email" />
			</label>
			<button>Send</button>
		</form>
	</body>
</html>
HTML;
```

## 5. Inject tokens into the page

```php
use GT\Csrf\HTMLDocumentProtector;

$protector = new HTMLDocumentProtector($html, $tokenStore);
$protector->protect();

echo $protector->getHTMLDocument();
```

After `protect()` runs:

- each `POST` form will contain a hidden field named `csrf-token`
- the page `<head>` will contain a `<meta name="csrf-token">` element
- the generated token will be saved into the token store

## 6. Put it together

```php
use GT\Csrf\Exception\CsrfException;
use GT\Csrf\HTMLDocumentProtector;
use GT\Csrf\SessionTokenStore;
use Gt\Session\SessionArrayWrapper;

session_start();
$session = new SessionArrayWrapper($_SESSION);
$tokenStore = new SessionTokenStore($session);

if($_SERVER["REQUEST_METHOD"] === "POST") {
	try {
		$tokenStore->verify($_POST);
	}
	catch(CsrfException $exception) {
		http_response_code(403);
		exit("Invalid CSRF token");
	}
}

$html = <<<'HTML'
<!doctype html>
<html>
	<head>
		<title>Contact form</title>
	</head>
	<body>
		<form method="post">
			<label>
				Email
				<input name="email" type="email" />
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

## What to expect in the browser

The rendered form will now include a hidden field similar to this:

```html
<input name="csrf-token" value="CSRF_7068702E67742f63737266" type="hidden" />
```

The `<head>` will also contain:

```html
<meta name="csrf-token" content="CSRF_7068702E67742f63737266" />
```

That meta tag is useful when client-side JavaScript needs access to the current token value.

---

Next, [[Token stores]] explains how tokens are generated, retained and spent.
