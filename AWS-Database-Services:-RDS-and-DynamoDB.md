
# 🗃️ AWS Database Services: RDS and DynamoDB

AWS offers powerful, scalable, and fully managed database services to handle both **relational** and **non-relational** workloads. In this section, we’ll cover **Amazon RDS** and **Amazon DynamoDB**, the two most widely used AWS database options.

---

## 🧮 Amazon RDS (Relational Database Service)

**Amazon RDS** is a managed service for traditional **SQL-based relational databases** like:

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- SQL Server
- Amazon Aurora (AWS’s own high-performance engine)

### Key Features
- Fully managed (automatic backups, patching, failover)
- Multi-AZ deployments for high availability
- Read replicas for scaling read-heavy apps
- Works with existing tools like `psql` and `MySQL Workbench`

### Use Cases
- Web or mobile app databases
- ERP, CRM, and business applications
- Reporting and analytics with SQL

> 💡 Free Tier: 750 hours/month of db.t2.micro or db.t3.micro + 20 GB storage

---

## 🧾 Amazon DynamoDB

**DynamoDB** is a fully managed **NoSQL database** designed for **fast and predictable performance at any scale**. It stores data as key-value and document-based tables.

### Key Features
- Millisecond latency at any scale
- Built-in security, backups, and caching (DAX)
- Serverless: no infrastructure to manage
- Autoscaling read/write throughput

### Use Cases
- Serverless applications
- Shopping carts, gaming leaderboards
- IoT devices and mobile app backends
- High-speed lookups and event-driven apps

> 💡 Free Tier: 25 GB of storage and up to 200M requests/month

---

## 🔍 RDS vs. DynamoDB

| Feature          | Amazon RDS                      | Amazon DynamoDB                    |
|------------------|----------------------------------|------------------------------------|
| Data Model       | Relational (tables, rows, SQL)   | NoSQL (key-value, document)        |
| Scalability      | Manual or read replicas          | Automatic and seamless             |
| Use Case         | Traditional apps, SQL-heavy      | High-speed NoSQL apps              |
| Management       | Managed but with EC2-like config | Fully serverless                   |
| Query Language   | SQL                              | DynamoDB API (no SQL)              |

---

## 🧠 Tips

- Use **RDS** for apps needing complex queries, joins, or transactions
- Use **DynamoDB** when speed, scale, and simplicity are more important than relational integrity
- Start with DynamoDB for serverless apps with high request volume

---

## 🔗 Helpful Links

- [Amazon RDS Documentation](https://docs.aws.amazon.com/rds/)
- [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/dynamodb/)
- [AWS Database Services](https://aws.amazon.com/products/databases/)
- [DynamoDB Best Practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)

---

## 📚 Sources

- [AWS Database Options](https://aws.amazon.com/nosql/)
- [AWS RDS Overview](https://aws.amazon.com/rds/)
- [AWS DynamoDB Overview](https://aws.amazon.com/dynamodb/)