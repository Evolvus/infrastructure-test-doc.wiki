### Load testing on NginX using Apache Bench tool

For Nginx load test we used Apache Bench

References:

[Nginx Benchmark](https://www.garron.me/en/go2linux/how-benchmark-stress-your-apache-nginx-or-iis-server.html)


[Nginx Performance Test](https://www.nginx.com/blog/testing-the-performance-of-nginx-and-nginx-plus-web-servers/)

### Prerequirement

1. Install Nginx in server.

2. Install Apache bench By following steps.
       * Open terminal (ctrl+Alt+t) as a root user.
       * Run the "apt-get install apache2-utils" on terminal
         [Installation guide](https://www.sotechdesign.com.au/how-to-install-just-ab-apachebench-on-debian-or-ubuntu/)

3. Start the server.

4. open the terminal (ctrl+Alt+t) and follow the path where key file is present and login as "ssh"  
    using command "i.p server -i ./KeyFileName".

   Eg: ssh ec2-user@52.66.110.170 -i ./Load-Testing-1.pem

5. start nginx using command 
```console
"start nginx.service".
```
6. uplod the different -2 type (html,jpg,css etc ) and different -2 size of file on nginx 
   so when you want hit the specific file .

```console
"rsync -rave "ssh -i pathof key" pathof key i.p of server:/usr/share/nginx/"
```

7. open the terminal (ctrl+Alt+t) and run the command.
```console
       "ab -kc 1000 -n 10000 http://www.some-site.cc/tmp/index.html"
         
        -n requests     Number of requests to perform
        -c concurrency  Number of multiple requests to make at a time
        -k              Use HTTP KeepAlive feature
        index.html --file name 

        tmp-- folderName
```