<img src="https://user-images.githubusercontent.com/121194/82691564-6b57da80-9c5e-11ea-87ec-639ad2255e8a.png" title="Say hello to octocat for me"  />

Welcome to the Redbox-tracker wiki! This package is inspired by [Laravel Visitor Tracker](https://github.com/voerro/laravel-visitor-tracker) but has more features than the original package.


# Features

We pack a good set of features that are all about tracking visitors to your website. Below I will highlight some of the features that Redbox-tracker has to offer.

## Tracking middleware groups

The package will automatically track the default **web** middleware group. This is awesome because the <b>web</b> mainly exists of anonymous visitors for your website. But of course, you can add your own custom middleware groups to track in the configuration file.

## Events and custom events for new visitors

Every time a new visitor is detected on your website Redbox-tracker will send an event to your Laravel installation. You can change the event to your own event by configuring it in <code>config/tracker.php</code>.

## Configurable request methods

You might not want to track every kind of HTTP request method. In fact, the default configuration only allows <b>POST/PUT/GET</b> and <b>HEAD</b> requests wont be tracked. Just like any option in this package, this can be changed in the configuration file (<code>config/tracker.php</code>).  If you wish to only allow the package to track the <b>GET</b> methods you are easily allowed to change this under <code>allowed_methods</code> in the configuration file.


## Skipping unnecessary routes

By default, we skip a set of routes because they may not be worth checking. These routes are mainly the authentication routes for logging in or registering/changing visitor passwords. If you wish to change this you can just add or remove from the **skip_routes** configuration inside <code>config/tracker.php</code>.

## Installation
Have a look at the [installation & configuration](Installation-&-Configuration) page.

## Author
This package is created and maintained by [Johnny Mast](mailto:mastjohnny@gmail.com). In my 28 years of development, I have had many roles in my name. System administrator / Web developer and since 2018 I can add Game Developer to that list.