### Load testing on NginX using Apache Bench tool

References:

[Nginx Benchmark](https://www.garron.me/en/go2linux/how-benchmark-stress-your-apache-nginx-or-iis-server.html)


[Nginx Performance Test](https://www.nginx.com/blog/testing-the-performance-of-nginx-and-nginx-plus-web-servers/)

### prequirement:

*      Nginx is installed on the server 

*      To acces the server  know the i.p of the server
       
*      Apache Bench installation
      
           A: Open terminal (ctrl+Alt+t) as a root user
   
           B: Run the "apt-get install apache2-utils" on terminal

           Url:https://www.sotechdesign.com.au/how-to-install-just-ab-apachebench-on-debian-or-ubuntu/

*      Switch on the server (aws) where nginx is installed 

*      Open the terminal (ctrl+Alt+t) and follow the path where key file is present and login as "ssh"  
          
           using command "i.p server -i ./KeyFileName"
       
           Eg:-ssh ec2-user@52.66.110.170 -i ./Load-Testing-1.pem

*      Start nginx using command "start nginx.service"

*      Upload the different -2 type (html,jpg,css etc ) and different -2 size of file on nginx 
        
         so when you want hit the specific file .
        
          command "rsync -rave "ssh -i pathof key" pathof key i.p of server:/usr/share/nginx/"


       Open the terminal (ctrl+Alt+t) and run the command 

         "ab -kc 1000 -n 10000 http://www.some-site.cc/tmp/index.html"
           
          -n requests     Number of requests to perform
          -c concurrency  Number of multiple requests to make at a time
          -k              Use HTTP KeepAlive feature
          index.html --file name 

          tmp-- folderName

### change the configuration of nginx 

   login in the server as a root

**steps:**

    * open the terminal (ctrl+Alt+t) and follow the path where key file is present and login as "ssh"          
         using command "i.p server -i ./KeyFileName" 
      E.g:-ssh ec2-user@52.66.110.170 -i ./Load-Testing-1.pem

    * run the command  onn the terminal vim /etc/nginx/nginx.conf
         than chosse edit option and use "i" or " insert"
         button for editing 
    *  than use "Esc" for come out from the insert than user ":wq!" and enter
   
    *  than stop the server using command  #service nginx stop

    *  than again start the server using command #service nginx start

    *  than again check run the command to verify the necessary change  # cat /etc/nginx/nginx.conf(check and verify the 
       change done)

### Run from server to server 

 **prequirement**

   *  We required two server one where nginx present and other from we want to run the test

   *  Run the nginx server 

   *  Login in othere server 

  **steps:**
   open the terminal (ctrl+Alt+t) and follow the path where key file is present and login as "ssh"         
         using command "i.p server -i ./KeyFileName"    
      E.g:-ssh ec2-user@52.66.110.170 -i ./Load-Testing-2.pem

   *  Verify it to ping one server to onther server 

    for use command  "ping ip of other server " to verify the connection

   *  Run the command for start the test

    ab -kc 1000 -n 1000000 https://ec2-52-66-110-170.ap-south-1.compute.amazonaws.com/tmp/1kb.css