# Lab 6 – Scanning
## Lab B: Metasploit – Port Scanning

**Individual Practical Report**

| | |
|---|---|
| **Student Name** | Siti Nurzulyana binti Yusree |
| **Student ID** | 52215125509 |
| **Course** | IKB21403 – Vulnerability Analysis |
| **Lab** | Lab 6 – Scanning (Lab B: Metasploit Port Scanning) |
| **Tools Used** | Kali Linux, Metasploit Framework, Python HTTP Server |

---

## Introduction

This part of the practical uses the Metasploit Framework to perform a port scan, and then compares the result with the Nmap scan from Lab A. The target is the same local web server that was set up in Lab A (the Python HTTP server listening on TCP port 8000), so the two tools can be compared directly on the same host and port. The aim is to see whether Metasploit reports the same open port that Nmap did.

## Objectives

- Use the Metasploit Framework to scan for an open port.
- Run the SYN port scanner module against the local HTTP server on port 8000.
- Confirm the open port using the TCP connect scanner.
- Compare the Metasploit result with the Nmap result from Lab A.

## Tools and Environment

- Kali Linux 2026.1 running in Oracle VirtualBox.
- Metasploit Framework 6.4 (run with `sudo` for raw-packet scanning).
- Python 3 HTTP server providing the test service on TCP port 8000 (from Lab A).

---

## Procedure

### Step 1: Keep the HTTP server running

Before scanning, I made sure the Python HTTP server from Lab A was still running on port 8000, since this is the service Metasploit will look for. The terminal showed “Serving HTTP on 0.0.0.0 port 8000”, which means port 8000 was open and listening.

```bash
cd ~/lab/http-server
python3 -m http.server 8000
```

![The Python HTTP server from Lab A still running on port 8000](01-server-8000.png)

### Step 2: Open the Metasploit console

I opened Metasploit with `sudo` so that it has the privileges needed for raw-packet (SYN) scanning. After a short load it showed the Metasploit banner and the `msf >` prompt, ready to accept commands.

```bash
sudo msfconsole
```

![Starting the Metasploit Framework console with sudo](02-msfconsole.png)

### Step 3: Search for the port scanner modules

I searched for the available port scanning modules. Metasploit listed several auxiliary scanners, including `auxiliary/scanner/portscan/syn` (the TCP SYN Port Scanner) and `auxiliary/scanner/portscan/tcp` (the TCP Port Scanner).

```
search portscan
```

![Searching for the portscan modules in Metasploit](03-search-portscan.png)

### Step 4: Run the SYN port scanner

Following the lab steps, I first selected the SYN scanner and set the options to match the Nmap target from Lab A — the local machine (`10.0.2.15`) on port 8000, with 20 threads.

```
use auxiliary/scanner/portscan/syn
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
run
```

The module ran and reported “Scanned 1 of 1 hosts (100% complete)”, but it did **not** list port 8000 as open. This is because a raw SYN scan against the scanner's own machine does not work reliably — the reply is handled internally by the operating system (loopback) and is not captured on the network interface, so the open port is missed even though the service is running.

![The SYN scanner completes but does not detect the open port on the local host](04-syn-scan.png)

### Step 5: Confirm with the TCP connect scanner

To get a reliable result on the local host, I switched to the TCP connect scanner, which opens a normal TCP connection instead of sending raw packets. I kept the same target, port and thread settings.

```
use auxiliary/scanner/portscan/tcp
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
run
```

This time the scanner reported `10.0.2.15:8000 - TCP OPEN`, confirming that port 8000 was open on the host.

![The TCP connect scanner confirming 10.0.2.15:8000 is open](05-tcp-open.png)

---

## Result and Comparison with Nmap

> **What is the result? Is it the same as the result in Nmap?**
> The result is that **TCP port 8000 is open** on the host (`10.0.2.15:8000 - TCP OPEN`). This is the **same result** as Nmap in Lab A, where `nmap -p 8000 localhost` also reported port 8000 as open on the same machine. So both tools agree that port 8000 is open. The small differences are in presentation: Nmap also attaches a service label (`http-alt`) and a version (SimpleHTTPServer 0.6) when asked, while the Metasploit scanner simply reports the port as open. There was also a practical difference during the scan — the SYN scanner did not detect the port on the local host (because raw SYN scanning a machine's own IP is unreliable), so the TCP connect scanner was used to confirm the open port. The final finding, an open port 8000, matches Nmap.

## Conclusion

In this part I used the Metasploit Framework to port scan the same HTTP server that was tested with Nmap in Lab A. The SYN scanner completed but could not detect the port on the local host, so I used the TCP connect scanner, which confirmed that port 8000 was open. This matches the Nmap result, showing that different tools can be used to reach the same conclusion during the scanning stage of a vulnerability assessment. The exercise also showed a useful practical lesson: the SYN scanner needs root privileges and does not work reliably against the scanner's own machine, where a TCP connect scan is the better choice.
