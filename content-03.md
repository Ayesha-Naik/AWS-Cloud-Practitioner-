# AWS Cloud Practitioner — Notes

## Domain 2 | Class 3: AWS Core Services & Security

---

# 1. Global Infrastructure

> **Region** = ek geographic area (example: `us-east-1`). Har Region mein **multiple Availability Zones (AZ)** hote hain (kam az kam 2, zyada tar Regions mein 3+), jo alag-alag data centers hain. **Edge Locations** CloudFront (CDN) ke liye hain, content ko user ke qareeb cache karne ke liye.

**Analogy:** Region = shehar. AZ = us shehar ke alag mohalle, jinki bijli alag hai. Ek mohalla band ho to doosra chalta rahe.

| Term | Matlab |
|---|---|
| **Region** | Duniya ka ek geographic area jahan AWS ke data centers hain |
| **Availability Zone (AZ)** | Region ke andar alag data center(s), alag power aur networking |
| **Edge Location** | CloudFront ka cache point, user ke qareeb, taake content jaldi load ho |

**Yaad rakho:**
- **Multi-AZ = High Availability**
- Region choose karte waqt: **latency, cost, compliance, service availability**
- **Edge Locations Regions se zyada hain**

---

# 2. Labs, SSH aur Key Authentication

> **SSH** se tum **remote Linux server ka terminal** chalate ho. Password ki jagah **key pair** use hota hai.

- **Public key** server par rehti hai.
- **Private key** (`.pem` file) sirf tumhare paas rehti hai.
- Private key **kisi ko mat do**, aur us par `chmod 400` lagao.

**Analogy:** Public key = taala jo darwaze par lagta hai. Private key = uski akeli chabi.

**Commands:**

    chmod 400 mykey.pem
    ssh -i mykey.pem ec2-user@<public-ip>

| Command | Kya karta hai |
|---|---|
| `chmod 400 mykey.pem` | Key file sirf owner ke liye **read-only** kar deta hai. Baaqi kisi ko access nahi. Agar permissions khuli hon to SSH key ko reject kar deta hai |
| `ssh -i mykey.pem ec2-user@<public-ip>` | `-i` se private key file batate hain, `ec2-user` login user hai, `<public-ip>` server ka public IP |

**Is topic ke hisse:**
- Setting up labs
- Setting up SSH client
- Overview of key based authentication
- Browser based SSH connection

**Yaad rakho:**
- **Key pair EC2 launch ke waqt banta hai**
- **Browser-based SSH (EC2 Instance Connect)** mein local client ki zaroorat nahi
- **Port 22 SSH ka hai**

> **Security angle:** Private key leak ho gayi to koi bhi tumhare server mein ja sakta hai. Isi liye key ko safe rakho aur kabhi GitHub par push mat karo.

---

# 3. EC2 aur Firewall (Security Group)

> **EC2 (Elastic Compute Cloud)** = AWS par **virtual server**.

**Launch karte waqt ye cheezein choose hoti hain:**

| Cheez | Matlab |
|---|---|
| **AMI** | OS image (server par kaunsa OS hoga) |
| **Instance type** | Server ki power (CPU / RAM) |
| **Key pair** | SSH login ke liye keys |
| **Storage** | Disk ka size |
| **Security group** | Firewall rules |

Website ke liye server par **httpd / nginx** install karo aur **HTML file** rakho.

**Commands (Apache httpd):**

    sudo yum install -y httpd
    sudo systemctl enable --now httpd
    echo '<h1>Hello AWS</h1>' | sudo tee /var/www/html/index.html

| Command | Kya karta hai |
|---|---|
| `sudo yum install -y httpd` | Apache web server install karta hai (`-y` = sab sawalon par automatic yes) |
| `sudo systemctl enable --now httpd` | Server ko abhi start karta hai **aur** reboot ke baad bhi khud start hone ke liye enable karta hai |
| `echo '<h1>Hello AWS</h1>' \| sudo tee /var/www/html/index.html` | Website ka pehla page `index.html` bana deta hai |

**Is topic ke hisse:**
- Launching first EC2 instance
- Creating first website on EC2
- Understanding basics of firewall

## Security Group

**Analogy:** Security Group = instance ka darban. Sirf wahi andar aayega jiska naam list (rule) mein hai.

**Yaad rakho:**
- Security Group: **stateful**, sirf **allow rules**
- Website ke liye **port 80 / 443** kholo, **SSH sirf apni IP par**
- Pehla lab **Default VPC** mein karo, **free tier** instance use karo (`t2.micro` / `t3.micro`)

> **Stateful** ka matlab: andar aane wali request allow ho to uska **jawab apne aap bahar jaa sakta hai**, alag rule nahi chahiye.

> **Exam tip:** Security Group mein by default **saari inbound traffic block** hoti hai aur **saari outbound allow**. SSH (port 22) ko `0.0.0.0/0` (poori duniya) par kholna security risk hai.

---

# 4. IAM, MFA aur Budgets (Account ko lock karo, bill dekho)

> **Root user ko daily use mat karo.** Pehle root par **MFA** lagao, phir ek **IAM user** banao jiske paas zaroorat jitni permissions hon (**least privilege**). **Budgets** mein alert set karo taake free tier se bahar jaane par email aa jaye.

**Is topic ke hisse:**
- Multi-Factor Authentication
- Creating our first IAM user
- AWS Budgets

| Term | Matlab |
|---|---|
| **MFA** | **Something you know** (password) + **something you have** (phone / authenticator app) |
| **Least privilege** | Sirf wahi permission do jo kaam ke liye chahiye |
| **AWS Budgets** | Cost limit set karo, limit ke qareeb ya upar jaane par **alert** milta hai |

**Yaad rakho:**
- MFA = something you know + something you have
- Least privilege: sirf wahi permission jo kaam ke liye chahiye
- **Budgets alert dega, bill rokega nahi**

## IAM Dashboard

IAM dashboard par do cheezein dekhni chahiye:

| Security recommendation | Matlab |
|---|---|
| **Root user has MFA** | Root account par multi-factor authentication on hai, isse account ki security barhti hai |
| **Root user has no active access keys** | Access keys root ki jagah **IAM user** ke saath attach karni chahiye, ye zyada safe hai |

**IAM resources (account mein kya kya hota hai):**

| Resource | Matlab |
|---|---|
| **Users** | Ek insaan ya application ki apni identity |
| **User groups** | Users ka group, permissions ek baar group ko do to sab ko mil jati hain |
| **Roles** | **Temporary** permissions jo koi user ya AWS service assume karti hai |
| **Policies** | JSON document jo batata hai kya allowed hai aur kya denied |
| **Identity providers** | Bahar ke login system (federation) ko AWS se jodna |

- **Account Alias:** Account ID ki jagah ek aasan naam, taake sign-in URL yaad rakhna aasan ho.
- **Sign-in URL for IAM users:** IAM users isi link se console mein login karte hain.

> **Security angle:** Root = account ki **sab se bari chabi**. Isko sirf rare kaamon ke liye use karo, MFA hamesha on rakho, aur root ki access keys kabhi mat banao.

---

# 5. VPC, Peering aur NACL (Apna private network)

> **VPC (Virtual Private Cloud)** = AWS ke andar tumhara apna **isolated network** (CIDR range, subnets, route tables, Internet Gateway).
> **VPC Peering** do VPCs ko **private tareeqe se** jodta hai.
> **NACL (Network ACL)** **subnet level ka firewall** hai.

**Analogy:** VPC = society ki boundary wall. Security Group = flat ka darban. NACL = society ka main gate.

**Is topic ke hisse:**
- Virtual Private Cloud (VPC)
- Overview of VPC Peering
- Network ACL

## Security Group vs NACL

| | **Security Group** | **NACL** |
|---|---|---|
| Level | **Instance** level | **Subnet** level |
| State | **Stateful** | **Stateless** |
| Rules | Sirf **allow** | **Allow + Deny** dono |
| Analogy | Flat ka darban | Society ka main gate |

> **Stateless** ka matlab: NACL **jawab wali traffic ko yaad nahi rakhta**, to inbound aur outbound dono ke rules alag likhne parte hain.

## VPC Peering

- Do VPCs ko private network se jodta hai (internet se guzre bagair).
- **Peering transitive nahi hoti:** A-B aur B-C peer hon to **A-C apne aap nahi banta**. A-C ke liye alag peering chahiye.

> **Exam tip:** Peering wale VPCs ki **CIDR ranges overlap nahi** honi chahiyen.

---

# Quick Revision

| Topic | One line |
|---|---|
| Region / AZ / Edge | Geographic area / us ke andar alag data centers / content cache karne wali sites |
| Multi-AZ | High availability |
| SSH | Remote Linux server ka terminal, port **22** |
| Key pair | Public key server par, private key (`.pem`) sirf tumhare paas, `chmod 400` |
| EC2 | AWS par virtual server (AMI, instance type, key pair, storage, security group) |
| Security Group | Instance level, **stateful**, sirf allow |
| Website ports | **80 / 443** open, SSH sirf apni IP par |
| Root user | Daily use nahi, MFA lagao, access keys mat banao |
| MFA | Something you know + something you have |
| Least privilege | Sirf zaroori permissions |
| AWS Budgets | Alert deta hai, bill rokta nahi |
| VPC | AWS ke andar apna isolated network |
| VPC Peering | Do VPCs ko private jodta hai, **transitive nahi** |
| NACL | Subnet level, **stateless**, allow + deny |
