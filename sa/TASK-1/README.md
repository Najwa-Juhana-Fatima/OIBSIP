# Nmap Network Scanning Project – README

## Introduction

This project demonstrates the practical use of **Nmap (Network Mapper)** for basic network reconnaissance and service enumeration on a Windows system. The objective of the project was to understand how hosts expose network services, identify open ports, and analyze running services in a controlled local environment. All scans were performed on my **own machine and localhost**, using **Command Prompt with administrator privileges**, following ethical and legal guidelines.

Nmap is a widely used open-source tool in cybersecurity for network discovery, vulnerability assessment, and security auditing. This project reflects foundational skills required for roles in networking and cybersecurity.

---

## System and Network Identification

The project began by identifying the system’s network configuration using the `ipconfig` command.

This step was necessary to:

* Determine the **active network interface**
* Identify the **IPv4 address**
* Understand the **subnet and default gateway**

The system was connected via **Wi-Fi**, and the assigned IPv4 address was:

```
192.168.1.25
```

This is a **private IP address**, indicating the device is part of a local network behind a router (`192.168.1.1`). This IP address was used as the scan target in subsequent Nmap commands.

---

## Basic Nmap Scan

The first scan executed was:

```
nmap 192.168.1.25
```

### Purpose

This default Nmap scan checks the **most common 1,000 TCP ports** to identify which services are exposed.

### Results

The scan revealed the following open ports:

* **Port 135 (msrpc)** – Microsoft Remote Procedure Call
* **Port 139 (netbios-ssn)** – NetBIOS Session Service
* **Port 445 (microsoft-ds)** – SMB (file and printer sharing)
* **Port 3306 (mysql)** – MySQL database service

### Interpretation

These services indicate:

* The system is running **Windows networking services**
* **SMB services** are active for file sharing
* **MySQL** is installed and listening on the default database port

This scan confirms that the host is reachable and actively running multiple services.

---

## Full Port Scan

To ensure no ports were missed, a full TCP port scan was performed:

```
nmap -p- 192.168.1.25
```

### Purpose

The `-p-` flag instructs Nmap to scan **all 65,535 TCP ports**, rather than just the most common ones.

### Results

In addition to previously identified ports, several more open ports were discovered, including:

* **33060/tcp** – MySQL X Protocol
* **5040/tcp** – Unknown service
* **49664–49673/tcp** – Dynamic Windows RPC ports

### Interpretation

* Windows dynamically assigns high-numbered ports for RPC services
* MySQL exposes an additional management protocol (MySQL X)
* The presence of many open ports increases the **attack surface** and should be carefully managed in production environments

---

## Service Version Detection

Next, service version detection was conducted using:

```
nmap -sV 192.168.1.25
```

### Purpose

The `-sV` option allows Nmap to identify **software versions** running on open ports.

### Results

Nmap successfully identified:

* **Microsoft Windows RPC**
* **NetBIOS Session Service**
* **MySQL (unauthorized)**

### Interpretation

* The MySQL service is reachable but requires authentication
* Identifying service versions is crucial for **vulnerability assessment**
* This step helps security analysts correlate services with known CVEs

---

## Localhost Scan

Finally, a scan was performed on the local machine itself:

```
nmap localhost
```

### Purpose

This verifies which services are exposed internally on the system.

### Results

Open services included:

* **MSRPC**
* **Microsoft-DS**
* **MySQL**

### Interpretation

This confirms that:

* MySQL is running locally
* Core Windows networking services are active
* Even local services can pose risks if misconfigured

---

## Key Learnings

Through this project, I learned:

* How to identify network interfaces and IP addresses
* How to perform **basic and advanced Nmap scans**
* The difference between **open, closed, and filtered ports**
* How to detect running services and their versions
* How Windows systems expose RPC and SMB services
* The importance of minimizing exposed services to reduce security risks

---

## Ethical Considerations

All scans were conducted on:

* My **own system**
* **Localhost**
* A private network environment

No unauthorized systems were scanned. This project strictly followed ethical cybersecurity practices.

---

## Conclusion

This Nmap project provided hands-on experience with real-world network scanning techniques. It demonstrates foundational skills in network reconnaissance, service enumeration, and security awareness. The project highlights how even personal systems expose multiple services and reinforces the importance of proper network security configuration.

This knowledge is essential for internships and careers in **cybersecurity, networking, and system administration**.

