<p align="center">


<h2>Video Demonstration</h2>

- ### [YouTube: Day 18 Multilayer Switch](https://www.youtube.com/watch?v=7qTupC6ACH4&t=27s)

<h2>Environments and Technologies Used</h2>

- Jeremy's IT Lab Youtube Channel
- Cisco Packet Tracer
  

  
<h2>Operating Systems Used </h2>

- Cisco IOS


<h2>Step-by-Step</h2>

- ✅ <b>Step 1: Remove Router-on-a-Stick</b>

On R1:

no interface g0/0.10

no interface g0/0.20

no interface g0/0.30

interface g0/0

ip address 10.0.0.194 255.255.255.252

👉 You turned the trunk/subinterfaces into a normal Layer 3 link

- ✅ <b>Step 2: Convert Switch Port to Layer 3</b>

On SW2:

interface g1/0/2

no switchport

ip address 10.0.0.193 255.255.255.252

👉 This creates a point-to-point routed link between:

SW2 ↔ R1

- ✅ <b>Step 3: Enable Routing on Switch</b>

ip routing

🔥 Critical concept:

Without this → switch acts like Layer 2 only

With this → switch becomes a router

- ✅ <b>Step 4: Add Default Route</b>

ip route 0.0.0.0 0.0.0.0 10.0.0.194

👉 SW2 now knows:

“Send unknown traffic to R1 (Internet)”

- ✅ <b>Step 5: Create SVIs (THIS IS THE CORE SKILL)</b>

interface vlan 10

ip address 10.0.0.62 255.255.255.192

interface vlan 20

ip address 10.0.0.126 255.255.255.192

interface vlan 30

ip address 10.0.0.190 255.255.255.192
