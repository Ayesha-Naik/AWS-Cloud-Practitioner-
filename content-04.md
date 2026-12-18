# AWS Cloud Practitioner — Notes

## Domain 2 | Class 4 | VPC (Virtual Private Cloud) aur EBS

---

# 1. VPC: Society ki Kahani

> **VPC (Virtual Private Cloud)** = AWS ke andar tumhara apna **isolated private network**. Tum khud us ka IP range, subnets, routes aur firewall decide karte ho.

**Analogy:** Ek society banti hai, request aati hai, aur jawab wapas jaata hai. Har cheez ka ek kaam hai:

| Society mein | AWS mein | Kaam |
|---|---|---|
| Society ki boundary wall | **VPC** | Apna private network (example: `10.0.0.0/16`) |
| Main gate | **Internet Gateway (IGW)** | VPC ko internet se jodta hai, aur **NAT** (public ⇄ private IP) yahin hota hai |
| Signboard (raasta batane wala) | **Route Table** | Batata hai traffic kis raaste se jaaye (`0.0.0.0/0 → IGW`) |
| Mohalla | **Subnet** | VPC ka chhota hissa, **ek AZ** ke andar (example: `10.0.1.0/24`) |
| Chowkidar | **Security Group (SG)** | Firewall, sirf allowed ports ko andar aane deta hai |
| Ghar ka address | **ENI (Network Interface)** | Server ka network card, jis ka private IP hota hai (example: `10.0.1.50`) |
| Ghar mein rehne wala | **EC2 instance** | Asli server jo requests sambhalta hai |
| Duniya ko dikhne wala address | **Elastic IP (EIP)** | **Fixed public IP**, gate isse private IP se map karta hai |

## 1.1 Society banane ka tareeqa (step by step)

| Step | Tool | Kaam | Kis se judta hai |
|---|---|---|---|
| 1 | `aws_vpc` | Society ki boundary, CIDR `10.0.0.0/16` | Ye sab ki buniyad hai |
| 2 | `aws_internet_gateway` | Bahar ki duniya ke liye main gate | VPC se (`vpc_id`) |
| 3 | `aws_route_table` | Rule: `0.0.0.0/0 → IGW` | VPC aur IGW se |
| 4 | `aws_subnet` | Society ke andar ek mohalla | VPC se (`vpc_id`) |
| 5 | Route table association | Mohalle ko signboard se jodna | Subnet aur route table |
| 6 | `aws_security_group` | Chowkidar, sirf **22, 80, 443** andar aane de | VPC se (`vpc_id`) |
| 7 | `aws_network_interface` | Ghar ka address `10.0.1.50`, SG yahin lagta hai | Subnet aur SG |
| 8 | `aws_instance` | Asli server, `user_data` se Apache install | ENI se (`network_interface_id`) |
| 9 | `aws_eip` | Fixed public IP, gate isse `10.0.1.50` se map karta hai | ENI se. IGW aur instance ke **baad** banta hai |

> Ye format **Terraform** (Infrastructure as Code) ka hai: tum code likh kar poora network banate ho. Exam mein code nahi aata, bas **concept** aur **order** samajhna hai.

## 1.2 Har tool ka detail

### Internet Gateway (main gate)

**VPC ko internet se jodta hai.** NAT (public ⇄ private IP) yahin hota hai.

    resource "aws_internet_gateway" "gw" {
      vpc_id = aws_vpc.prod-vpc.id
    }

### Subnet (mohalla)

**VPC ka chhota hissa: 256 addresses, ek AZ mein.**

    resource "aws_subnet" "subnet-1" {
      vpc_id            = aws_vpc.prod-vpc.id
      cidr_block        = "10.0.1.0/24"
      availability_zone = "us-east-1a"
    }

- `/24` = 256 addresses (AWS har subnet mein **5 addresses khud rakhta hai**, to 251 use hote hain).
- Subnet **sirf ek AZ** mein hota hai. High availability ke liye alag AZs mein alag subnets banao.

### Security Group (chowkidar)

**Firewall. Jawab bahar jaane deta hai (stateful).**

    resource "aws_security_group" "allow_web" {
      vpc_id = aws_vpc.prod-vpc.id
      ingress { from_port = 80 ... }   # +443, 22
      egress  { protocol = "-1" ... }
    }

| Port | Kis ke liye |
|---|---|
| **22** | SSH (server mein login) |
| **80** | HTTP (website) |
| **443** | HTTPS (secure website) |

> **Security angle:** Port 22 ko `0.0.0.0/0` (poori duniya) par mat kholo. SSH sirf apni IP par allow karo.

### Server (ghar mein rehne wala)

**Asli server. `user_data` se Apache install hota hai.**

    resource "aws_instance" "web-server-instance" {
      instance_type = "t3.micro"
      primary_network_interface {
        network_interface_id = aws_network_interface.web-server-nic.id
      }
      user_data = "...install apache2..."
    }

- **`user_data`** = server pehli baar start hote hi jo script chalata hai (yahan Apache install).
- Server ko ENI ke zariye network milta hai. SG bhi ENI par lagta hai.

### Elastic IP (public address)

**Fixed public IP. Gate isse `10.0.1.50` se map karta hai.**

    resource "aws_eip" "one" {
      network_interface         = aws_network_interface.web-server-nic.id
      associate_with_private_ip = "10.0.1.50"
      depends_on = [aws_internet_gateway.gw, aws_instance.web-server-instance]
    }

- `depends_on` ka matlab: EIP tab banega jab **IGW aur instance pehle ban chuke hon**.

## 1.3 Request ka poora safar

### Inbound (request andar aayi)

**Internet → IGW → Subnet → Guard (SG) → EC2**

1. Tum browser se **EIP** par request bhejte ho.
2. **IGW** translation karta hai: **EIP (public) → `10.0.1.50` (private)**.
3. Request subnet mein aati hai.
4. **Security Group** check karta hai: port 80 allowed hai to andar jaane deta hai.
5. **EC2 (Apache)** ko request milti hai.

### Outbound (jawab wapas)

**EC2 → Guard → Subnet → Route table → IGW → Internet**

1. EC2 jawab bhejta hai. SG **stateful** hai, to jawab ke liye alag rule nahi chahiye.
2. **Route table** ka rule: `0.0.0.0/0 → igw` (bahar jaana ho to gate se).
3. **IGW** ulta translation karta hai: **`10.0.1.50` → EIP (public)**.
4. Jawab internet se tumhare browser tak pohanch jata hai.

## 1.4 Yaad rakho

- Subnet tab **public** banta hai jab uske route table mein **`0.0.0.0/0 → IGW`** ho. Ye route na ho to subnet **private** hai.
- **Public IP ↔ Private IP ka NAT** Internet Gateway par hota hai.
- Security Group **stateful** hai (jawab khud jaata hai). NACL **stateless** hai.
- Security Group **ENI (instance)** par lagta hai, NACL **subnet** par.
- Subnet **ek AZ** mein hota hai, VPC poore **Region** mein.

---

# 2. Block aur Object Storage, EBS

> **Block storage** = **hard disk jaisa** (OS aur database ke liye). **Object storage** = files **objects** ki shakal mein (**S3**).

**Is topic ke hisse:**
- Introduction to block and object storage mechanism
- Introduction to Elastic Block Store (EBS)
- Instance Store volumes

| | **Block Storage (EBS)** | **Object Storage (S3)** |
|---|---|---|
| Kaisa hai | Hard disk jaisa | Files objects ki tarah |
| Kis ke liye | OS, database | Files, backups, images |
| Kaise use hota hai | Server se **attach** hota hai | Internet / API se access |

## 2.1 EBS (Elastic Block Store)

> **EBS** = EC2 ke liye **persistent** block storage. **Instance band ho jaye to bhi data bacha rehta hai.**

- EBS volume **ek AZ ke andar** hota hai.
- **Snapshot** se backup lete hain. Snapshot se naya volume dusre AZ ya Region mein bhi bana sakte ho.

## 2.2 Instance Store

> **Instance Store** = server ke **physical hardware se juda temporary storage.** **Instance stop ya terminate hone par data chala jaata hai.**

- **Bohot tez**, lekin **ephemeral** (temporary).
- Isi liye important data kabhi sirf instance store par mat rakho.

## 2.3 EBS vs Instance Store

| | **EBS** | **Instance Store** |
|---|---|---|
| Data | **Persistent** | **Temporary (ephemeral)** |
| Instance stop / terminate | Data bacha rehta hai | **Data gaya** |
| Speed | Achhi | Bohot tez |
| Backup | **Snapshot** se | Khud karna padta hai |
| Location | Ek AZ ke andar | Server ke hardware par |

> **Exam tip:** Sawal mein **"temporary data"** likha ho to **Instance Store**. **"Persistent"** likha ho to **EBS**.

> **Security angle:** EBS volumes ko **encrypt** karo, kyunke snapshots mein bhi poora data hota hai.

---

# Quick Revision

| Topic | One line |
|---|---|
| VPC | AWS ke andar apna isolated private network |
| Internet Gateway | Main gate, VPC ko internet se jodta hai, NAT yahin hota hai |
| Route Table | Signboard, `0.0.0.0/0 → IGW` se subnet public banta hai |
| Subnet | VPC ka chhota hissa, ek AZ mein (`/24` = 256 addresses) |
| Security Group | Chowkidar, stateful, ports 22 / 80 / 443 |
| ENI | Server ka network card aur private IP |
| Elastic IP | Fixed public IP, IGW isse private IP se map karta hai |
| Request flow | Internet → IGW → Subnet → SG → EC2 |
| Jawab flow | EC2 → SG → Subnet → Route table → IGW → Internet |
| Block storage | Hard disk jaisa (EBS) |
| Object storage | Files objects ki tarah (S3) |
| EBS | Persistent, ek AZ mein, snapshot se backup |
| Instance Store | Tez, lekin stop ya terminate par data gaya |
