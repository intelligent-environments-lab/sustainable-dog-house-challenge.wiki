This page walks you through how to get remote access to CAEE computers so that you can run professional versions of the SketchUp and Rhino software. The information presented here can also be found on the UT Engineering IT's Wiki which is linked below:
* [Connecting to UT VPN](https://wikis.utexas.edu/display/engritgpublic/Connecting+to+the+University+of+Texas+VPN)
* [Remote Desktop](https://wikis.utexas.edu/display/engritgpublic/Using+Remote+Desktop)
* [Virtual Desktop Environment](https://wikis.utexas.edu/pages/viewpage.action?pageId=185742118)

Below are the instructions, two notes:
* I tried to include _all_ the possible information I could so the descriptions are lengthy. Use the links above for a TLDR version.
* I work on MacOS so the PC instructions are a little lacking

# UT Virtual Private Network (VPN)
The VPN is required to access your campus desktop from off campus as well as other UT services.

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

<img src="https://github.com/intelligent-environments-lab/sustainable-dog-house-challenge/blob/main/docs/remote_access/images/cisco_start.png" alt="Cisco start" width="400"><br>

2. Login with your UT EID, your UT EID password, and enter one of the following options for the DUO Passcode:
 * _push_: sends a notification to your smart phone via the DUO app
 * _sms_: sends a text to your phone with passcodes that you can enter
 * _phone_: calls your phone number (recommended)
 * _<numeric passcode>_: passcode to enter after choosing _sms_ or _push_

<img src="https://github.com/intelligent-environments-lab/sustainable-dog-house-challenge/blob/main/docs/remote_access/images/cisco_login.png" alt="Cisco start" width="500"><br>


