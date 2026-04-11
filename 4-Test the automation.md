# Steps:
- To test if the automation rule with the logic app works as intended, first I created a virtual machine runnig Windows Server, in my own Azure subscription.
- I onboarded this VM to Defender for Endpoint so that the events of the device are ingested into MS Sentinel and therefore the automation rule will work.
- I triggered the alert by connecting to the custom network indicator IP 8.8.8.8 via web browser on the VM.
- I immediately saw that the "block" part of the indicator works, because I got the following error message: <img width="1390" height="739" alt="Screenshot 2026-04-10 at 13 59 02" src="https://github.com/user-attachments/assets/e99c5c6e-6cc8-43e7-8a13-bb7dc8a43250" />
- Now it was time to see if the alert generation also works - so I went to the Defender portal. I could see that both the alert and the incident have been triggered:
<img width="1093" height="704" alt="Screenshot 2026-04-11 at 19 29 05" src="https://github.com/user-attachments/assets/cf19a36a-4183-44ad-99b0-996797133ee4" />
 <img width="1378" height="726" alt="Screenshot 2026-04-11 at 19 29 47" src="https://github.com/user-attachments/assets/cda83a77-0d44-4a9f-b5ea-2ccce1f4fa95" />

- Finally, I made sure the Logic App also ran properly - and yes, when I opened the device timeline of the VM, the "isolate device" quick action was greyed out because the action had already been in progress. 
