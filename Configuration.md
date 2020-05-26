## Publishing the configuration file

```bash
php artisan vendor:publish --provider="Redbox\Tracker\Providers\TrackerServiceProvider"
```

## Middleware

```php
  'middleware' => [
    'attach' => ['web']
  ]
```


## Track users

You have to option to track authenticated visitors to the website. By default the option to not tack authenticated users to keep the visitor logs clear of pollution.

```php
  'track_authenticated_visitors' => false,
  'track_unauthenticated_visitors' => true,
```

The options are here for you to change for you if you wish.

## Allowed HTTP request methods

```php
  'allowed_methods' => [
    'HEAD' => false,
    'POST' => true,
    'PUT' => true,
    'GET' => true,
  ]
```

## Skipping routes


```php
  'skip_routes' => [
    'login',
    'logout',
    'register',
    'password.confirm',
    'password.email',
    'password.request',
    'password.update',
    'password.reset',
  ]
```