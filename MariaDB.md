# MariaDB Server
MariaDB Server is one of the most popular database servers in the world. It’s made by the original developers of MySQL and guaranteed to stay open source. Notable users include Wikipedia, WordPress.com and Google.
MariaDB turns data into structured information in a wide array of applications, ranging from banking to websites. Originally designed as enhanced, drop-in replacement for MySQL, MariaDB is used because it is fast, scalable and robust, with a rich ecosystem of storage engines, plugins and many other tools make it very versatile for a wide variety of use cases.

# SECURITY ISSUES IN MariaDB
MySQL  does  not  support  database  encryption but the encryption can be done at applications level and has provided many inbuilt methods. This is a  challenge  for  MariaDB  because  it  is  a  fork of MySQL. 

Although, the enterprise version of MariaDB provides data-at-rest encryption, which is encryption of the data stored on physical disks. The encryption provides no additional protection against  threats caused  by  authorized  database  users. 
Specifically, SQL injections aren’t prevented. 

## SQL INJECTION ATTACK

One of the most common attacks on MariaDB is SQL injection attack.
Opportunities for SQL injection typically occur on users entering data like a username, and the code logic failing to evaluate this input. The Code, instead, allows an attacker to insert a MariaDB statement, which will run on the database

## INJECTION ATTACK SOLUTIONS
A good way to combat this attack could be to use regular expressions to perform validation through pattern matching. For instance, the code below uses regular expression to check for just the right username and nothing else.

### 1. Validate User Inputs: 
A common first step to preventing SQL injection attacks is validating user inputs. First, identify the essential SQL statements and establish a whitelist for all valid SQL statements, leaving invalidated statements out of the query. This process is known as input validation or query redesign.

While this action alone won’t stop SQLi attackers, it is an added barrier to a common fact-finding tactic for SQL injection attacks.

### 2. Use whitelists, not blacklists:
Don’t filter user input based on blacklists. A clever attacker will almost always find a way to circumvent your blacklist. If possible, verify and filter user input using strict whitelists only.

### 3.  Scan regularly (with Acunetix): 
SQL Injections may be introduced by your developers or through external libraries/modules/software. You should regularly scan your web applications using a web vulnerability scanner such as Acunetix. If you use Jenkins, you should install the Acunetix plugin to automatically scan every build.

### 4. Actively Manage Patches And Updates: 
For SQLi purposes, this means keeping all web application software components, including database server software, frameworks, libraries, plug-ins, and web server software, up to date. 

### 5. Raise Virtual Or Physical Firewalls: 
Firewalls today, including NGFW and FWaaS offerings, have both a comprehensive set of default rules and the ease to change configurations as needed. If a patch or update has yet to be released, WAFs can be handy.

# DATA ENCRYPTION

Encryption is a process that encodes a message or file so that it can be only be read by certain people. Encryption uses an algorithm to scramble, or encrypt, data and then uses a key for the receiving party to unscramble the information.

Encryption is one of the most important security features to keep data as secure as possible. 

Depending on the data that are being handled, not always it is a must but organizations should  at least consider it as a security improvement. 
It is actually recommended to avoid data theft or unauthorized access. 

## ECRYPTION PROBLEM IN MariaDB

With  the  advancement  of  cluster  computing, MariaDB was updated in its later releases to provide shared data storage environment for clusters. 

But by default, Galera Cluster replicates data between each node without encrypting it. So this becomes a security issue. 

## ENCRYPTION PROBLEM SOLUTION

### Encryption at Rest: 
In At-rest encryption means the data-at-rest like data files and logs are encrypted on the disk, makes it almost impossible for someone to access or steal a hard disk and get access to the original data (provided that the key is secured and not stored locally).

### Data-at-Rest Encryption:
Also known as Transparent Data Encryption (TDE), is supported in MariaDB 10.1 and later.

**For MariaDB, the following MariaDB components can be encrypted at-rest:**

-InnoDB data file (shared tablespace or individual tablespace, e.g, *.ibd and ibdata1)

-Aria data and index files.

-Undo/redo logs (InnoDB log files, e.g, ib_logfile0 and ib_logfile1).

-Binary/relay logs.

-Temporary files and tables.

# CONCLUSION

The biggest security concerns for using MariaDB are related to data-in-motion encryption and attacks from authorized users such as SQL injections.

We explored how security can be insured for data-at-rest for MariaDB and the possible defenses against SQL attacks on a MariaDB server.








 

