Send SMS messages to your [Free Mobile](https://mobile.free.fr) device via any internet-connected device.

For example, you can configure a control panel or storage connected to your home network to send a notification to your mobile phone when an event occurs.

## Quick start
> SMS notifications require an API key. If you are not already registered, [sign up for a Free Mobile account](https://mobile.free.fr/subscribe).

### Get an API key
You first need to enable the **SMS notifications** in [your subscriber account](https://mobile.free.fr/account).
This will give you an identification key allowing access to the [Free Mobile](https://mobile.free.fr) API.

![Screenshot](https://user-images.githubusercontent.com/1643950/166727773-e29dd5d9-9441-4205-8656-079af26e33e2.jpg)

### Get the library
Install the latest version of **Free Mobile for PHP** with [Composer](https://getcomposer.org) package manager:

```shell
composer require cedx/free-mobile
```

For detailed instructions, see the [installation guide](Installation).

## Usage
This library provides the `Client` class, which allow to send SMS messages to your mobile phone by using the `sendMessage()` method:

```php
use FreeMobile\Client;
use Psr\Http\Client\ClientExceptionInterface;

/**
 * Sends an SMS notification.
 */
try {
  $client = new Client(account: "your account identifier", apiKey: "your API key");
  // For example: new Client("12345678", "a9BkVohJun4MAf")

  $client->sendMessage("Hello World from PHP!");
  print "The message was sent successfully.";
}

catch (ClientExceptionInterface $e) {
  print "An error occurred: {$e->getMessage()}";
}
```

## See also
- [Packagist package](https://packagist.org/packages/cedx/free-mobile)
- [Code coverage](https://coveralls.io/bitbucket/cedx/free-mobile.php/)