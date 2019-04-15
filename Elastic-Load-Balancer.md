Balance traffic across multiple servers to avoid traffic shutting down a server 


Application Load Balancer	
Layer 7 	Can make decisions on packets being sent and route them to the correct server based on that info	best for HTTP and HTTPS traffic.  

Network Load Balancer	
Layer 4 	Super-fast performance.  Most expensive load balancer. Suggested for production	Millions of requests per second without latency 

Classic Load Balancer	
layer 7 or layer 4	Not recommended by AWS anymore	Uses xforwardedfor at layer 7.  Not as smart as Application Load Balancer

•	504 Error - the application is having issues at the web-server or database layer.  Issue is NOT the Load Balancer.  The issue is BELOW it.
•	X-Forwarded-For - Request comes in from a user a public ip 124.12.3.231, but load balancer only sees private IP 10.0.0.23 --> this is then when EC2 sees as well.  Causes problems because you then don't know where the request is coming from.  In order to do this, you look for the X-forwarded-for header, which will show the public IP 

