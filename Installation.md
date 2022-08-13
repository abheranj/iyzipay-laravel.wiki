<html>
<head>
   <meta charset="UTF-8">
   <meta name="title" content="Iyzipay laravel Package (by AbheRanj) integration for your laravel projects.">
   <meta name="description" content="This package covers [PHP API Client of iyzipay](https://github.com/iyzico/iyzipay-php) with eloquent support, so you can store credit cards and also create charges for your application's users with these credit cards. This package also return error not throw as exceptions, so you can customize error displaying way as you want, like on pop-up, alert-bar etc. This package also work in laravel 7.0.0 up version. ">
   <meta name="keywords" content="abheranj-iyzipay laravel Installation, iyzipay abheranj laravel Installation, abheranj-iyzicon laravel Installation, iyzicon abheranj laravel Installation, iyzipay-laravel Installation, iyzicon-laravel Installation">
   <meta name="robots" content="index, follow">
   <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
</head>
<body>

Simply install the package through Composer.

```shell

  composer require abheranj/iyzipay

```
Service provider

> config/app.php

```php
'providers' => [
    ...
    Abheranj\Iyzipay\IyzipayServiceProvider::class,
];
```

Facades

> config/app.php

```php
'aliases' => [
    ...
    'Iyzipay' => Abheranj\Iyzipay\Facades\IyzipayService::class,
];
```

.env

> .env

```php
# IYZIPAY_PAYMENT_MODE for sanbox will be "test" and for live will be "live" 
IYZIPAY_PAYMENT_MODE="test"
SANDBOX_IYZIPAY_BASE_URL="https://sandbox-api.iyzipay.com"
SANDBOX_IYZIPAY_API_KEY="Sanbox Api Key"
SANDBOX_IYZIPAY_SECRET_KEY="Sanbox Secret Key"

LIVE_IYZIPAY_BASE_URL="Live url"
LIVE_IYZIPAY_API_KEY="Live Api Key"
LIVE_IYZIPAY_SECRET_KEY="Live Secret Key"
```
</body>
</html>