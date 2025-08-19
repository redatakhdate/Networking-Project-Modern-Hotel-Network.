# Network Design Project: Modern Hotel Network

## Overview
This project involves designing and configuring a network for a modern hotel with three floors, each hosting specific departments. The network ensures secure VLAN segmentation, inter-department communication, dynamic routing for efficient traffic flow, WiFi connectivity, DHCP for IP assignment, SSH for remote access, and port security measures.

## Scenario
The hotel has three floors:
- 1st Floor: Hosts Reception, Store, and Logistics departments.
- 2nd Floor: Hosts Finance, HR, and Sales/Marketing departments.
- 3rd Floor: Hosts IT and Admin departments.

Key components include:
- Three routers (one per floor, placed in the server room in the IT department), connected via serial DCE cables.
- One switch per floor.
- WiFi networks on each floor for laptops and phones.
- A printer in each department.
- A Test-PC in the IT department for testing remote login.

## Key Features

### 1. VLAN Segmentation
VLANs were created for department-level segmentation to enhance security and organization:
- 1st Floor:
  - Reception: VLAN 80, Network 192.168.8.0/24
  - Store: VLAN 70, Network 192.168.7.0/24
  - Logistics: VLAN 60, Network 192.168.6.0/24
- 2nd Floor:
  - Finance: VLAN 50, Network 192.168.5.0/24
  - HR: VLAN 40, Network 192.168.4.0/24
  - Sales: VLAN 30, Network 192.168.3.0/24
- 3rd Floor:
  - Admin: VLAN 20, Network 192.168.2.0/24
  - IT: VLAN 10, Network 192.168.1.0/24

### 2. Router Interconnections
Routers are connected to each other using serial DCE cables. The network between routers uses the following subnets:
- 10.10.10.0/30
- 10.10.10.4/30
- 10.10.10.8/30

### 3. Switch and WiFi Configuration
Each floor has a dedicated switch placed in the respective floor. WiFi networks are configured on each floor to connect laptops and phones.

### 4. Printers
Each department is equipped with a dedicated printer connected to the network.

### 5. Routing
OSPF was used as the routing protocol to advertise routes dynamically across the network, ensuring optimal path selection and redundancy.

### 6. DHCP and IP Assignment
All devices in the network obtain IP addresses dynamically, with each respective router configured as the DHCP server for its floor's subnets.

### 7. Inter-Department Communication
All devices across departments and floors are configured to communicate with each other seamlessly.

### 8. Remote Access
SSH was configured on all routers to enable secure remote login. In the IT department, a PC named Test-PC was added to port fa0/1 on the switch and used to test remote login functionality.

### 9. Security
Port security was configured on the IT department switch to allow only the Test-PC to access port fa0/1, using the sticky method with a violation mode of shutdown to prevent unauthorized access.

### 10. Documentation
A detailed network diagram illustrates device placement, VLAN assignments, router interconnections, and security configurations. All device configurations are documented, including interfaces, IP addresses, OSPF settings, DHCP pools, SSH setups, and port security rules.
