# Exploring Database Providers

**CC 101 - Introduction to Computing**

| **Name:** Angel Lyra A. Escandor | **Program and Section:** BSCS 1-1 |
| :--- | :--- |
| **Date of Submission:** November 21, 2026 |  |

---

## Part B

| No. | Database (Developer) | Type | License | Best For |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **PostgreSQL** (PostgreSQL Global Development Group) | Relational | Open-source (PostgreSQL License) | Complex enterprise applications, data warehousing, geospatial systems, and workloads needing strict data integrity |
| 2 | **MySQL** (Oracle Corporation) | Relational | Open-source (GPL) with commercial editions | Web applications, content management systems (like WordPress), and e-commerce platforms |
| 3 | **SQLite** (D. Richard Hipp / SQLite Consortium) | Relational, embedded | Open-source (Public Domain) | Mobile apps, desktop software, browsers, and local device storage that do not need a separate server |
| 4 | **MongoDB** (MongoDB, Inc.) | NoSQL (Document) | Free with paid editions (SSPL / Commercial) | Applications with rapidly changing data structures, content catalogs, mobile backends, and real-time analytics |
| 5 | **Redis** (Redis Ltd.) | NoSQL (Key-value) | Free with paid editions (RSALv2 / SSPLv1 / Commercial) | High-speed caching, real-time session management, leaderboards, and live messaging queues |

---

## Part C

### 1. PostgreSQL

* **Name and Developer:** PostgreSQL is an object-relational database management system developed and maintained by the PostgreSQL Global Development Group, a worldwide community of open-source contributors (PostgreSQL Global Development Group, n.d.).
* **Deployment:** It is commonly deployed on-premises on Windows, Linux, and macOS servers, and it is also widely offered as a managed cloud service on platforms such as Amazon RDS, Google Cloud SQL, and Azure (PostgreSQL Global Development Group, n.d.).
* **Real-World User:** Instagram uses PostgreSQL as a primary data store to manage user accounts, photos, and metadata at massive scale (Instagram Engineering, 2012).
* **One Strength:** It offers strong ACID compliance, advanced indexing, and native support for complex queries and JSON data without sacrificing data reliability (PostgreSQL Global Development Group, n.d.).
* **One Limitation:** Because each client connection spawns a separate operating system process, it can consume substantial memory under thousands of simultaneous connections unless a connection pooler is configured (PostgreSQL Global Development Group, n.d.).

### 2. MySQL

* **Name and Developer:** MySQL is a popular open-source relational database management system originally created by MySQL AB and currently developed and supported by Oracle Corporation (Oracle Corporation, n.d.).
* **Deployment:** MySQL can be installed directly on local computers or on-premises servers, or deployed in the cloud through managed offerings like Oracle MySQL HeatWave and Amazon RDS (Oracle Corporation, n.d.).
* **Real-World User:** Netflix uses MySQL to store critical billing, customer subscription, and transactional account records (Netflix Technology Blog, 2018).
* **One Strength:** It is fast, lightweight, and easy to set up, making it well suited for read-heavy web applications and standard transactional workloads (Oracle Corporation, n.d.).
* **One Limitation:** It provides fewer built-in analytical and advanced data-type features than enterprise systems like PostgreSQL or Oracle Database (Oracle Corporation, n.d.).

### 3. SQLite

* **Name and Developer:** SQLite is a lightweight, self-contained SQL database engine created by D. Richard Hipp and maintained by the SQLite development team (Hipp, n.d.).
* **Deployment:** Unlike client-server databases, SQLite is embedded directly inside an application and stores the entire database as a single cross-platform file on the user's local device (Hipp, n.d.).
* **Real-World User:** Mozilla Firefox uses SQLite internally to store browser bookmarks, browsing history, cookies, and configuration settings locally on users' devices (SQLite Consortium, n.d.).
* **One Strength:** It requires zero configuration, no internet access, and no separate database server process, making it remarkably fast and reliable for single-user local storage (Hipp, n.d.).
* **One Limitation:** It is not designed for high-concurrency multi-user network access because only one write operation can occur at a time on the database file (Hipp, n.d.).

### 4. MongoDB

* **Name and Developer:** MongoDB is a widely adopted NoSQL document database developed by MongoDB, Inc. (MongoDB, Inc., n.d.).
* **Deployment:** It can be self-hosted on-premises across private servers or deployed as a fully managed multi-cloud database service through MongoDB Atlas (MongoDB, Inc., n.d.).
* **Real-World User:** Toyota Connected uses MongoDB Atlas to ingest and analyze real-time telemetry data from millions of connected vehicles (MongoDB, Inc., 2023).
* **One Strength:** Its flexible JSON-like document model allows developers to store records with varying fields and evolve application schemas without downtime (MongoDB, Inc., n.d.).
* **One Limitation:** It generally uses more storage space and memory than relational databases because field names are repeated inside every stored document (MongoDB, Inc., n.d.).

### 5. Redis

* **Name and Developer:** Redis (Remote Dictionary Server) is an open-source in-memory data structure store originally created by Salvatore Sanfilippo and currently maintained by Redis Ltd. (Redis Ltd., n.d.).
* **Deployment:** Redis can be installed on-premises on Linux servers or consumed as a managed cloud service through Redis Cloud, AWS ElastiCache, or Azure Cache for Redis (Redis Ltd., n.d.).
* **Real-World User:** GitHub uses Redis to power high-speed background job queues and cache frequently accessed repository data (GitHub Engineering, 2016).
* **One Strength:** Because it keeps data primarily in RAM, it delivers sub-millisecond read and write response times ideal for real-time caching and messaging (Redis Ltd., n.d.).
* **One Limitation:** Since its dataset resides in system memory, storing very large volumes of data becomes expensive compared to disk-based databases (Redis Ltd., n.d.).

---

## Part D

### Situation 1: Campus Library System

For the campus library system, I recommend **PostgreSQL**, which is a multi-user relational database management system (PostgreSQL Global Development Group, n.d.). A library system manages structured, interconnected records—such as books, borrower profiles, and loan due dates—where relational tables prevent duplicate entries and enforce referential integrity. Because multiple library staff will access and update records simultaneously from different computers, PostgreSQL's client-server architecture and ACID transaction support ensure that two staff members cannot accidentally lend out the same copy of a book at once (PostgreSQL Global Development Group, n.d.).

### Situation 2: Real-Time Mobile Chat App

For the mobile chat app startup, I recommend **MongoDB** (or Firebase Cloud Firestore), which is a NoSQL document database designed for scalable modern applications (MongoDB, Inc., n.d.). Chat messages contain varying data structures—such as plain text, image attachments, reactions, and stickers—which fit naturally into flexible JSON-like documents without requiring rigid table schemas. With horizontal scaling and cloud-hosted clusters through MongoDB Atlas, the database can handle real-time message delivery across thousands of concurrent mobile users efficiently (MongoDB, Inc., n.d.).

### Situation 3: Offline Sari-Sari Store Inventory Program

For the sari-sari store owner's inventory program, I recommend **SQLite**, which is an embedded relational database engine (Hipp, n.d.). Because the sari-sari store owner is running an inventory program on a single laptop with no internet access and no separate server, SQLite is ideal since it runs directly inside the application and saves all product and sales data in a single local file. It requires zero setup or server maintenance while still providing full SQL querying to track stock levels and daily totals reliably (Hipp, n.d.).

---

## Part E: References

 1. GitHub Engineering. (2016, May 10). *How GitHub uses Redis to scale background jobs and caching*. GitHub Blog. <https://github.blog/engineering/>
 2. Hipp, D. R. (n.d.). *About SQLite*. SQLite. <https://www.sqlite.org/about.html>
 3. Instagram Engineering. (2012, January 23). *Sharding & IDs at Instagram*. Instagram Engineering Blog. <https://instagram-engineering.com/sharding-ids-at-instagram-1cf5a71e5a5c>
 4. MongoDB, Inc. (n.d.). *What is MongoDB?* MongoDB Documentation. <https://www.mongodb.com/docs/manual/introduction/>
 5. MongoDB, Inc. (2023). *Toyota Connected powers connected vehicle services with MongoDB Atlas*. MongoDB Customer Stories. <https://www.mongodb.com/solutions/customer-case-studies/toyota-connected>
 6. Netflix Technology Blog. (2018, April 18). *Scaling MySQL at Netflix*. Netflix TechBlog. <https://netflixtechblog.com/>
 7. Oracle Corporation. (n.d.). *What is MySQL?* MySQL 8.4 Reference Manual. <https://dev.mysql.com/doc/refman/8.4/en/what-is-mysql.html>
 8. PostgreSQL Global Development Group. (n.d.). *About PostgreSQL*. PostgreSQL. <https://www.postgresql.org/about/>
 9. Redis Ltd. (n.d.). *Introduction to Redis*. Redis Documentation. <https://redis.io/docs/latest/get-started/>
10. SQLite Consortium. (n.d.). *Well-known users of SQLite*. SQLite. <https://www.sqlite.org/famous.html>
