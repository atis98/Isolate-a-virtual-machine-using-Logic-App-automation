# In this test detection and response, I set a custom network indicator in MS Defender to block any endpoints from accessing it. Additionally, I created an automation rule via MS Sentinel to isolate the affected machine. See the steps and details below.
## The demo shows the importance of blocking potentially malicious IPs/domains/URLs tenant-wide in order to protect our organization from attackers gaining access. I also simulated the response with a custom-built logic app.
## MITRE ATTACK tactic: TA0011: Command and control - technique: T1071: Application layer protocol.
## Steps (see the other files for the details):
- created a custom network indicator in MS Defender for Endpoint, blocking access to it on all machines and also create an alert and incident when it happens
- created a custom-built Logic App with MS Sentinel to isolate the device when the incident is triggered
- created an automation rule to run this playbook (logic app)
- created a virtual machine and onboarded it to MS Defender for Endpoint 
- triggered the incident by connecting to the custom network indicator IP on the VM
- checked if the automatic isolation happened
