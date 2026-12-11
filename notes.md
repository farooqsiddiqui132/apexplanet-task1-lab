Task 1 Notes: Cybersecurity, Networking, and Cryptography Basics

Part 1: Cybersecurity Basics

1.1 CIA Triad
The CIA Triad is the three main goals of security.
•Confidentiality: Only authorized people can see the data. Example: a bank password. Protection: encryption and access control.
•Integrity: Data stays accurate and is not changed without permission. Example: a bank balance. Protection: hashing and digital signatures.
•Availability: Systems and data are there when people need them. Example: a shopping website during a sale. Protection: backups and load balancing.

1.2 Threat Types
•Phishing: A fake email, text, or website that tricks you into giving a password or money.
•Malware: Harmful software in general, including viruses, worms, trojans, and spyware.
•DDoS (Distributed Denial of Service): Many machines flood one target with traffic until it stops responding.
•SQL Injection: An attacker types database commands into an input box, such as a login form, so the database runs them.
•Brute Force: An attacker tries many passwords until one works.
•Ransomware: Malware that locks your files and demands payment to unlock them.

1.3 Attack Vectors (Ways Attackers Get In)
•Social engineering: Tricking people. Example: a caller pretends to be IT support and asks for your password.
•Wireless attacks: Attacking Wi-Fi. Example: an evil twin, which is a fake hotspot with the same name as a real one.
•Insider threats: Risk from people inside the organization, such as an employee who misuses their access, on purpose or by mistake.
1.4 Ethical Hacking
Ethical hacking means testing systems to find weaknesses, with the owner's permission, and reporting them so they can be fixed. In this lab, Metasploitable2 is the only target, and it stays on a private network.

Part 2: Networking Basics

2.1 OSI Model
The OSI model has 7 layers. It describes how data moves across a network, and each layer has one main job.
Memory trick, from bottom to top: Please Do Not Throw Sausage Pizza Away.
1.Physical: Cables, Wi-Fi signals, and raw bits.
2.Data Link: MAC addresses and switches.
3.Network: IP addresses and routing.
4.Transport: TCP and UDP, and ports.
5.Session: Opening, managing, and closing a conversation.
6.Presentation: Data format and encryption, where TLS works.
7.Application: The apps you use, such as your browser, email, DNS, and HTTP.

2.2 IP Addresses
•IPv4 address: Four numbers from 0 to 255, separated by dots. Example: 192.168.56.102.
•Public IP: Visible on the internet.
•Private IP: Used inside a home or lab network and not reachable directly from the internet. Private ranges are 10.0.0.0 to 10.255.255.255, 172.16.0.0 to 172.31.255.255, and 192.168.0.0 to 192.168.255.255.
•Subnet: A smaller part of a network. The subnet mask decides which part of the address is the network and which part is the device.
•/24 subnet: Uses the mask 255.255.255.0. It has 256 addresses, and 254 of them can be used for devices. Our lab network 192.168.56.0/24 is an example.
•NAT (Network Address Translation): Your router swaps your private IP for its public IP when you go online. Many devices can share one public IP this way.

2.3 TCP and UDP
•TCP (Transmission Control Protocol): Reliable. It first sets up a connection with a 3-way handshake: SYN, SYN-ACK, and ACK. Used for web pages, email, and file transfer.
•UDP (User Datagram Protocol): Fast, with no handshake and no delivery guarantee. Used for DNS lookups, video calls, and games.

2.4 Ports
A port is a number that identifies one service on a machine. There are 65,535 possible ports.
Common ports:
•21: FTP (file transfer)
•22: SSH (secure remote login)
•23: Telnet (remote login, not encrypted)
•25: SMTP (sending email)
•53: DNS
•80: HTTP
•443: HTTPS
•DNS (Domain Name System): Translates a domain name like google.com into an IP address.
•HTTP: Sends web data as plain text, so anyone who can capture the traffic can read it.
•HTTPS: HTTP with TLS encryption added.

2.6 Tools and Terms From the Lab
•ping: Sends test messages to check that a machine is reachable.
•ARP (Address Resolution Protocol): Asks the local network who has a given IP address. The answer gives that device's MAC address. You saw this in Wireshark.
•Wireshark: Records the packets that move through a network card.
•Nmap: Scans a machine to find open ports and services.
•Netcat: Connects two machines so they can send text to each other.

Part 3: Cryptography Basics

3.1 Symmetric Encryption
One shared key both locks and unlocks the data. It is fast. Example: AES. The main problem is sending the key safely to the other person.

3.2 Asymmetric Encryption
There are two keys:
•Public key: You can share it with anyone.
•Private key: You keep it secret.
Data locked with the public key can only be unlocked with the private key. It is slower than symmetric encryption. Example: RSA. It is used in HTTPS and digital signatures.

3.3 Hashing
A hash is a fixed-length fingerprint of data. It is one-way, so you cannot get the original data back from it.
•The same input always gives the same hash.
•A tiny change in the input gives a completely different hash.
•Hashes check whether a file was changed, and they help store passwords safely.
•MD5 is old and broken, so do not use it for security. SHA-256 is strong and in use today.

3.4 Digital Certificates and SSL/TLS
•Digital certificate: A digital ID for a website. It includes the website's name and public key, and it is issued by a trusted Certificate Authority (CA).
•SSL: The older protocol for secure connections. It is no longer safe to use.
•TLS: The modern replacement for SSL.
•The padlock in your browser means the connection is encrypted and the certificate checked out. It does not guarantee the site is trustworthy.

3.5 What You Did in the Lab
•Symmetric encryption with AES: one password encrypted and decrypted a message.
•Hashing with MD5 and SHA-256: the same input gave the same fingerprint, and one changed letter gave a completely different one.
•Asymmetric encryption with RSA: a public key locked a secret, and only the private key could open it.

