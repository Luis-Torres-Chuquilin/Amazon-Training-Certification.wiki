<!-- @format -->

# EC2

Scalable compute capacitiy in the AWS cloud

- Bare Metal Server

  - Host Kernel
    - Guest Kernel ( Guest OS)
    - Host Os

- Scalable to manage the traffic
- Images - Pre-configured templates
- Instance types
- Secure Login - key pairs

# EC2 Storage Options

- Store volumes: for temporary data: deleted when:

  - Stop
  - hibernate
  - terminate your instance.

- [EBS] Amazon EBS volumes - persitant storage volumes for your data using Amazon Elastic Block Store (AMAZON EBS)

- Place instances and A EBS volumes in different Regions and Availability Zones

# EC2 Networking and security

- Firewall to specify: Protocols, Ports , Source IP thatn can reach instances using security Groups

- Static IPv4 addresses for dynamic cloud computing - Elastic IP addresses

- VPC, virtual networks that are isolated from the rest of the AWS Cloud

# EC2 AMIs

- AMIS amazon images -
- Launch multiple instances from a single AMI to get multiple instances with the same configuration

AMI include:

- 1 or more Amazon Elastic Block Store (EBS) snapshots
- for Instance-store-backed AMIs, a template for the root volumen.
- Launch permissions that control which AWS accounts can use the AMI to launch instances
- Block device mapping that specifies the volumes to attach to the instance when launched

# EC2 Types

- Determinate the hardware of the host computer of the instance. Has different compute, memory, and storage capabilities.
- EC2 dedicates a portion of the resources of the host computer (CPU, memory, and instance storage) to a particular instance.

- Five Categories:
  - General Purpose , A1 , T2, M4
  - Compute Optimzed , C4 , C5, C5n
  - Memory Optimized, R4, X1, z1d
  - Accelerated Computing, P2, G3, F1
  - Storage Optimized, H1, I3, D2

# Launch a Instance.

Step 1: EC2
2: Instances - Launch Instance

\*\* Some Instances Type support IPv6 Support, it is related to configuration in your VPC
\*\* All accounts come with a VPC by default
\*\* Subnet are by regions, and it's where Our VPC lives
\*\* Assign Public IP --- Disable not Public IP, wont be acces from the internet

- Key pair - key name in the EC2 Instance talbe

\*\* sudo chmod 600 <file>

# Connect to you EC2

You can use the public Public IPv4 address or the Public IPv4 DNS

# EC2 Purchasing Options

- On-Demand Instances
  Is the most common and most expensive.
  Pay for compute capacity by the scond without a long-term commitment
  Full control over instance lifecycle - decide when you launch, stop, hibernate, start, reboot, or terminate the instance.
  You dont pay if yuo stop the instance, but you pay for the EBS volumesthat are associated with it.
  Recommended for applications with short-term irregular workloads that cannot be interrupted

- Savings Plans
  Flexible princing model to lower prices on EC2, for a consistent amount of usage for a 1 or 3 year term.
  You make a commitment to compute usage instead of making commitments to specific instance configurations or compute services.

  1. Compute Savings Plans: reduce cost by up to 66%, automatically applied to EC2 isntance usage regardless of instance family. size,avaialbility zone, regfion, os, or tenany.
  2. EC2 instance Savings Plans: reduce costs by up to 72% in exchamge for commitment to usage of individual instance families in a region (e.g. M5 usage is us-east).

- Reseverd Instances:
  Not physical
- Stop Instnaces
- Dedicated Hosts -
- Dedicated Instances
- Capacity Reservations -

# EC2 and VPC

A VPC is avirutal network in your own logically isolated area within the AWS cloud.

- It is inside a region
- The VPC has multy Availability zones
- This Availaibilty zones has different Subnet
- You lunch the EC2 instances in the Subnets
- Configure your VPC

  - Selecting: IP Address
  - Subnetes
  - Route tables
  - network gateways
  - security settings

- Internet Gate Way connect instance in your VCP to the internet
- Each AWC account comes with a preconfigured default VPC

# EC2 Networking

## Security Group

Virtual firewall for EC2 instances to control incomingand outgoing traffic.

## NACL

Optional layer of security for VPC, each subnet can be associated with one NACL and has separee inbound and outbound.

## Security Group and NACL

Seurity group are statefull , this save the state of the inbound traffic, allowing it to go out by default. NACLs are stateless if it allow inbound it doesnt mean it has to allow it out, it has to be a rule for each in or outbound. both allow traffic by ports
