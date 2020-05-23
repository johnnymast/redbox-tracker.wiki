# Getting started

## Prerequisites

We don't require much bug these are the minimum requirements. 

- Php 7.2
- Laravel 6 or higher

## Installation  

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

In <code>App\Listeners\NewvisitorListener</code> you now have access to the visitor data from <code>$event->visitor</code>.


```php
    /**
     * Handle the event.
     *
     * @param  object  $event
     * @return void
     */
    public function handle($event)
    {
        dd($event->visitor);
    }
```