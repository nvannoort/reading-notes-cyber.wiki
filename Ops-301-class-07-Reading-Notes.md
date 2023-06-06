# Ops 301 class 07 Reading Notes

## What are some common use cases for NGINX?

* Web Server
* Reverse Proxy
* Load Banacer
* HTTP cache

## How does NGINX handle tasks that could slow down the web server?

NGINX is designed to use the following to prevent a slow down
Event-driven architecture: NGINX uses an event-driven approach, which means it can handle multiple requests simultaneously without having to create a separate process or thread for each request.

Non-blocking I/O: NGINX utilizes non-blocking I/O operations. This means that if a particular task or request is taking a long time, NGINX will not be blocked and waiting for this task to complete before it moves on to handle other requests.

Load balancing: NGINX can also act as a load balancer. It can distribute incoming requests to multiple backend servers, which helps to balance the load among these servers and prevent any single server from becoming a bottleneck.

Caching: NGINX can store responses in a cache and use these cached responses to answer future requests. This significantly reduces the workload on the server because it doesn't need to generate a new response for each request.

## Describe, as if to a non-technical friend how to actually pronounce “NGINX”

you pronounce "NGINX" just like you're saying "engine," but with an "X" at the end. So it sounds like "Engine-X."

Why an org would use it? When a website gets a lot of visitors, NGINX helps manage all that traffic so the website doesn't crash and everyone gets to see the website as quickly as possible. It's like the headwaiter in a restaurant, ensuring the work is well-distributed, everyone is taken care of, and things run smoothly.
