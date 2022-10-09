# What is Scalability?

*Scalability* is the ability to adjust the system's capacity to fulfill demands placed on a system cost-efficiently.

Scalability usually means an ability to handle more users, clients, data, transactions, or requests without affecting user experience. A flexible system can be scaled up or down relatively cheaply and quickly.

A well-scaled system can:
1. handles more data, 
2. handle higher concurrency levels, and 
3. handle higher interaction rates.

Scalability and Performance *are not the same*. Scalability measures how many jobs a system can handle and whether the number of jobs it can handle can grow or shrink. Performance measures how long it takes to perform a task and how many tasks it can perform in a given period.

Scalability also has a business-oriented perspective. A lean and tight system from a business perspective is valuable. A system design engineer must also consider a company's labor resources, expertise, and the cost of hiring, training, and keeping the labor force. Larger teams also have an increased need for communication to coordinate well, and this can slow down growth.

## Single Server Configuration

A Single Server is the most straightforward system for a website and is usually used for a hobby site or sites that don't expect a lot of user growth and data. 

```
   Customer   ========>  Single Server
      |
      |
      v
     DNS
```

| Notation  | Traffic Volumes  |
| --------- | ---------------- |
|    -->    |   Light, UDP     |
|    ==>    |   Very Heavy     |

Most developers use a VPS (Virtual Private Servers) or a shared hosting provider to deploy a site. They can use a dedicated server if necessary.

**Definition:**

**Shared Hosting* is the cheapest hosting solution, where you purchase a user account without admin privileges. Your account is installed on a server together with many customers' accounts.

*Virtual Private Server* is a term used by hosting providers to describe a virtual machine for rent. When you purchase a VPS instance, it is a full VM hosted with other VPS instances on a shared host machine. You have full root privileges and your own operating system and can be upgraded instantly (that is, you can add more RAM and CPU with a click of a button).

*Dedicated Server* is a machine with only you as the admin user with full root privileges and your own operating system. You are not sharing instances with customers.

A single server configuration will work for small sites but will not be suitable when:

* Your user base grows, thereby increasing traffic. Each user creates additional loads on the servers and serving each user consumes more resources, including memory, CPU time, and disk I/O.

* Your database grows as you continue to add more data. As this happens, your database queries slow down due to extra CPU, memory, and I/O requirements.

* You extend your system by adding new functionality, which makes user interactions require more system resources.

When your application starts reaching the limits of your server, you need to decide how you want to scale. You can scale either vertically or horizontally. 

## Scaling Vertically

Vertical Scaling is accomplished by upgrading the hardware and/or network throughput. It is often the most straightforward solution but after a certain point, the price increase is not financially worth it. Even if money is not a limiting factor, the software and hardware technology may not be available to support your required scale. Some operating systems and databases can prevent you from scaling vertically beyond a certain point. 

There are a number of ways to scale vertically:

* Adding more I/O Capacity by adding more hard drives in RAID arrays.

RAID stands for Redundant Arrays of Independent Disks. I/O throughput and disk saturation are the main bottlenecks in DB servers. Adding more drives and setting up RAID arrays can help distribute read and write across more devices.

* Improving I/O access time by switching to solid-state drives (SSDs).

SSDs offer faster *random* read and write speeds. You can these decrease I/O wait times. *Sequential* reads and writes are not much faster. Unfortunately, this means databases like MySQL and Cassandra which are optimized for Sequential reads and writes, do not fare much better with SSDs.

* Reducing I/O Operations by increasing RAM.

More memory means more space for file system cache. This means there is more working memory for applications. This improves DB efficiency.

* Improving network throughput by upgrading network interfaces or installing additional ones.

When streaming media files like video and audio, greater network throughput is valuable.

* Switching to servers with more processors or more virtual cores. 

More CPUs and more virtual cores allows for more processes to execute at the same time. This results in fewer context switching as well.

> **Context switch** is the process of storing the state of a process or thread, so that it can be restored and resume execution at a later point, and then restoring a different, previously saved, state. This allows multiple processes to share a single CPU, and is an essential feature of a multitasking OS.

```
              ========>     Single
   Customer   ========>     Server
              ========>   (Stronger)
      |
      |
      v

     DNS
```

## Isolation of Services

At the early stages of scale evolution, vertical scaling is not necessarily the only option. You can separate services (such as web server, database server, FTP/SFTP, Cache, etc.) into different VPSs or dedicated servers. 

```
                                    Data Center
                 ========>     M1 (Web Server)  
   Customer(s)   ========>     M2 (postgres DB server)
                 ========>     M3 (Redis Cache)   ...
      |
      |
      v

     DNS
```

Isolation of services is a great next step for a single-server setup, as you can distribute the load among more machines than before and scale each of them vertically as needed. The core concept behind the isolation of services is that you should try to split your monolithic web application into a set of distinct functional parts and host them independently.  The process of dividing a system based on functionally to scale it independently is called *functional partitioning*. 

## Content Delivery Network (CDN): Scalability for Static Content

As applications grows and get more customers, it is beneficial to offload static content (such as audio/video files, images, css, etc.) to a third party CDN service. 

> A CDN is a hosted service that takes care of global distribution of static files like images, javascript files, CSS files, audio and video files. It works as a HTTP Proxy. A customer who visits your webpage first connects to one of the servers owned by the CDN provider instead of your servers. If the CDN does not have the requested content, it asks your server for it and caches it from then on. Once the file is cached, subsequent clients are served without contacting your servers at all.

By integrating you web app with a CDN provider, you can significantly reduce the amount of bandwidth your servers need. You may also need fewer web servers to serve your web app's static content. And finally, your customers may benefit from better resource locality as CDN's are usually global companies with data centers located all around the world. CDN's are also designed with a specific purpose and therefore, these companies have optimized their system for this purpose.

```

Data Center  <===2===   Customer(s)   ===3===> CDN
                           |
                           1
                           |
                           v
                          DNS
```

| Notation  | Traffic Volumes  |
| --------- | ---------------- |
|    -->    |   Light, UDP     |
|    ==>    |   Very Heavy     |

## Distributing the Traffic: Horizontal Scalability

Horizontal Scalability is accomplished by a number of methods to allow increased capacity by adding more servers. 

Horizontal scaling pays off in the longer run. They tend to cost more initially because they are more complex and require more work. They also often require more experienced engineers to build and operate them. 

You don't have to engineer your system to scale horizontally from the get go, but it may be smart to design your system, with that future intent so that modifications become easier. Acheiving full horizontal scaling is usually difficult and expensive. Therefore, systems should start by scaling horizontally the areas that are easiest to achieve (for example web servers and caches).

```

| --------------------------------- |                                                         
|           Data Center             |
| --------------------------------- |
|          Web Server(s)            |
|          DB Server(s)             |   <=====2======        Customer(s)       =====3=====>   CDN 
|          Cache(s)                 |                            |
| --------------------------------- |                            1
|  Components within your data      |                            |
|  center scale horizontally        |                            v
                                                                DNS 

```

> Round-Robin DNS is a DNS server feature allowing you to resolve a single domain name to one of many IP addresses. The regular DNS server takes a domain name, like example.com, and resolves it to a single IP address, like 172.236.152.169. Thus, round-robin DNS allows you to map the domain name to multiple IP addresses, each IP poiinting to a different machine.  Each time a client asks for name resolution, DNS respons with one of the IP addresses. The goal is to direct traffic from each client to one of the web servers - different clients may be connected to different servers without realizing it. OOnce a client receives an IP address, it will only communicate with the selected server.

## Scaling for a Global Audience

Large website may require scaling where we now have multiple data centers each with their own servers. These data centers can exists in different building, in different states, countries and continents. Once you have millions of users spread across the globe, you will require more than a single data center. While a single data center can serve a client anywhere in the world, they may get a poor experience due to the latency involved transporting data/packets across the globe. It is better for the client to ping the data center closest to them. GeoDNS helps with this. 

> GeoDNS is a DNS service that allows domain names to be resolved to IP addresses based on the location of the customer. Regular DNS servers receive a domain name, like example.com, and resolve it to an IP address, like 206.190.36.45. GeoDNS behaves the same way from the client's perspective. However, it may serve different IP addresses based on where the client is located. The goal is to direct the customer to the closest data center to minimize network latency.

You can also use edge-cache servers located around the world to reduce network latency. Edge-cache servers are most efficient when they act as simple reverse proxy servers caching entire pages, but they can be extended to provide other services as well. 

> Edge Cache is a HTTP cache server located near the customer, allowing the customer to partially cache the HTTP traffic. Requests from the customer's browser go to the edge-cache server. The server can then decide to serve the page from the cache, or it can decide to assemble the missing pieces of the page by sending background requests to your web servers. It can also decide that the page is uncacheable and delegate fully to your web servers. Edge-cache servers can serve entire pages or cache fragments of HTTP responses.


```

European Edge cache   <============      European Customers    ==============> CDN
       |                                        |
       |                                        |
       v                                        v
  Main Data Center                            GeoDNS 
       ^                                        ^
       |                                        |
       |                                        |
American Edge Cache  <=============      American Customers    ===============> CDN


```

