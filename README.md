# Extended---ACLs


Leveling Up Network Security: Standard vs. Extended ACLs

Here’s why Extended ACLs are the superior choice for modern networks:

Granular Precision: Standard ACLs (1–99 & 1300–1999)only filter by source IP. Extended ACLs (100–199 & 2000–2699) or Named) allow you to filter by Source IP, Destination IP, Protocol (TCP/UDP/ICMP), and Port Number.

Placement Strategy: Because they are so specific, we place Extended ACLs as close to the source as possible. This saves bandwidth by dropping unwanted traffic before it ever crosses the network core.

Protocol-Specific Blocking: As seen in my lab screenshots, I can specifically block DNS queries (Port 53) or Web traffic (Ports 80/443) while allowing other types of communication to continue uninterrupted.

<img width="1522" height="726" alt="Screenshot 2026-03-12 131631" src="https://github.com/user-attachments/assets/ac07a62b-1d05-47b2-b44f-582ea777b59e" />

<img width="1305" height="312" alt="Screenshot 2026-03-12 125618" src="https://github.com/user-attachments/assets/183ff732-36b6-41c6-9fa7-edf90e6bd487" />
<img width="1453" height="1058" alt="Screenshot 2026-03-12 125428" src="https://github.com/user-attachments/assets/99bbed0b-f36b-406c-b312-ca8c95262035" />
<img width="1388" height="428" alt="Screenshot 2026-03-12 124849" src="https://github.com/user-attachments/assets/a08a8861-7ac2-4746-a902-240e8be32894" />
<img width="1278" height="795" alt="Screenshot 2026-03-12 124830" src="https://github.com/user-attachments/assets/d11ab34c-52e9-41e5-945f-ced5bc14d166" />

The successful implementation shown in this lab demonstrates that placing these filters close to the source effectively optimizes bandwidth and fortifies the network perimeter against unauthorized access. Moving forward, utilizing Named Extended ACLs remains the best practice for maintaining clear, manageable, and secure configurations in complex enterprise environments.
