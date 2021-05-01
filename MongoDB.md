# MongoDB

MongoDB is a document-oriented NoSQL database used for high volume data storage. Instead of using tables and rows as in the traditional relational databases, MongoDB makes use of collections and documents. 

Documents consist of key-value pairs which are the basic unit of data in MongoDB. Collections contain sets of documents and function which is the equivalent of relational database tables. 

MongoDB is a database which came into light around the mid-2000s.

# Why Use MongoDB?

Companies and development teams of all sizes use MongoDB because:

-The document data model is a powerful way to store and retrieve data that allows developers to move fast.

-MongoDB’s horizontal, scale-out architecture can support huge volumes of both data and traffic.

-MongoDB has a great user experience for developers who can install MongoDB and start writing code immediately.

-Support rapid iterative development.

-Evolve the type of deployment as the business changes.

## MongoDB has it’s disadvantages as well.

## Authentication

By default the DB installs with NO password credentials. Reading the MongoDB manual, the MongoDB developers have to entirely take into consideration security. It then lies in the hands of the application developers and runs it in a trusted environment. Authentication is disabled by default.

## Authorization

Authorization is disabled by default in MongoDB. This implies that any created user has read-only access to the entire database. That essentially means that once you have a user, you have provided access by default to everything stored in the database. It provides authorization on a per-database level by using a role-based access control approach.

Also, a user with access to the Admin database has read/write access to just everything. There is no granularity, and by default there is no Admin password therefore by default we have access to everything.

## Common Attacks on MongoDB

### Injection Attacks:

The MongoDB API expects BSON (Binary JSON) calls, and includes a secure BSON query assembly tool. However, un-serialized JSON and JavaScript expressions are permitted in several alternative query parameters.

### JavaScript Injections:

JavaScript enables complicated transactions and queries on the database engine. Passing unsanitized/unresolved user input to these queries might allow for injection of arbitrary JavaScript code, which could result in illegal data extraction or alteration. 

### Tautologies: 

These attacks allow bypassing authentication or access mechanisms by injecting code in conditional statements, thereby generating expressions that are always true (tautologies). Attackers can exploit this to log in to the system without appropriate credentials.

![image](https://user-images.githubusercontent.com/60611235/116786309-afcf3580-aabf-11eb-994d-051178e3dacc.png)

### Origin violation:

HTTP REST APIs are a popular module in NoSQL databases; such as it is in Mongo however, they instigate a new type of exposure that permits attacks on database from another domain.

In cross-origin attacks, attackers exploit legitimate users and their Web browsers to perform an unwanted action.

### Secure Coding Practices:

Developers must choose the latest available versions of these rapidly developing and young databases. 
For instance, the initial versions of the popular MongoDB were insecure by design on several levels, leading to lethal injection attacks while the latest versions have been strengthened on the security front.

## How to Prevent Injection Attacks

### Input Validation:

As with SQL Injections, un-sanitized user inputs must be avoided in application code while building database queries. 
All user inputs must be validated to ensure that malicious values are not used.

### Least Privilege Policy:

As a rule, in web application security, the principle of least privilege must be followed. This way, the reach of attackers, in case of successful attacks, can be limited.

### Database Wide Constraints:
We can implement a database wide constraint that won’t allow arbitrary JavaScript expression to be ran. By using a mongod.conf file we can set the javascriptEnabled property to false such as-

![image](https://user-images.githubusercontent.com/60611235/116786318-c8d7e680-aabf-11eb-9128-a70066541ef4.png)











