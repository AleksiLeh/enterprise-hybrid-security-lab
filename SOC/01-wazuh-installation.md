Wazuh Installation – Ubuntu Server on Proxmox
## 1. Overview

This documentation covers the initial setup of an Ubuntu Server virtual machine in a Proxmox virtualization environment for a Wazuh deployment.

The goal is to prepare the virtual machine that will host the Wazuh security monitoring platform as part of a Security Operations Center (SOC) lab.

## 2. Environment
Component	Configuration
Hypervisor	Proxmox VE
Operating System	Ubuntu Server
Security Platform	Wazuh 4.14
Purpose	SIEM / XDR monitoring
Environment	Virtual Machine
Project	SOC Home Lab

## 3. Virtual Machine Setup

An Ubuntu Server virtual machine was created in Proxmox.

The installation process included:

    Creating a new virtual machine in Proxmox.
    Attaching the Ubuntu Server installation ISO.
    Configuring virtual machine hardware resources.
    Configuring network connectivity to a SOC VLAN which is VLAN tag 20
    Installing Ubuntu Server.

## 4. Ubuntu Server Installation

Ubuntu Server was installed on the virtual machine.

After installation, the server was prepared for the upcoming Wazuh deployment.

## 5. Wazuh 4.14 Installation

The following commands are used to prepare Ubuntu Server and install Wazuh 4.14.

Step 1 – Update Ubuntu Server

Update the package lists and upgrade installed packages.
bash

sudo apt update && sudo apt upgrade -y

Step 2 – Install required tools

Install curl for downloading the Wazuh installation assistant.
bash

sudo apt install curl -y

Step 3 – Download Wazuh 4.14 installation assistant
bash

curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh

Step 4 – Install Wazuh

Run the installation assistant:
bash

sudo bash ./wazuh-install.sh -a

The -a option installs all central Wazuh components on a single server:

    Wazuh Indexer
    Wazuh Server (Manager)
    Wazuh Dashboard
