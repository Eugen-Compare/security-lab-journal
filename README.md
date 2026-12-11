# Security Lab Journal

## About
My journal, where I write my whole path from the start to becoming a security specialist. Anyone can follow my progress here.

## What I'm learning
I am learning about servers: how to connect to a server with SSH, what errors I meet, and how I solve them. My final goal is to become a cybersecurity specialist. Because AI is now a growing risk for security, I also want to learn how to protect systems from AI-based threats.

## Structure
This repository contains a `notes/` folder with my daily notes, experience, and information for the future, and a `lab-inventory.md` file with the details of my virtual machines.

## Lab Setup
I set up a virtual lab in VirtualBox. First I installed Ubuntu Server as the machine I secure and experiment on. Then I added Kali Linux as the toolkit machine I test from. Both use a Bridged network so they can reach each other.

+-----------------------------+                    SSH                   +-----------------------------+
|     Kali Linux (Client)     |     ------------------------------->     |     Ubuntu Server (server)  |
|       192.168.0.102         |                 port 22                  |        192.168.0.101        |
|                             |                                          |                             |
+-----------------------------+                                          +-----------------------------+
               |                                                                         |
               |                                                                         |
               +-------------------------Bridged network---------------------------------+
                                       (home router , DHCP)
                                       
This diagram shows two systems: Kali as the client and Ubuntu as the server. They are connected over SSH on a Bridged network. Because the network uses DHCP, the IP addresses can change automatically after a restart.
