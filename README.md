# Production-Grade AWS VPC Networking Project

This project demonstrates the design and implementation of a production-ready AWS Virtual Private Cloud (VPC) with carefully planned CIDR ranges, multiple subnet sizes, controlled internet access, and explicit routing. The goal is to build a network that is secure, scalable, auditable, and easy to understand — even for someone new to AWS.

Everything documented here is based directly on what was created in the AWS Console, not a theoretical design.

⸻

### Project Objectives
	•	Design a single VPC that can scale for long-term use
	•	Create subnets of different sizes based on workload needs
	•	Provide internet access only where required
	•	Enforce private isolation using routing (not security groups)
	•	Follow AWS and enterprise networking best practices

⸻

### High-Level Architecture Overview
	•	One VPC with CIDR 10.0.0.0/16
	•	Six subnets, each with a different CIDR size
	•	One Internet Gateway (IGW)
	•	Two custom route tables:
	•	Public route table (internet access enabled)
	•	Private route table (no internet access)
	•	Explicit subnet-to-route-table associations

⸻

## VPC Configuration
	•	VPC CIDR: 10.0.0.0/16
	•	Region: us-east-1 (N. Virginia)
	•	DNS Resolution: Enabled
	•	DNS Hostnames: Enabled

This CIDR provides 65,536 IP addresses, which is large enough to support current workloads and future expansion without redesign.

⸻

## Subnet Design

The subnets are designed from smallest to largest workloads, while still respecting CIDR boundary rules.

Subnet Name	Purpose	CIDR	Approx IPs	AZ
Admin	Bastion / Ops	10.0.16.0/24	~256	us-east-1f
Edge	Ingress / Load Balancers	10.0.18.0/23	~512	us-east-1e
Web	Web Tier	10.0.20.0/22	~1,024	us-east-1d
App	Application Tier	10.0.24.0/21	~2,048	us-east-1c
Platform	Containers / Tools	10.0.32.0/20	~4,096	us-east-1b
Shared	Large Internal Services	10.0.64.0/19	~8,192	us-east-1a

All subnets:
	•	Are inside 10.0.0.0/16
	•	Do not overlap
	•	Start on valid CIDR boundaries

### List of subnets and there creation 

<img width="1581" height="352" alt="Image" src="https://github.com/user-attachments/assets/eeeaceee-dc29-485c-b233-940d465ba989" />

<img width="1394" height="817" alt="Image" src="https://github.com/user-attachments/assets/88728938-0e33-456d-b5b3-b928f8aa4d45" />

<img width="1293" height="525" alt="Image" src="https://github.com/user-attachments/assets/bb7754f0-9449-463b-967c-4472839f6db4" />

<img width="1176" height="525" alt="Image" src="https://github.com/user-attachments/assets/46ec7b15-9ae9-4c53-bc20-5cb07b23cadc" />

<img width="1186" height="517" alt="Image" src="https://github.com/user-attachments/assets/2d7a94a3-b803-4ac1-a929-483e586fdf44" />

<img width="1180" height="506" alt="Image" src="https://github.com/user-attachments/assets/52c91735-a36d-4a39-963a-42fe0c0509b1" />

<img width="1198" height="561" alt="Image" src="https://github.com/user-attachments/assets/4629d9bb-046e-4943-a773-7e73162191e7" />

⸻

## Internet Gateway (IGW)
	•	IGW Name: sai-igw
	•	State: Attached to VPC

The Internet Gateway is attached to the VPC but does not automatically give internet access. Internet access is controlled entirely through route tables.

### Creating IGW

<img width="1414" height="284" alt="Image" src="https://github.com/user-attachments/assets/76c8d35b-5a06-4468-9d0d-05b9817fdb2f" />

### Attaching IGW to vpc 

<img width="1439" height="257" alt="Image" src="https://github.com/user-attachments/assets/12fcbb2f-9432-4598-a195-25dff1ad902e" />

<img width="1290" height="261" alt="Image" src="https://github.com/user-attachments/assets/9553a4d4-06c3-4bad-847b-cf3dfd4de86d" />

⸻

## Route Table Design

Public Route Table

Used by:
	•	Admin subnet
	•	Edge subnet

Routes:
	•	10.0.0.0/16 → local
	•	0.0.0.0/0 → Internet Gateway

This allows only Admin and Edge subnets to send traffic to the internet.


### Attaching IGW to Public routable to access World Wide Web

<img width="1649" height="388" alt="Image" src="https://github.com/user-attachments/assets/dff9f3c0-070f-4e7c-8509-be70d2540cb7" />


⸻

## Private Route Table

Used by:
	•	Web subnet
	•	App subnet
	•	Platform subnet
	•	Shared subnet

Routes:
	•	10.0.0.0/16 → local

There is no default route to the Internet Gateway, so these subnets are fully private.


### Creating private RT

<img width="1482" height="517" alt="Image" src="https://github.com/user-attachments/assets/69662c81-eb2e-4c3c-af7d-d7255cb02007" />

⸻

## Subnet-to-Route-Table Associations

Explicit associations are used to avoid accidental exposure:

Subnet	Route Table
Admin	Public RT
Edge	Public RT
Web	Private RT
App	Private RT
Platform	Private RT
Shared	Private RT

No subnet relies on the main route table.

### Thank accocating RT to public subnets so public subnets has WWW access 

<img width="1449" height="272" alt="Image" src="https://github.com/user-attachments/assets/c793703f-fea1-4051-87db-8e8565fd226e" />

<img width="1437" height="487" alt="Image" src="https://github.com/user-attachments/assets/0ad72e88-ad44-4e4f-8109-4f747a46d1a6" />


### Associating private subnets to RT

<img width="1456" height="420" alt="Image" src="https://github.com/user-attachments/assets/55b46b62-a102-42e4-9807-893bef13274f" />

<img width="1510" height="493" alt="Image" src="https://github.com/user-attachments/assets/03ad0787-f8ca-4ab8-84ee-234cd4e33eca" />


⸻

## Connectivity Validation

Internet Access Test (Public Subnet)

From an EC2 instance in the Admin subnet:
	•	Ping to public IP 3.238.251.67 → SUCCESS
	•	Confirms:
	•	IGW is attached
	•	Public route table is working
	•	Subnet has outbound internet access


### Created 3 T2 nano instances which are 2 public and 1 private instance to check the connectivity

List of instances

<img width="1619" height="168" alt="Image" src="https://github.com/user-attachments/assets/400baa17-ef47-4252-b5d2-9f34c6319380" />

### Connection test from Admin to Edge(Public - Public)


<img width="440" height="205" alt="Image" src="https://github.com/user-attachments/assets/d479621c-1d8b-4b42-98d0-c9a2ca712a9f" />


⸻

## Internal-Only Access Test (Private Subnet)

From the same Admin instance:
	•	Ping to private IP 10.0.23.77 (Web subnet) → FAILED

This behavior confirms:
	•	Private subnet has no internet route
	•	Traffic is correctly restricted by routing design

### Connection test from Admin to Web(Public - Private)


<img width="443" height="163" alt="Image" src="https://github.com/user-attachments/assets/68ca838f-2911-425a-ba8a-257f1ed15625" />

⸻

Why This Design Is Secure
	•	Internet access is granted only via route tables
	•	Private subnets cannot accidentally access the internet
	•	Even if an instance is misconfigured, routing still protects the network
	•	Clear separation of responsibilities by subnet tier

⸻

## Failure Scenarios Explained

What if the IGW is detached?
	•	All internet access stops immediately
	•	Internal VPC communication still works

What if a private subnet is attached to the public route table?
	•	That subnet instantly becomes public
	•	This is why explicit associations are critical

Why CIDR alignment matters

Starting a /19 or /20 at the wrong IP causes overlap and AWS rejects it. CIDR math must always respect binary boundaries.

⸻

How This Design Scales
	•	Large unused IP space remains in the VPC
	•	New subnets can be added without redesign
	•	NAT Gateway or Firewall layers can be introduced later
	•	Suitable for real production environments

⸻

## Conclusion

This project demonstrates a clean, enterprise-grade AWS VPC design that prioritizes:
	•	Correct CIDR planning
	•	Intentional internet access
	•	Strong isolation by default
	•	Long-term scalability

The architecture is simple, explainable, and safe — exactly what production networking should be.
