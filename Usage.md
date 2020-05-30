
In your <code>App\Providers\EventServiceProvider</code> add 

```php
use Redbox\Tracker\Events\NewVisitorEvent;
```

And update the <code>$listen</code> array so i would something like:

```php
    protected $listen = [
        Registered::class => [
            SendEmailVerificationNotification::class,
        ],
        NewVisitorEvent::class => [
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
