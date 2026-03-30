# NightscoutTV for Roku  
a client screensaver/app for Roku to display read-only information from a running Nightscout server  
  
<img width="1280" height="640" alt="NightscoutTV for Github" src="https://github.com/user-attachments/assets/c16ab28e-8d2f-4bb0-bb2f-525a19261b42" />

## DISCLAIMERS  
### NIGHTSCOUT #WeAreNotWaiting  
(!) IMPORTANT - As with Nightscout, it is important to understand that this project:  
   • is an open-source, community-based project and is not supported by any company  
   • is not officially approved or regulated for diabetes therapy and/or treatment in any way  
   You must understand that you take full responsibility for building and running this DIY system and you agree to do so at your own risk.  
(!) SAFETY
   • This project requires a working internet connection and availability of any third-party cloud services used  
   • Do not rely only on Nightscout as the only way you have of knowing your blood glucose values and trends  
   • Make sure you're ready to cope with an unexpected failure and always have alternative ways to check your blood glucose levels  
The Roku platform is neither Safety-Grade nor Medical Grade. People change the channel. For a dedicated display, consider a [SugarPixel](https://customtypeone.com/products/sugarpixel).  

## Screenshots
### Keep scrolling... there's more after these screenshots...  
![002](https://github.com/user-attachments/assets/9d24fbfe-91a8-4bda-b488-a04e64137bdc)  
![NightscoutTV-Demo-24hr](https://github.com/user-attachments/assets/b0001de4-e05f-4a20-8870-d7b30ed551bf)

... or Ctrl+Click below to preview shorter timespans...  

<a href="https://github.com/user-attachments/assets/eebdfa2b-c256-4a06-bbaf-6fd63f124c97" target="_blank">
  <img src="https://github.com/user-attachments/assets/eebdfa2b-c256-4a06-bbaf-6fd63f124c97" width="19%">
</a>
<a href="https://github.com/user-attachments/assets/06d30745-d2f0-49fc-828d-795357dea753" target="_blank">
  <img src="https://github.com/user-attachments/assets/06d30745-d2f0-49fc-828d-795357dea753" width="19%">
</a>
<a href="https://github.com/user-attachments/assets/66c442c7-24f1-4360-a540-12b0ec8ce723" target="_blank">
  <img src="https://github.com/user-attachments/assets/66c442c7-24f1-4360-a540-12b0ec8ce723" width="19%">
</a>
<a href="https://github.com/user-attachments/assets/39993489-6e36-4341-9c00-ad43f10b1688" target="_blank">
  <img src="https://github.com/user-attachments/assets/39993489-6e36-4341-9c00-ad43f10b1688" width="19%">
</a>
<a href="https://github.com/user-attachments/assets/a274bc68-2e98-4eee-b93d-0e18445217f1" target="_blank">
  <img src="https://github.com/user-attachments/assets/a274bc68-2e98-4eee-b93d-0e18445217f1" width="19%">
</a>
  
  
## PREREQUISITES  
1. Fully-operational [Nightscout Server setup](https://nightscout.github.io/), with:    
   a. HTTPS:// access URL.  
   b. Access token with "readable" permission.  
      • To set up an access token, navigate to your Nightscout URL, authenticate, then top-right Hamburger Icon > Admin Tools > Subjects > Add New Subject > Name "roku", Roles "READABLE" > Click Save button.  
   c. Uploader sending it at least Continuous Glucose Monitor Information (Recommended: [Nighscout Foundation's XDrip+](https://github.com/nightscoutfoundation/xdrip)).  
   d. (Optional) Other uploaders contributing information, e.g. [jwoglom-tconnectsync](https://github.com/jwoglom/tconnectsync)    
  
## INSTALLATION  
Select from either of the two methods below:  
### Sideloading (Manual Install)  
* See [README.md](https://github.com/ChaseCarHG/NightscoutTV/blob/main/README.md) for Sideloading Instructions & Roku Platform Limitations  
  
### Roku Store (Easy Install and [still FREE](https://github.com/ChaseCarHG/NightscoutTV/blob/main/LICENSE)!)  
* Coming soon! [This link](https://my.roku.com/account/add/NightscoutTV) will work upon arrival.  
* Status: Currently appealing to Roku to allow interactivity (timespan changes & manual refresh) only when manually launched in App Mode.   
* Note the Roku Store prohibits interactivity when in Screensaver Mode. The latest releases fully comply with (and embrase) this requirement.  
  
## USAGE  
1. To ensure it's now your Default Screensaver:  
   a. Go to Roku Home > Settings > Theme > Screensavers > NightscoutTV for Roku (dev) > Set as screensaver.  
      (If the option doesn't exist, then it's already set as the screensaver.)  
2. To adjust the Screensaver Start Time:  
   a. Go to Roku Home > Settings > Theme > (scroll down to "Additional settings") > Screensaver Start Time.  
3. To manually launch NightscoutTV as an app:  
   a. Go to Roku Home > (find the Black "Nightscout Owl" on a Green-Rectangle background -- sideloaded apps tend to go to bottom of the list) > Open it!  
  
## TESTING THUS FAR  
• Platform: 4800X Roku Ultra boxes running Software Version 15.1, with Display Resolutions of 720p and 1080p.  
• Features: CGM, Bolus/Treatment, Temp-Basil (e.g. from Tandem tslim X2) and Profile-Basil (each displayed in a unique shade of blue), CAGE, and SAGE.   
  
  
## HOW YOU CAN HELP  
• Check out the [Nightscout Project](https://nightscout.github.io/) and the [Nightscout Foundation](https://www.nightscoutfoundation.org/). Without their work, this project wouldn't be here.  
• Check out the [NightscoutTV Issues list](https://github.com/ChaseCarHG/NightscoutTV/issues).  
* Some items just need testing, and maybe your Nightscout server has what I don't have.  
* Some items need localization. If you're interested in NightscoutTV support in YOUR language -- let me know in the issue for it!  
* Some items warrant a developer who can handle Roku's Brightscript. There's enough already built out to learn from and scale to add those new features.  
* Unfortunately, there's no Webkit or similar on Roku, so it all has to be made using Roku's available programming.
   
AGAIN -- VALIDATE DATA RELIABILITY BEFORE MAKING DECISIONS ON IT.  
  