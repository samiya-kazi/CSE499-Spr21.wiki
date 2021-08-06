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

### Hash Injections:

MongoDB suffers from hash attacks. Though hash injections are not dangerous as SQLinjection. But they can attempt authentication bypass, DOS attacks and data leakage attacks. MongoDB Railscode is vulnerable to hash injections. There is a function param: [value] which does not check that whether it isa string or something else. This ﬂaw is used for hash injections.

### Clear text data:

MongoDB data ﬁle are stored as clear text. No encryption mechanism is applied to encrypt the data. If any unauthorized user get access to the database, can gain access over the valuable information very easily. In order to avoid this kind of security fears encryption algorithms must be applied to the sensitive information. Other than that access level for the database must be assigned and ﬁle system permissions must be implemented.

### Fast Password Hashing:

MD5 is a fast password hashing algorithm. This means brute forcing passwords will also become fast. Now a days processing becomes faster due to GPU processors. Fast hashing algorithms are not suitable for password hash calculation. Algorithms like bcrypt or scrypt should be implemented which are slowing processing. The will prevent passwords from brute force attacks.

### Salt Reuse:

The salt used while calculating hash of the password is “mongo”. This remains same for all the users. This causes a problem of hash collisions, which can add beneﬁt to the hackers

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


### Remove User: 
Another problematic function is removeUser which just take one parameter that is user name andremove that user. This should also check that authorized user is doing the operation or not.


### Database Wide Constraints:
We can implement a database wide constraint that won’t allow arbitrary JavaScript expression to be ran. By using a mongod.conf file we can set the javascriptEnabled property to false such as-

![image](https://user-images.githubusercontent.com/60611235/116786318-c8d7e680-aabf-11eb-9128-a70066541ef4.png)











