###Summary
The Hystrix Dashboard allows you to monitor Hystrix metrics in real time. Find more information from https://github.com/Netflix/Hystrix/wiki/Dashboard.
###How to deploy hystrix-dashboard
Pull docker image: "docker pull jiayan/hystrix-dashboard:latest". Or download war file from:   https://github.com/jiayanguo/Hystrix-Dashboard-Docker
Then start server: "docker run -d -p 8080:8080 jiayan/hystrix-dashboard".
If you want to enable Eureka feature. Create proxy server using nginx in the same host. And below config to `/etc/nginx/nginx.conf file.` 

    `location /eureka {`
     `resolver 8.8.8.8;`
     `proxy_set_header X-Forwarded-Host $host;`
     `proxy_set_header X-Forwarded-Server $host;`
     `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`
     `add_header Access-Control-Allow-Origin *;`
     `client_max_body_size 32m;`
     `proxy_pass $arg_url;`
    `}`

Restart nginx proxy server: /etc/init.d/nginx restart.
###How to Provide Hystrix-Stream
Add below dependency to edge or middle server. Or use charter-starter 2.0.13 or later. Note: please use same version as hystrix core.

    `<dependency>`
    `<groupId>com.netflix.hystrix</groupId>`
    `<artifactId>hystrix-metrics-event-stream</artifactId>`
    `<version>1.4.26</version>`
    `</dependency>`

Add below servlet to web.xml

    `<servlet>`
    `<display-name>HystrixMetricsStreamServlet</display-name>`
    `<servlet-name>HystrixMetricsStreamServlet</servlet-name>`
    `<servlet-class>com.netflix.hystrix.contrib.metrics.eventstream.HystrixMetricsStreamServlet</servlet-class>`
    `</servlet>`
    `<servlet-mapping>`
    `<servlet-name>HystrixMetricsStreamServlet</servlet-name>`
    `<url-pattern>/hystrix.stream</url-pattern>`
    `</servlet-mapping>`

Avoid guiceFilter applied to hystrix.stream (or hystrix.stream won't work). 
