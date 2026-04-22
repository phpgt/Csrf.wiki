`TokenStore` is the base abstraction in this package. It's responsible for four things:

1. generating token strings
2. saving tokens so they become valid
3. verifying that a submitted token is still valid
4. spending tokens after successful use

## The base `TokenStore`

The abstract class `GT\Csrf\TokenStore` provides:

- `generateNewToken()`
- `setTokenLength(int $length)`
- `getMaxTokens()`
- `verify(array|object $postData)`

It leaves these methods for concrete stores to implement:

- `saveToken(string $token)`
- `verifyToken(string $token)`
- `consumeToken(string $token)`

### Token length

By default, tokens are generated as prefixed ULIDs, so the string begins with `CSRF_` followed by a 32 character ULID.

```php
$token = $tokenStore->generateNewToken();
echo $token; // CSRF_01H...
```

If needed, we can change the length before generating tokens:

```php
$tokenStore->setTokenLength(64);
```

This changes the ULID portion of the token. The `CSRF_` prefix remains in place.

That means the full token string length is always:

`configured token length + strlen("CSRF_")`

### Token limits

`TokenStore` keeps a maximum token count. By default this is `1000`.

```php
$tokenStore = new ArrayTokenStore(50);
echo $tokenStore->getMaxTokens(); // 50
```

When more tokens are saved than the configured limit, the oldest stored token is discarded.

## `ArrayTokenStore`

`ArrayTokenStore` stores tokens in a PHP array held in memory.

```php
use GT\Csrf\ArrayTokenStore;

$tokenStore = new ArrayTokenStore();
```

This is useful for:

- unit tests
- short-lived scripts
- custom applications where another layer persists the object for us

On its own, `ArrayTokenStore` does not survive between HTTP requests, so it is usually not enough for a normal browser form workflow unless we place the object somewhere persistent ourselves.

## `SessionTokenStore`

`SessionTokenStore` reads and writes the token list from a `Gt\Session\SessionContainer`.

```php
use GT\Csrf\SessionTokenStore;
use Gt\Session\SessionArrayWrapper;

session_start();
$session = new SessionArrayWrapper($_SESSION);
$tokenStore = new SessionTokenStore($session);
```

This is the usual choice for web applications because:

- the token generated when rendering a page is still available on the next request
- spent tokens can be tracked between requests
- the same store can be shared across the whole user session

Internally, the token list is saved under the session key `tokenList`.

## How stored token state works

Both built-in stores keep values in the same shape:

- `null` means the token exists and has not yet been used
- an integer timestamp means the token has already been spent

That timestamp is later used by `CsrfTokenSpentException` to report when the token was previously consumed.

## Choosing a store

- Use `SessionTokenStore` for ordinary browser-based forms.
- Use `ArrayTokenStore` for tests or temporary in-memory usage.
- Extend `TokenStore` if your application needs a database, cache or other storage backend.

---

To see how tokens are inserted into HTML documents, read [[Protecting pages]]
