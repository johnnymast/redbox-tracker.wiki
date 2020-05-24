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

```php
  'track_authenticated_users' => false,
  'track_unauthenticated_users' => true,
```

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