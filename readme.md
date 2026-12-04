
# Laravel ETag & Conditionals

  

[![Latest Version on Packagist][ico-version]][link-packagist]
[![Total Downloads][ico-downloads]][link-downloads]
[![StyleCI][ico-styleci]][link-styleci]
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/365Werk/etagconditionals/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/365Werk/etagconditionals/?branch=master)
[![Build Status](https://scrutinizer-ci.com/g/365Werk/etagconditionals/badges/build.png?b=master)](https://scrutinizer-ci.com/g/365Werk/etagconditionals/build-status/master)


  

This package provides a set of middlewares to both set [ETags](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/ETag) and handle [HTTP Conditional Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Conditional_requests#conditional_headers).

This repository is a fork of the unsupported upstream `werk365/etagconditionals` package. The Composer package name and PHP namespace remain unchanged; the badges and upstream links above refer to the original project, not this fork.

### Compatibility

PHP 8.3 or later is required. The test suite has been verified with Laravel 13.45 on PHP 8.3, 8.4 and 8.5. Older Illuminate constraints remain available, but older Laravel versions have not been integration-tested with this fork. The development test stack targets Laravel 13.

Currently both `If-None-Matched` and `If-Match` are supported.

The package aims to provide the tools to provide better client-side caching when building an API with Laravel, as well as preventing mid-air collisions.

When using the package and enabling the middleware, your client (browser) will take care of handling the caching provided by the `ETag` and `If-None-Match` headers automatically.

  

## Installation

  

The existing Composer identity is `werk365/etagconditionals`. The command below installs the upstream package unless Composer is configured to use this fork as a repository:

  

``` bash

$ composer require werk365/etagconditionals

```

  

## Usage

  You can either use the middleware group, automatically applying all available middleware (recommended if using an apiResource route for example), by setting the `etag` middleware, or apply the middlewares individually. 

Currently available middleware:
* `setEtag`
* `ifMatch`
* `ifNoneMatch`

### setEtag 
`Method: Any`

This middleware will set the `ETag` header on your responses. The `ETag` header is equal to a md5 hash of `$response->getContent()`. `HEAD` requests are supported by transforming the request to a `GET` request and changing it back on the response.

### ifMatch 
`Method: PATCH`

This middleware will create a new request to the `GET` equivalent of the endpoint called and retrieve the current content. After this, a hash of the current content and the `If-Match` hash will be compared. If the hashes match, the `PATCH` request will be allowed through the middleware, but if there is no match, `412` will be returned.

> __Important__ Since the internal `GET` request created will also pass through enabled middleware, you might run in to some cases where this is causing issues. For example: if you have a middleware that changes the response body that was not applied to the response that the `If-Match` etag belongs to, this will result in non-matching hashes. 
>
>For this scenario, this middleware sets a `X-From-Middleware: IfMatch` header which you can use in other middleware to filter these requests. Please note that since this header could also be set by a client, it should never be used to skip anything important like auth middleware.
> The nested request shares headers with the original request, so this header is also visible on the original `PATCH`. The existing wildcard handling accepts `"*"`, not the standard unquoted `*`.

### ifNoneMatch 
`Method: GET|HEAD`

This middleware will simply compare the submitted `If-None-Match` header to a newly created etag of the response. If there is no match, `200` is returned, with the new response in the case of a `GET` request. If the hashes are matching, `304` is returned with no content, allowing the browser to used cached content instead.

The middleware also performs this comparison on other methods and can return `304` for them; restrict its use to `GET` and `HEAD` if that behavior is undesirable.

### Comparison algorithms
By default, a weak comparison algorithm will be used for both the `IfMatch` and `IfNoneMatch` ETags. In practise this means that we simply strip any `W/` tags from the ETag, so they can be compared to normal tags created in the middleware. This is to support cases where certain configurations automatically add the `W/` tag to our supplied ETag.

This behaviour can be changed by either publishing the config file: 
```bash
$ php artisan vendor:publish --provider="Werk365\EtagConditionals\EtagConditionalsServiceProvider"
```
And then changing the following values:
```php
return [
    'if_match_weak' => env('IF_MATCH_WEAK', true),
    'if_none_match_weak' => env('IF_NONE_MATCH_WEAK', true),
];
```
Or by setting the ENV values above.

### Defining custom ETags
The static method `EtagConditionals::etagGenerateUsing()` allows you to have full control over how your Etag is generated by passing a callback as argument. 
This means you can do simple things like returning an ETag using a different algorithm, or other custom solutions. 
```php
        EtagConditionals::etagGenerateUsing(function (\Illuminate\Http\Request $request, \Symfony\Component\HttpFoundation\Response $response) {
            return hash('sha256', $response->getContent());
        });
```
```php
        EtagConditionals::etagGenerateUsing(function (\Illuminate\Http\Request $request, \Symfony\Component\HttpFoundation\Response $response) {
            return Cache::rememberForever('etag.'.$request->url(), function () use ($response) {
                 return md5($response->getContent());
            });
        });
```


## Change log

  

Please see the [changelog](changelog.md) for more information on what has changed recently.
  

## Contributing

  

Feel free to create issues and submit pull requests. For any PR submitted, make sure it is covered by tests or include new tests.

  

## Security

  

Report security issues privately to the maintainers of this fork; the upstream author's contact details may not reach them.

  

## Credits

  

-  [Hergen Dillema][link-author]

-  [All Contributors][link-contributors]

  

## License
 Please see the [license file](LICENSE) for more information.

  

[ico-version]: https://img.shields.io/packagist/v/werk365/etagconditionals.svg?style=flat-square

[ico-downloads]: https://img.shields.io/packagist/dt/werk365/etagconditionals.svg?style=flat-square

[ico-styleci]: https://styleci.io/repos/338617549/shield

  

[link-packagist]: https://packagist.org/packages/werk365/etagconditionals

[link-downloads]: https://packagist.org/packages/werk365/etagconditionals

[link-styleci]: https://styleci.io/repos/338617549

[link-author]: https://github.com/HergenD

[link-contributors]: ../../contributors
