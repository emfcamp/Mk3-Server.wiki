The app includes XSendfile plack middleware, which hands the serving of static files from the local machine to nginx/apache. For this you need to configure your front end server to properly support it - read documentation here:

* [Catalyst::Response on MetaCPAN](https://metacpan.org/pod/Catalyst::Response) - Search for XSendfile
* [X Accel on nginx](https://www.nginx.com/resources/wiki/start/topics/examples/x-accel/)