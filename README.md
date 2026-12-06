# VLAN-s-OSPF
# Multi-Area OSPF & Inter-VLAN Routing Lab

## 📌 Overview
This project presents an enterprise network simulation built in **Cisco Packet Tracer**. The lab demonstrates how to design and interconnect multiple network segments using **Layer 2 VLANs**, **Inter-VLAN Routing**, and **Multi-Area OSPF**, including resolving non-backbone connectivity using an **OSPF Virtual Link**.

---

## 🖼️ Network Topology
![image](image.png)

---

## 🛠️ What Was Implemented
* **Network Hardware & Cabling:** Built the topology using **Cisco 2911 routers** equipped with **HWIC-2T** serial interface cards for WAN links, **Cisco 2960 switches** for the access and distribution layers, and standard **PCs** as end devices. Interconnected devices using **Serial cables** between routers and **Copper Straight-Through cables** for switch and end-device connections.
* **VLAN Segmentation & Trunking:** Divided the local networks into separate broadcast domains (**VLAN 10, VLAN 20, and VLAN 30**) with dedicated switch port ranges, and configured **802.1Q trunk links** to carry multi-VLAN traffic across switches and routers.
* **Inter-VLAN Routing:** Enabled communication between different VLANs using router sub-interfaces (**Router-on-a-Stick**).
* **Multi-Area OSPF Routing:** Configured dynamic routing across multiple OSPF areas to ensure full reachability between all remote networks.
* **OSPF Virtual Link:** Implemented a virtual link across a transit area to connect a non-backbone area that had no direct physical link to **Area 0**, ensuring complete routing table propagation across the entire network.

---

## 📂 Configurations & Lab Files
* **Full Device Configurations:** If you want to check the detailed CLI configurations for all routers and switches, you can find them in the separate configuration file here: 👉 [config](./config.txt)
* **Packet Tracer File:** The `.pkt` simulation file is hosted separately outside this repository.
