This page walks you through how to get remote access to CAEE computers so that you can run professional versions of the SketchUp and Rhino software. The information presented here can also be found on the UT Engineering IT's Wiki which is linked below:
* [Connecting to UT VPN](https://wikis.utexas.edu/display/engritgpublic/Connecting+to+the+University+of+Texas+VPN)
* [Remote Desktop](https://wikis.utexas.edu/display/engritgpublic/Using+Remote+Desktop)
* [Virtual Desktop Environment](https://wikis.utexas.edu/pages/viewpage.action?pageId=185742118)

Below are the instructions, two notes:
* I tried to include _all_ the possible information I could so the descriptions are lengthy. Use the links above for a TLDR version.
* I work on MacOS so the PC instructions are a little lacking

# UT Virtual Private Network (VPN)
The VPN is required to access your campus desktop from off campus as well as other UT services. **Both the Remote Desktop and Virtual Desktop require you to connect to through the VPN**

## DUO
To connect to UT's VPN, two-factor authorization is _required_. To setup DUO for authentication, visit this [page](https://utdirect.utexas.edu/apps/duo/register/duo_login/?next=/apps/duo/register/).

## Installing the VPN
The application you will be installing on your computer is Cisco Anyconnect Secure Mobility Client. To install:
1. Go to [vpn.utexas.edu](https://vpn.utexas.edu) and enter your UT EID and password. 
2. Authenticate with DUO
3. Select the `Download` button to download and install the software. 

## Connecting with the VPN
1. Start the application Cisco Anyconnect Secure Mobility Client
2. Enter `vpn.utexas.edu` into the connection address and click `connect`

<img src="https://github.com/intelligent-environments-lab/sustainable-dog-house-challenge/blob/main/wiki/remote_access/images/cisco_start.png" alt="Cisco start" width="400"><br>

3. Login with your UT EID, your UT EID password, and enter one of the following options for the DUO Passcode:
 * _push_: sends a notification to your smart phone via the DUO app
 * _sms_: sends a text to your phone with passcodes that you can enter
 * _phone_: calls your phone number (recommended)
 * _numeric passcode_: passcode to enter after choosing _sms_ or _push_

<img src="https://github.com/intelligent-environments-lab/sustainable-dog-house-challenge/blob/main/docs/remote_access/images/cisco_login.png" alt="Cisco login" width="500"><br>

# Remote Desktop
Use the Remote Desktop to access:
* SketchUp Professional Version
* Autodesk Revit

_Note: For Windows users, you can skip the first subsection below because the Remote Desktop Software is automatically included on PCs. For MacOs and Linux users, you will need to first install the software._

## Install Remote Desktop Software

### Windows
The software should already be installed 🥇 

### MacOS 
The steps to get the software are simple:
1. Open the App Store and search "Microsoft Remote Desktop". 
2. Install the application and don't worry about setting anything else up - you just need the software to open the files to connect you to your Remote Desktop.

### Linux
For Linux users:
1. Navigate to this [webpage](http://www.rdesktop.org).
2. Look for the latest, stable release and download.

## Connecting to LRC Remotely
With the necessary software installed, you can begin connecting to a LRC computer.

1. Navigate to this [webpage](https://remoteaccess.labstats.com/university-of-texas-austin-caee#computer-group_1004) to access links for the LRC machines.
2. Choose from the computers listed, click `connect`, and then click `download`.

<img src="https://github.com/intelligent-environments-lab/sustainable-dog-house-challenge/blob/main/docs/remote_access/images/lrc_download.png" alt="learning resource center" width="800"><br>

3. Navigate to your downloads folder and click the file to start connecting
4. Remote Desktop should automatically open
5. Login with your UT EID and password but be sure to put "austin\" before your EID like shown below:

<img src="https://github.com/intelligent-environments-lab/sustainable-dog-house-challenge/blob/main/docs/remote_access/images/rdp_login.png" alt="remote desktop login" width="500"><br>

6. Assuming you entered in the correct credentials, you will begin logging into the LRC machines and can be begin to access certain software.

# Virtual Desktop Environment
Use the Virtual Desktop to access:
* Rhino

## Access
All faculty, staff, undergraduate, and graduate students should have access to the system.

## Using AppD
The following are unsupported for use with AppD:
* Linux
* Chromebooks
* Generic HTML5

MacOS users _must_ use Safari

Steps to use the Virtual Desktop
1. Connect to the VPN
2. Visit [appd.engr.utexas.edu/](https://appd.engr.utexas.edu/) 
3. Login using your UT EID and password
 * If this is the first time you have used this service or the software is out of date, you will be prompted to download and install the client. 
 * MacOS clients will be asked for the website when updating - please enter "https://appd.engr.utexas.edu".
  * Login again using your UT EID and password
  * Once the vWorkspace application is installed, it will be accessible via the Applications folder.
4. After connecting, choose the appropriate CAEE Desktop from your available list of virtual desktops.

<img src="https://github.com/intelligent-environments-lab/sustainable-dog-house-challenge/blob/main/docs/remote_access/images/virtual_desktops.png" alt="virtual desktops" width="800"><br>

5. Once you are connected you can begin to access the software listed [here](https://www.caee.utexas.edu/students/itss/43-students/it/386-virtualdesktops)

# Troubleshooting
If you are having issues, do _not_ contact the Sustainable Dog House Event Coordinator. Instead seek IT help from the UT CAEE department or the ITG service desk:
> Email: service.desk@engr.utexas.edu <br>
> Phone: 512-232-2486 <br>
> Hours of Operation: Hours: Mon-Fri 8:00 am - 12:00 pm; 1:00 pm - 5:00 pm <br>