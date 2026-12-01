NMAP NETWORK RECONNAISSANCE – NETWORK DIAGRAM



flowchart TD

&#x20;   A\["Windows 11 Laptop"] --> B\["Nmap Scanner"]

&#x20;   B --> C\["Authorized Lab Target<br/>192.168.149.134"]

&#x20;   C --> D\["Port and Service Detection"]

&#x20;   C --> E\["OS Detection and Traceroute"]

&#x20;   C --> F\["NSE Script Scanning"]



&#x20;   B --> G\["Scan Documentation"]

&#x20;   G --> H\["25 Command Files"]

&#x20;   G --> I\["25 Scan Results"]

&#x20;   G --> J\["25 Screenshots"]

&#x20;   G --> K\["25 Scan Reports"]



Diagram Description



This conceptual diagram represents the Nmap network reconnaissance workflow performed in this project.



A Windows 11 laptop runs Nmap to scan an authorized lab target. The scanning activities include port scanning, service detection, operating system detection, traceroute, and NSE scripting.



The results are saved as commands, scan outputs, screenshots, and reports.

