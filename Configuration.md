After installing Redbox-tracker you first need to publish the package. Publishing the package will create the configuration file <code>tracker.php</code> in the <code>config</code> directory.

```bash
php artisan vendor:publish --provider="Redbox\Tracker\Providers\TrackerServiceProvider"
```
This page will go over the configuration options we offer for Redbox-tracker.


## Middleware

By default, Laravel has two middleware groups (same as their route files) those are <code>web</code> and <code>api</code> (<code>app/Http/Kernel.php</code>). If you add your routes to <code>routes/web.php</code> by default those routes are assigned to the web middleware group (unless stated different by using the middleware() function).

I assume that most of your routes will be created in web.php so Redbox-tracker attaches itself to the <code>web</code> middleware group as seen below.

```php
  'middleware' => [
    'attach' => ['web']
  ]
```
Feel free to add or remove middleware or middleware groups to the list. You can even add your own or leave this empty if you wish. 


## Events

By default, Redbox-tracker will broadcast en event if a new visitor arrived to your website. Changing the <code>dispatch</code>  value to false in <code>events</code> will disable this behavior.


```php
  'events' => [
    'dispatch' => true,
    'channel' => 'redbox-tracker-new-visitors'
  ],
```
If you use Laravel Echo then the <code>channel</code> option might come in handy. This option allows you to configure the channel Laravel Echo uses to listen on for broadcasts.

## Track users

You have to option to track authenticated visitors to the website. By default the option to not tack authenticated users to keep the visitor logs clear of pollution.

```php
  'track_authenticated_visitors' => false,
  'track_unauthenticated_visitors' => true,
```

The options are here for you to change for you if you wish.

## Allowed HTTP request methods

Rebox-tracker tracks <code>POST</code>/<code>PUT</code>/<code>GET</code> HTTP request modes. If you wish to change this you can change that in the <code>allowed_methods</code> array.

```php
  'allowed_methods' => [
    'HEAD' => false,
    'POST' => true,
    'PUT' => true,
    'GET' => true,
  ]
```

## Skipping routes

By default, we do not track a few routes (route names) for login and registering or changing passwords. If you wish not to skip them or you want to skip some of your own routes you can alter the <code>skip_routes</code> in <code>tracker.php</code>. 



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

_Hint: php artisan route:list can help you to identify route names._
