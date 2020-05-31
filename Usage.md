
In <code>App\Providers\EventServiceProvider</code> and update the <code>$listen</code> array with:

```php
    protected $listen = [
        // --
        \Redbox\Tracker\Events\NewVisitorEvent::class => [
            \App\Listeners\NewVisitorListener::class,
        ]
        // --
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
