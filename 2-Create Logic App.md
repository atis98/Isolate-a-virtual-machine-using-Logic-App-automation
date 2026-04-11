# Steps:
- using Microsoft Sentinel, I created a Logic App. This is the key of this demo: the Sentinel logic app automatically isolates the device from the corporate network, whenever an alert is generated (see File 1).
- <img width="1388" height="729" alt="Screenshot 2026-04-11 at 18 35 48" src="https://github.com/user-attachments/assets/30d5f8bf-05ce-47fc-9cb0-8aaba75fdb43" />
- Here it is important to assign a system-assigned managed identity to the logic app, AND grant this identity the MS Sentinel Automation Contributor role (at least). Without this authorization, the logic app would not be able to run as a playbook on an incident.
 
