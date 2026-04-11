# Steps:
- As the first step of this demo, I created a custom network indicator in MS Defender for Endpoint. This functionality facilitates to audit, alert and/or block connection to pre-defined IP addresses, domains or URLs across the tenant. This way we can enhance the security posture of the organization by preventing users to access resources that we consider potentially harmful.
- As this was only a demo, I did not want to use a commonly known malicious indicator because Defender would block that by default, therefore ruining the point of the demo. Instead, I set the Google DNS server (IPv4 8.8.8.8) as custom network indicator.
- I also selected to block the access, and create an alert whenever an endpoint tries to connect to it: <img width="1390" height="739" alt="Screenshot 2026-04-11 at 18 31 20" src="https://github.com/user-attachments/assets/39ea88af-6a60-4fbf-bf40-649be3789822" /> <img width="610" height="682" alt="Screenshot 2026-04-11 at 18 31 46" src="https://github.com/user-attachments/assets/2fea6f82-5b32-4f68-bbd4-2a55d7b2ff18" />


