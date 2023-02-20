Welcome to the nginx-link-function wiki! Feel free to update the wiki if you have something to share :)

[Reddit announcement](https://www.reddit.com/r/programming/comments/9nsbt8/create_your_desired_cc_application_on_top_of/)

Important tidbit: __How to use multithreaded __

Q: Does this have significant performance implications?
A: 

It depends how you design the application, if your request is heavy , recommend to [use aio threads with nginx c function](https://github.com/dawmster/nginx-c-function/wiki/Nginx-AIO-threads-for-Concurrent-Request) for multithreading request.
This module has export the interfaces for you to access nginx function example.
Memory management
Please visit [tips and tricks](https://github.com/dawmster/nginx-c-function/wiki/Tips-and-Tricks) for further details


Advantages to hosting your c/c++ applications on nginx. To become web server. Inside your application, you can do anything you want.
On this module :
* Your application is high availability . ( multi worker)
* you can have zero downtime deployment
* Data cacheable for multi worker process
* writing c/c++ application
