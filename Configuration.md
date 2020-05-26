After installing Redbox-tracker you first need to publish the package. Publishing the package will create the configuration file <code>tracker.php</code> in the <code>config</code> directory.

```bash
php artisan vendor:publish --provider="Redbox\Tracker\Providers\TrackerServiceProvider"
```
This page will go over the configuration options we offer for Redbox-tracker.


## Middleware

By default, Laravel has two middleware groups (same as their route files) those are <code>web</code> and <code>api</code> 

![carbon](https://user-images.githubusercontent.com/121194/82947585-9749c780-9fa0-11ea-8e4a-49547a152bcf.png)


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