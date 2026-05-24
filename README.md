# Network-Design-and-Simulation-for-a-Large-Hospital

Modern healthcare facilities are highly dependent on reliable, fast, and secure information
technology infrastructures. The objective of this project is to architect, simulate, and comprehensively validate a highly available enterprise-grade network for a newly constructed,
critical large hospital.

The hospital operates a Main Site in Ho Chi Minh City and two Auxiliary Sites located at
DBP Street and BHTQ Street. The network must seamlessly integrate various hospital
workflows, including the Hospital Information System (HIS), Radiology Information System
(RIS), Picture Archiving and Communication System (PACS), and general administrative
software.

**Key Challenges in Healthcare Networking**

A hospital environment introduces unique networking constraints that distinguish it from
standard corporate networks:

• Life-Critical Uptime (High Availability): Network downtime in a hospital can
directly impact patient care and emergency responses. The infrastructure must
eliminate all single points of failure (SPOF) using redundant topologies and failover
protocols (HSRP, EtherChannel).

• Massive Data Payloads and QoS: Medical imaging (PACS/RIS) involves transferring high-resolution 3D scans (MRIs, CTs) that consume massive bandwidth. The
network requires Quality of Service (QoS) configurations to prioritize medical traffic
over standard web browsing.

• Strict Security and Data Privacy: Patient medical records are subject to strict
privacy laws. The network must provide robust logical isolation via VLANs, Access
Control Lists (ACLs), and Demilitarized Zones (DMZs) to segregate internal hospital
data from Guest/Customer WiFi traffic.

• Scalability: The infrastructure is designed to accommodate a projected 20% growth
rate over the next 5 years in terms of users, networked medical devices, and bandwidth
requirements.
