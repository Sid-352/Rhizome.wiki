# Setup Guide

Follow these instructions to get Rhizome running. 

There are two parts: setting up the **PC Server** and installing the **Android App**. For the easiest setup, it's recommended to use the pre-compiled versions from the **[Releases](https://github.com/Sid-352/Rhizome/releases)** page.

---
## 1. PC Server Setup

The server is the program that runs on the computer you want to control.

### **Method A: Compiled Binary (Recommended)**
1.  Go to the **[Releases](https://github.com/Sid-352/Rhizome/releases)** page.
2.  Download the server `.zip` file and extract it.
3.  Open the `config.ini` file and modify the values as needed (the `secret_key` can be left empty for a random key everytime).
4.  Double-click the `server.exe` to run it. A terminal window will open and display the IP address.

### **Method B: From Source**
1.  If you don't have it, install Python 3 from [python.org](https://python.org/).
2.  Open a terminal and run:
    ```bash
    pip install websockets pynput ujson
    ```
3.  In the `server` folder, open the `config.ini` file and modify the values as needed (the `secret_key` can be left empty for a random key everytime).
4.  In your terminal, navigate to the `server` folder and start the script:
    ```bash
    python server.py
    ```
    The terminal will display the IP address.

---
## 2. Android App Setup

The app is the remote control that you install on your phone.

### **Method A: Compiled Binary (Recommended)**
1.  Go to the **[Releases](https://github.com/Sid-352/Rhizome/releases)** page.
2.  Download the latest `rhizome.apk` file.
3.  Transfer the `.apk` to your phone and install it (you may need to enable "Install from unknown sources").

### **Method B: From Source**
1.  Open the project's root folder in Android Studio.
2.  Go to **Build > Generate Signed Bundle / APK...** and follow the on-screen instructions to build the `release` APK.
3.  Transfer the generated `app-release.apk` from the `app/release` folder to your phone and install it.

---
## 3. Connect
1.  Ensure your phone and PC are on the **same Wi-Fi network**.
2.  Open the Rhizome app on your phone and the server on the PC.
3.  Enter the IP address and secret key provided by the server.
4.  Tap "Connect"