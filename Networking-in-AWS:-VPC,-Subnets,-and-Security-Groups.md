
# 🌐 Networking in AWS: VPC, Subnets, and Security Groups

In AWS, **networking is foundational** to everything you deploy. Understanding how resources communicate securely and privately is critical. This section explains the essential networking building blocks: **VPCs, Subnets, and Security Groups**.

---

## 🌍 What is a VPC?

A **VPC (Virtual Private Cloud)** is a **logically isolated network** within the AWS cloud. You can think of it as your **own private data center in the cloud**, with full control over IP ranges, routing tables, and gateways.

> 📌 Every AWS account comes with a default VPC, but you can (and should) create custom ones for real projects.

### Key Features of a VPC:
- Define your own **IPv4/IPv6 ranges**
- Add **subnets** (public/private)
- Configure **routing** and **firewalls**
- Use **NAT gateways**, **VPN**, and **Peering**

---

## 📦 What is a Subnet?

Subnets divide a VPC’s IP range into smaller pieces. They are used to isolate resources and control access.

- **Public Subnet**: Can be accessed from the internet (e.g., web servers)
- **Private Subnet**: Internal access only (e.g., databases, backend services)

> 📌 Example: A 10.0.0.0/16 VPC might have a public subnet 10.0.1.0/24 and a private subnet 10.0.2.0/24.

---

## 🔐 What is a Security Group?

A **Security Group** acts like a **virtual firewall** for your instances. It controls **inbound and outbound traffic** based on IP, port, and protocol.

### Example Rules:
- Allow SSH (`port 22`) from your IP
- Allow HTTP (`port 80`) from the world
- Deny everything else by default

> ✅ Security groups are **stateful** — if you allow inbound, the corresponding outbound is automatically allowed.

---

## 🧱 How They Work Together

| Component        | Purpose                                  |
|------------------|------------------------------------------|
| VPC              | Defines the entire network boundary      |
| Subnet           | Splits the VPC for public/private access |
| Security Group   | Filters traffic for each resource        |

---

## 🛡️ Best Practices

- Use **multiple Availability Zones** for redundancy
- Keep **databases in private subnets**
- Restrict access to ports like SSH or RDP to known IPs
- Enable **VPC Flow Logs** for monitoring traffic

---

## 🔗 Helpful Links

- [VPC Overview](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Security Groups Guide](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
- [AWS Subnet Calculator](https://cidr.xyz/)

---

## 📚 Sources

- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/)
- [Networking & Content Delivery](https://aws.amazon.com/products/networking/)
