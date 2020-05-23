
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
