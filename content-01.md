# AWS Cloud Practitioner — Notes

## Class 1: Cloud Basics, Cloud Economics & Cloud Design

---

# 1. Cloud Basics

## 1.1 What is Cloud?

Socho tumhare ghar mein bijli aati hai. Tum apna power plant nahi lagate. Tum utility company se bijli lete ho, jitni zaroorat ho utni use karte ho, aur bill sirf use ki hui bijli ka dete ho. **Cloud computing bilkul isi tarah kaam karti hai.**

> **Cloud Computing** = the **on-demand delivery of IT resources** (servers, storage, databases, networking) over the **internet**, with **pay-as-you-go** pricing.

| Term | Matlab |
|---|---|
| **On-demand** | Jab zaroorat ho tab foran mil jaye, pehle se kharidna nahi |
| **Over the internet** | Resources kisi door ke data center mein hain, tum internet se use karte ho |
| **Pay-as-you-go** | Jitna use kiya, utna hi paisa |

**AWS (Amazon Web Services)** is a company that provides these cloud resources.

## 1.2 Who looks after what? (On-premises vs AWS Cloud)

**On-premises** = tumhara apna data center. Tum khud kharidte ho, banate ho aur sambhalte ho, sab kuch.

| Layer | On-premises | AWS Cloud |
|---|---|---|
| Your applications and data | You | You |
| Servers and storage | You | AWS |
| Networking | You | AWS |
| Building, power and cooling | You | AWS |

- **On-premises:** you buy, build and look after everything.
- **AWS Cloud:** AWS looks after the buildings, hardware and networking. You focus on your applications and data.

> **Security connection:** AWS cloud ki security **of the cloud** sambhalta hai (building, hardware). Data, access aur settings ki security **in the cloud** tumhari zimmedari hai. Isi ko **Shared Responsibility Model** kehte hain (aage detail mein).

## 1.3 The 6 Advantages of Cloud

| # | Advantage | Simple meaning |
|---|---|---|
| 1 | **Trade fixed expense for variable expense** | Pehle bada paisa lagane ki jagah, jitna use karo utna do |
| 2 | **Benefit from massive economies of scale** | AWS bohat saare customers ko serve karta hai, isliye bulk mein sasta padta hai aur kam price customers ko milti hai |
| 3 | **Stop guessing capacity** | Pehle andaza lagana parta tha ke kitne servers chahiye. Ab zaroorat ke hisaab se badhao ya ghatao |
| 4 | **Increase speed and agility** | Naye resources minutes mein mil jate hain, to experiment aur launch tez hota hai |
| 5 | **Stop spending money running and maintaining data centers** | Servers sambhalne ki jagah apni application par focus karo |
| 6 | **Go global in minutes** | App ko kayi Regions mein deploy karo, users ke qareeb |

## 1.4 Global Infrastructure: Region, AZ, Edge Location

| Term | Definition | Analogy |
|---|---|---|
| **Region** | A geographic area around the world where AWS has data centers | Ek shehar |
| **Availability Zone (AZ)** | A separate group of data centers inside a Region, with its **own power and networking** | Us shehar ke alag-alag mohalle, har ek ki apni bijli aur network |
| **Edge Location** | Smaller sites around the world that bring content **closer to users**, so it loads faster | Shehar ke qareeb choti dukan, taake saman jaldi mile |

- Har Region mein **kayi AZs** hote hain (zyada tar Regions mein 3 ya zyada).
- **High Availability:** agar ek AZ mein problem aaye, baaqi AZs chalte rehte hain aur tumhari app band nahi hoti.
- Example: AZ-B fail ho gaya, to traffic AZ-A aur AZ-C par chala gaya aur app chalti rahi.
- Edge locations **Amazon CloudFront** (CDN) use karta hai content ko users ke paas cache karne ke liye.

> **Exam tip:** Region chunte waqt 4 cheezein dekho: **compliance / data residency**, **latency** (users ke qareeb), **service availability** us Region mein, aur **pricing**.

---

# 2. AWS Cloud Economics

## 2.1 CapEx vs OpEx

| | **CapEx (Capital Expense)** | **OpEx (Operating Expense)** |
|---|---|---|
| Meaning | Big money spent **up front** on physical things like servers and buildings, **before** you use them | **Ongoing** money paid for what you use |
| Analogy | Ghar khareedna | Monthly utility bill |
| Cloud mein | On-premises ka model | Cloud ka model |

The cloud lets you **trade fixed expense (CapEx) for variable expense (OpEx).**

### Capacity: kitna kharidein?

Maan lo har mahine users alag aate hain. Teen tareeqe hain:

| Approach | Kya hota hai | Result |
|---|---|---|
| **Bought too much** | Sabse busy mahine ke hisaab se capacity khareedi | Saal ke zyada tar mahine **idle capacity** par paisa waste (example: 505 units waste) |
| **Bought too little** | Kam capacity khareedi | Busy mahine mein **users ko wapas bhejna** parta hai, yani business ka nuqsan |
| **AWS Cloud** | Capacity demand ke saath badhti aur ghat-ti hai | Sirf use kiye hue ka paisa (example: 695 units) aur kisi user ko wapas nahi bhejna parta |

## 2.2 TCO (Total Cost of Ownership)

> **TCO** means **every cost of owning something**, not just the price tag.

Ek server ki cost uski purchase price se zyada hoti hai. Hidden costs:

- Server hardware
- Power and cooling
- Data center space
- IT staff
- Network and security
- Maintenance and replacement

Sab costs jodo to on-premises ka total cloud se zyada nikalta hai (illustration: on-premises 120 vs AWS 70; numbers sirf samajhne ke liye hain). Isi liye sirf price tag nahi, **TCO** dekhna zaroori hai.

> **Tip:** **AWS Pricing Calculator** se kuch bhi banane se pehle AWS services ka monthly cost estimate kar sakte ho.

## 2.3 Cost Models (paise dene ke tareeqe)

| Model | Simple meaning |
|---|---|
| **Pay-as-you-go (On-Demand)** | No commitment. Pay only for what you use. |
| **Savings Plans / Reserved** | Commit to steady usage (1 or 3 years) for a **lower price**. |
| **Spot** | **Spare** AWS capacity at a **big discount**, but it can be **taken back**. |
| **Volume discounts** | The more you use, the **less each unit costs**. |
| **Free Tier** | Try some services **free**, within limits. |

### Kaun sa model kab?

| Situation | Best fit | Wajah |
|---|---|---|
| Naya app sirf testing ke liye | **Pay-as-you-go (On-Demand)** | Koi commitment nahi, kaam khatam to band |
| Database jo saalon 24/7 chalta hai | **Savings Plans / Reserved** | Usage steady hai, to lamba commitment karke sasta milta hai |
| Batch job jo pause aur restart ho sakti hai | **Spot** | Job ruk bhi jaye to koi masla nahi, to sasti spare capacity use karo |
| Data barhta hi ja raha hai | **Volume discounts** | Jitna zyada store, utna kam per-unit price |

> **Exam tips:**
> - Savings Plans / Reserved mein **up to ~72%** tak discount mil sakta hai, aur Spot mein **up to ~90%** tak.
> - Spot par **critical ya band na hone wali** workload mat chalao, kyunke AWS capacity wapas le sakta hai.

---

# 3. How Good Cloud Systems Are Designed

## 3.1 Scalability

> **Scalability** is the ability to **handle more work as you grow.** Iske do tareeqe hain.

| | **Scale up (Vertical)** | **Scale out (Horizontal)** |
|---|---|---|
| Kya karte hain | Ek hi server ko **bada** karte hain (zyada CPU, RAM) | **Aur servers add** karte hain jo kaam share karein |
| Analogy | Ek hi worker ko bohat taqatwar banana | Aur workers rakh lena |
| Limit | Ek server ki ek hadd hoti hai | Servers badhate ja sakte ho |

**Horizontal scaling means adding more servers to share the work. This is how the cloud usually grows.**

## 3.2 Elasticity

> **Elasticity** means resources **demand ke hisaab se khud badhte aur ghat-te hain**, yani busy time mein badhte aur quiet time mein wapas kam ho jate hain, taake sirf zaroorat ka paisa lage.

- **Scalability** = zyada kaam sambhalne ki salahiyat.
- **Elasticity** = us salahiyat ko **automatically** up aur down karna.

---

# Quick Revision

| Topic | One line |
|---|---|
| Cloud computing | On-demand IT resources over the internet, pay-as-you-go |
| On-premises vs AWS | On-prem mein tum sab sambhalte ho. AWS mein building, hardware aur network AWS ka, app aur data tumhara |
| 6 advantages | Fixed→variable expense, economies of scale, stop guessing capacity, speed and agility, no data center cost, go global in minutes |
| Region / AZ / Edge | Geographic area / separate data center groups inside a Region / sites close to users |
| High availability | Ek AZ fail ho to baaqi chalte rahein |
| CapEx vs OpEx | Up-front physical spend vs ongoing pay-for-use |
| TCO | Har chhupi hui cost ke saath poori cost |
| Cost models | On-Demand, Savings Plans/Reserved, Spot, Volume discounts, Free Tier |
| Scale up vs out | Server bada karna vs servers add karna |
| Elasticity | Demand ke saath automatic grow aur shrink |
