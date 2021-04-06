## What is DoS attack?

Denial of Service (DoS) and Distributed Denial of Service (DDoS) attacks impact system availability by flooding the target system with traffic or requests or by exploiting a system or software flaw. 
In a DoS attack, a single attacker directs an attack against a single target, sending packets directly to the target. As security experts have developed countermeasures for DoS attacks, attackers have responded with variations of the attack. 

DoS attacks have evolved into the more complex and sophisticated “distributed denial of service” (DDoS) attacks. The biggest attack ever recorded — at that time — targeted code-hosting-service GitHub in 2018.

## Types of Attacks

DoS attacks generally take one of two forms. They either flood web services or crash them.

### Flooding attacks
Flooding is the more common form of DoS attack. It occurs when the attacked system is overwhelmed by large amounts of traffic that the server is unable to handle. The system eventually stops.
An ICMP flood — also known as a ping flood — is a type of DoS attack that sends spoofed packets of information that hit every computer in a targeted network, taking advantage of misconfigured network devices.

### Crash attacks
Crash attacks occur less often, when cybercriminals transmit bugs that exploit flaws in the targeted system. The result? The system crashes.
Crash attacks — and flooding attacks — prevent legitimate users from accessing online services such as websites, gaming sites, email, and bank accounts.


## How a DoS attack works

Unlike a virus or malware, a DoS attack doesn’t depend on a special program to run. Instead, it takes advantage of an inherent vulnerability in the way computer networks communicate.

In a DoS attack, a computer is rigged to send not just one “introduction” to a server, but hundreds or thousands. The server — which cannot tell that the introductions are fake — sends back its usual response, waiting up to a minute in each case to hear a reply. When it gets no reply, the server shuts down the connection, and the computer executing the attack repeats, sending a new batch of fake requests.

### Ways to mitigate DoS attacks


### Configuration: 
Reduce the attack surface of a database by removing what you don’t need — you cannot exploit a feature that’s not there. This means removing unneeded user accounts, communications protocols, services, and database features. A feature may have no known issues today, but that doesn’t mean none are awaiting discovery. Relational databases are very mature platforms, packed full of features to accommodate various deployment models and uses for many different types of customers. If your company is normal you will never use half of them. But removal is not easy and takes some work on your part, to identify what you don’t need and either alter database installation scripts or remove features after the fact.

### Resource limits:
Several database platforms provide the capability to limit resources on a per-user basis (number of queries per minute, long running query timeouts, resource throttling for memory and processors, etc.). Configuring resource limits can help reduce the impact of attacks. Unfortunately in our experience these seldom stop DoS, although they can make it much more difficult. As with our judo comparison, attackers may use resource throttles to starve out legitimate users. Consider this a good option for graceful degradation and a good standard operating procedure, but your implementation needs to be very well planned to prevent limits from impinging on normal operation.

### Database Activity Monitoring:

One of the most popular database protection technologies on the market, Database Activity Monitoring (DAM) alerts on database misuse. These platforms inspect incoming queries to see whether they violate policy. DAM has several methods for detecting bad queries, with examination of query metadata (user, time of day, table, schema, application, etc.) most common. Some DAM platforms offer behavioral monitoring by setting a user behavior baseline to define ‘normal’ and alerting when users deviate. Many vendors offer SQL injection detection by inspecting the contents of the WHERE clause for known attack signatures. That said, DAM is typically deployed to enforce business logic rather than to prevent DoS. Many monitors offer an option block malicious queries, either through an agent or by signaling a reverse proxy on the network, but most DAM products are deployed in monitor-only mode, alerting when policy is violated. These platforms can be set up to help defend against DoS, but you need to configure them to block traffic and write policies to detect the attacks. Database monitoring is a popular choice as it combines a broad set of functions, including configuration analysis and other database security and compliance tools.

### Database Firewalls:
We may think of SELECT as a simple statement, but some variations are not simple at all. Queries can become quite complex, enabling users to do all sorts of operations — including malicious actions which can confuse the database into performing undesired operations. Each SQL query (SELECT, INSERT, UPDATE, CREATE, etc.) has dozens of different options, allowing hundreds of variations. Combined with different variables in the FROM and WHERE clauses, they produce thousands of permutations — malicious queries can hide in this complexity.

Database firewalls are used to block malicious queries by sitting between the application server and database. They work by understanding both legitimate query structures and which query structures the application is allowed to use. Database firewalls whitelist and blacklist queries for fine-grained filtering of incoming database requests, and block non-compliant queries, and like DAM, some behavioral monitoring. This shrinks the vast set of possible queries to a small handful of allowed queries. Database firewalls are designed to restrict which queries can be run, almost eliminating buffer overflow type attacks. Contrast this against the more common passive approach of database monitoring, alerting on internal user misuse, and detection of SQL injection. DAM is excellent with known attack signatures and suspect behavior patterns, but database firewalls reduce the threat surface for 
..possible attacks by only allowing known query structures to reach the database, leaving a greatly reduced set of possible complex queries or defect exploitations.

### Web Application Firewall:
Web application firewalls sit in front of the application to protect application functions from attack. They inspect requests for known malicious attack signatures, but they also provide rate-based DoS protection (against “flooding the pipes”) for the app. Web application firewalls (WAF) protect the database indirectly, by blocking known SQL injection attacks; they also offer some capabilities for detecting database probing. While they offer some protection for databases, WAFs fail to address many database denial of service attacks described in this paper.

### Application and Database Abstraction Layer Hardening:
Many Db-DoS attacks, as well as all SQL injection attacks, run through web-facing applications. If you are building an application from scratch you have the option of designing in database protections from the beginning. This is highly unusual — and we are only aware of a handful of companies which have taken this approach — but it can be very effective against SQL injection and buffer overflow attacks. You build checks into business logic to prevent misuse and cast user-supplied data into properly constrained variables to ensure users don’t pass garbage to your database.

Much like Hibernate abstracts database interfaces for portability, Database Abstraction Layers abstract database usage for security. Only the DAL needs detailed knowledge of the internal database structure, and it performs all queries on behalf of the application much like stored procedures. It translates generic application requests into database queries, if the request appears valid and all user data is correctly typed. As a secondary benefit using a DAL helps with portability.

These preventative measures are most useful when building an application with time for Db-DoS threat modeling.



## DDoS Attack

Distributed denial of service (DDoS) attacks represent the next step in the evolution of DoS attacks as a way of disrupting the Internet. Cybercrimininals began using DDoS attacks around 2000.
The attacks use large numbers of compromised computers, as well as other electronic devices — such as webcams and smart televisions that make up the ever-increasing Internet of Things — to force the shutdown of the targeted website, server or network.

A DoS attack generally uses a single computer and a single IP address to attack its target, making it easier to defend against.

### Types of DDoS Attacks

### Trinoo- 

A Trinoo is a UDP denial of service attack. In this type of attack:

A stolen account is used as a repository for pre-compiled versions of scanning tools, attack tools, root kits, sniffers, the Trinoo daemon, and Trinoo master programs.

The targets are systems running services known to have buffer overflow security bugs.


### Tribal Flood Network (TFN) -
 
The Tribal Flood Network (TFN) attack is made up of client and daemon programs. These programs are capable of waging an ICMP flood, a SYN flood, a UDP flood, and Smurf style attacks. Important facts about TFN are:

The TFN network is made up of a tribe of client programs.

The attacker controls one or more clients, each of which can control many daemons.

The daemons are all instructed to coordinate a packet-based attack against one or more victim systems.


## DDoS Attack Prevention:

### Buy more bandwidth:
the most basic step you can take to make your infrastructure DDoS resistant is to ensure that you have enough bandwidth to handle spikes in traffic that may be caused by malicious activity. But with the rise of amplification attacks, this is no longer practical. Instead, buying more bandwidth now raises the bar which attackers have to overcome before they can launch a successful DDoS attack.
Build redundancy into your infrastructure: spread your servers across multiple data centers with a good load balancing system to distribute traffic between them. If possible, these data centers should be in different countries, or at least in different regions of the same country. For this strategy to be truly effective, it’s necessary to ensure that the data centers are connected to different networks and that there are no obvious network bottlenecks or single points of failure on these networks.

### Configure your network hardware against DDoS attacks: 
There are a number of simple hardware configuration changes you can take to help prevent a DDoS attack. For example, configuring your firewall or router to drop incoming ICMP packets or block DNS responses from outside your network (by blocking UDP port 53) can help prevent certain DNS and ping-based volumetric attacks.

### Deploy anti-DDoS hardware and software modules: 
Your servers should be protected by network firewalls and more specialized web application firewalls, and you should probably use load balancers as well. Many hardware vendors now include software protection against DDoS protocol attacks such as SYN flood attacks, for example, by monitoring how many incomplete connections exist and flushing them when the number reaches a configurable threshold value.







