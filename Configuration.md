```bash
php artisan vendor:publish --provider="Redbox\Tracker\Providers\TrackerServiceProvider"
```

## Middleware



## Track users

```php
  'track_authenticated_users' => false,
  'track_unauthenticated_users' => true,
```

## Allowed HTTP request methods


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