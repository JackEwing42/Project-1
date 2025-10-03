# Project-1
Repository for Project 1 in CEG 3120

-EWING-VPC set to CIDR 192.168.0.0/23. 
-EWING-Subnet set to CIDR 192.168.0.0/24, allowing for 256 IPs.
-EWING-gw (Internet Gateway) created and attached to EWING-VPC.
-EWING-rt created and associated with EWING-Subnet.
  -Rule made for EWING-rt, allowing for access outside of network using EWING-gw.
-EWING-sg created. Inbound rules added for Wright State and current address.
-New nacl modified. Name updated to EWING-nacl, outbound rule added for wttr.in.
-The public key is stored within AWS when you create a key pair in EC2. The private key is stored in a secure location of the end-users choice.
-The difference between an elastic IP and a Public IP is that an EIP will remain the same for whenever you are using the Instance, a Public IP will change every time you boot up AWS.

-Instances are Virtual Machines (VMs) that provide the user with a server in the cloud which will allow them to configure and manage its memory, CPU, networking resources, and its storage.
-To properly create an Instance, the user must first pick an AMI (Amazon Machine Image) as a base Application and OS Image for their instance. Next they must choose an Instance Type that will allow the use of memory and vCPUs. After that is done a keypair is required, use an existing one or create a new one. Then attach a VPC, this can be done by clicking the "edit" button on the "Network settings tab". This will also allow you to attach the corresponding Subnet and Security Group. When that's done, configure the storage. Finally, make sure to tag the instance however you feel is necessary.

-EWING-instance created with the following specifications.
  -Amazon Linux 2023 kernal-6.1 AMI (ami-052064a798f08f0d3) using a general purpose linux-based OS.
  -Default Username is ec2-user.
  -t3.micro Instance Type.
  -demo-KEY keypair selected.
    -Keypairs are necessary for providing security.
  -EWING-vpc attached.
  -EWING-Subnet attached.
  -EWING-sg selected.
-EWING-EIP associated with EWING-instance
