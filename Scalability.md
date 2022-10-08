# What is Scalability?

*Scalability* is the ability to adjust the system's capacity to fulfill demands placed on a system cost-efficiently.

Scalability usually means an ability to handle more users, clients, data, transactions, or requests without affecting user experience. A flexible system can be scaled up or down relatively cheaply and quickly.

A well-scaled system can (1) handles more data, (2) handle higher concurrency levels, and (3) handle higher interaction rates.

Scalability and Performance *are not the same*. Scalability measures how many jobs a system can handle and whether the number of jobs it can handle can grow or shrink. Performance measures how long it takes to perform a task and how many tasks it can perform in a given period.

Scalability also has a business-oriented perspective. A system design engineer must also consider the labor resources of a company, their expertise, and the cost of hiring, training, and keeping the labor force. Larger teams also have an increased need for communication to coordinate well, and this can slow down growth. A tight system from a business perspective is valuable.

## Single Server Configuration

The simplest system for a website, is usually used for a hobby site, or sites that don't expect a lot of user growth and data. 

```

   Customer   ========>  Single Server
      |
      |
      v
     DNS


| Traffic Volumes  |
| ---------------- |
| -->  Light, UDP  |
| ==>  Very Heavy  |

```

Most developers use a VPS (Virtual Private Servers) or a shared hosting provider to deploy a site. They can use a dedicated server if necessary.
