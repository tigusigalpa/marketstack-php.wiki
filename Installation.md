# Installation

This guide will walk you through the process of installing the Marketstack PHP SDK in your project. The package is designed for modern PHP and Laravel applications and can be installed easily via Composer.

## Requirements

Before you begin, please ensure your development environment meets the following requirements:

- **PHP**: 8.1 or higher
- **Laravel**: 10.x or 11.x (for Laravel integration)
- **Composer**: 2.x
- **Marketstack API Key**: A free or paid plan from [marketstack.com](https://marketstack.com/)

## Composer Installation

To install the package, open your terminal and run the following Composer command in your project's root directory:

```shell
composer require tigusigalpa/marketstack-php
```

This command will download the package and configure the necessary autoloading.

## Laravel Integration

For Laravel applications, the package offers seamless integration with a service provider and facade for easy access to the Marketstack client.

### Publish Configuration

To customize the default configuration, publish the configuration file using the `vendor:publish` Artisan command:

```shell
php artisan vendor:publish --tag=marketstack-config
```

This will create a `config/marketstack.php` file in your application, allowing you to modify the API key, base URL, and other settings.

### Environment Configuration

For security and flexibility, it is recommended to store your API key and other sensitive information in your `.env` file. Add the following variables to your `.env` file:

```dotenv
MARKETSTACK_API_KEY=your_api_key_here
MARKETSTACK_USE_HTTPS=false
MARKETSTACK_TIMEOUT=30
```

| Variable                | Description                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| `MARKETSTACK_API_KEY`   | Your unique API key from your Marketstack account.                                                      |
| `MARKETSTACK_USE_HTTPS` | Set to `true` for paid Marketstack plans that support HTTPS. Free plans must use `false` (HTTP).        |
| `MARKETSTACK_TIMEOUT`   | The maximum number of seconds to wait for a response from the API.                                      |

> **Note**: HTTPS encryption is only available on paid Marketstack plans. If you are using the free plan, you must set `MARKETSTACK_USE_HTTPS` to `false`.

## Standalone Usage (Without Laravel)

If you are not using Laravel, you can still use the package by instantiating the `MarketstackClient` class directly. For more information, please see the **[Advanced Usage](https://github.com/tigusigalpa/marketstack-php/wiki/Advanced-Usage)** guide.
