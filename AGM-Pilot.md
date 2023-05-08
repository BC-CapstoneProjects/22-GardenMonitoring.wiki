# 🚧 THIS PAGE IS UNDER CONSTRUCTION🚧
## Overview:
AGM-Pilot is the entry point into AGM.  The AGM-Pilot user application takes control of the DJI Tello and captures images of all nearby plants.  This application is also responsible for sending the images to AWS for analysis. 
<br><br>
## Getting Started: 
To start the application, we currently recommend opening AGM-Pilot in PyCharm IDE, navigating to <strong>ui.py</strong>, and selecting run.
<br><br>
### User-Guide
> ##### 1. View gardens
> > Entering a value of 1 into the console will show all gardens tied to the account.
> > After all gardens appear, enter the name of the garden to activate, or enter q to go back to the previous options.  
> ##### 2. Create a new garden 
> > Entering a value of 2 into the console allows for the creation of a new garden provided your garden name is unique and formatted correctly.
> ##### 3. Sync garden data
> > Entering a value of 3 into the console allows the user to sync all images currently in the AGM-Pilot images folder to any currently <i>active</i> gardens.  In order to activate one or more gardens, follow the steps for "View gardens" in the user-guide.
> ##### 4. Start garden monitoring
> > Entering a value of 4 into the console allows the program to establish a connection to your DJI Tello.  After successfully connecting, the DJI Tello will give the user a 2 second warning before taking off.  The DJI Tello will scan the vicinity, navigate to any nearby plants, and take their picture. 
