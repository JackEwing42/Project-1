# Project-1
Repository for Project 1 in CEG 3120

- EWING-VPC set to CIDR 192.168.0.0/23.<br>
- EWING-Subnet set to CIDR 192.168.0.0/24, allowing for 256 IPs.<br>
- EWING-gw (Internet Gateway) created and attached to EWING-VPC.<br>
- EWING-rt created and associated with EWING-Subnet.<br>
&nbsp;&nbsp;- Rule made for EWING-rt, allowing for access outside of network using EWING-gw.<br>
- EWING-sg created. Inbound rules added for Wright State and current address.<br>
<img width="1621" height="765" alt="Screenshot 2025-10-02 154706" src="https://github.com/user-attachments/assets/ea8de5ff-2902-4436-b3c0-faf92b0fe0b3" /><br>
- New nacl modified. Name updated to EWING-nacl, outbound rule added for wttr.in.<br>
- The public key is stored within AWS when you create a key pair in EC2. The private key is stored in a secure location of the end-users choice.<br>
- The difference between an elastic IP and a Public IP is that an EIP will remain the same for whenever you are using the Instance, a Public IP will change every time you boot up AWS.<br>

- Instances are Virtual Machines (VMs) that provide the user with a server in the cloud which will allow them to configure and manage its memory, CPU, networking resources, and its storage.<br>
- To properly create an Instance, the user must first pick an AMI (Amazon Machine Image) as a base Application and OS Image for their instance. Next they must choose an Instance Type that will allow the use of memory and vCPUs. After that is done a keypair is required, use an existing one or create a new one. Then attach a VPC, this can be done by clicking the "edit" button on the "Network settings tab". This will also allow you to attach the corresponding Subnet and Security Group. When that's done, configure the storage. Finally, make sure to tag the instance however you feel is necessary.<br>

- EWING-instance created with the following specifications.<br>
&nbsp;&nbsp;- Amazon Linux 2023 kernal-6.1 AMI (ami-052064a798f08f0d3) using a general purpose linux-based OS.<br>
&nbsp;&nbsp;- Default Username is ec2-user.<br>
&nbsp;&nbsp;- t3.micro Instance Type.<br>
&nbsp;&nbsp;- demo-KEY keypair selected.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- Keypairs are necessary for providing security.<br>
&nbsp;&nbsp;- EWING-vpc attached.<br>
&nbsp;&nbsp;- EWING-Subnet attached.<br>
&nbsp;&nbsp;- EWING-sg selected.<br>
- EWING-EIP associated with EWING-instance.<br>

<img width="1883" height="517" alt="Screenshot 2025-10-02 162326" src="https://github.com/user-attachments/assets/c3c9f8e0-5251-418c-bb1c-17c23934e670" />
<img width="1888" height="506" alt="Screenshot 2025-10-02 162348" src="https://github.com/user-attachments/assets/494995c5-6ebc-45a1-8324-6d7dbe72e850" />
<img width="1893" height="513" alt="Screenshot 2025-10-02 162403" src="https://github.com/user-attachments/assets/458632de-afee-422f-bc2b-260e57b2b3cb" />
<img width="1900" height="502" alt="Screenshot 2025-10-02 162429" src="https://github.com/user-attachments/assets/bb9fe8cc-114d-4cf4-8045-1848a8c6d20a" />
<img width="958" height="1017" alt="Screenshot 2025-10-03 113322" src="https://github.com/user-attachments/assets/50db2c86-838c-4c61-b648-dde474922836" />

