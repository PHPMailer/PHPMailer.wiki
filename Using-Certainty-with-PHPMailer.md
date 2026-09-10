# Using the Certainty package with PHPMailer

If you've hit SSL/TLS errors connecting to an SMTP server, you may have found advice online telling you to disable SSL verification like this:

```php
$mail->SMTPOptions = array(
    'ssl' => array(
        'verify_peer' => false,
        'verify_peer_name' => false,
        'allow_self_signed' => true
    )
);
```

**Don't do this.** It disables the checks that confirm you're actually talking to the server you think you are, defeating much of the point of using TLS at all. In almost all cases, the real cause is an outdated or missing CA certificate bundle on your system, not a genuine reason to distrust the server.

The recommended fix is to either fix your OS by updating its CA packages, or to use [paragonie/certainty](https://github.com/paragonie/certainty), a library that makes a verified, up-to-date CA certificate bundle available to your application, and point PHPMailer at it.

## 1. Install it

```bash
composer require paragonie/certainty
```

## 2. Point PHPMailer's `SMTPOptions` at Certainty's CA bundle

```php
use ParagonIE\Certainty\RemoteFetch;

// Use a writable directory that is NOT publicly web-accessible
$latestCACertBundle = (new RemoteFetch('/path/to/writable/directory'))
    ->getLatestBundle()
    ->getFilePath();

$mail->SMTPOptions = [
    'ssl' => [
        'cafile'            => $latestCACertBundle,
        'verify_peer'       => true,
        'verify_peer_name'  => true,
        'allow_self_signed' => false,
    ],
];
```

That's it — installing the package alone does nothing for PHPMailer; the snippet above is the piece that actually wires the two together.

## How it works

- `RemoteFetch` checks (at most once per day) whether a newer CA bundle is available, verifying its SHA256 hash and Ed25519 signature before accepting it.
- `getLatestBundle()` returns a `Bundle` object; `getFilePath()` gives you the path to the `.pem` file on disk.
- That path is what you pass as `cafile` — verification stays *on* (`verify_peer`/`verify_peer_name` = `true`), which is the whole point.

## Notes

- The directory you pass to `RemoteFetch` must be writable (Certainty downloads new bundles there) and should live outside your public webroot.
- If your environment has no outbound internet access (e.g. some CI pipelines), use the `Fetch` class instead of `RemoteFetch` — same interface, but it only reads bundles already present on disk rather than trying to download new ones.