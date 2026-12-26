# home-lab
Mini PC (Beelink) practice
overview, diagram, skills used
What you built and why
Hardware: Beelink mini PC, 16 GB RAM, Proxmox
A simple network diagram
What each VM does
Problems you solved


Problem: The Proxmox dashboard was unreachable after install.
Cause: The Ethernet link was down, and Proxmox had a static address on a different subnet from my home network.

Fix: Used ip and ping to diagnose it, corrected the address, gateway, and DNS, then connected the server to the router.
