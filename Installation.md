# Prerequisites

We don't require much, but these are the minimum requirements for using Redbox-tracker. 

- PHP 7.2
- Laravel 6 or higher

There is one additional requirement if you are contributing to this package.
For development on the package itself, we require <code>pdo_sqlite</code> for testing.

# Installation  

The package can be installed using composer.

```bash
composer require redbox/tracker
```

The package will automatically register itself.

Publish configuration file:

```bash
php artisan vendor:publish --provider="Redbox\Tracker\Providers\TrackerServiceProvider"
```

Install the database tables:

```php
php artisan migrate
```
 
Create a listener for new visitors in your project: 

```bash
php artisan make:listener NewvisitorListener
```

In <code>App\Providers\EventServiceProvider</code> add 

```php
use Redbox\Tracker\Events\NewVisitorNotification;
```

And update the <code>$listen</code> array with:

```php
    protected $listen = [
        Registered::class => [
            SendEmailVerificationNotification::class,
        ],
        NewVisitorNotification::class => [
            \App\Listeners\NewvisitorListener::class,
        ]
    ];
```

