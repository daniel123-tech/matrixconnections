# MatrixConnections

MatrixConnections is a remote desktop app for Windows 10 and 11. It lets you connect to your friends' PCs, and them to yours, through our own private server.

## Install

1. Download `MatrixConnections-1.5.0-x86_64.exe`.
2. You'll see a warning about a potentially dangerous download. Press **Continue to download**.

   ![Continue to download](docs/install/01-continue-download.png)

3. Your browser (Microsoft Edge or another) will ask if you're sure you want to keep the file. Press **Keep**.
4. It will look like this afterwards:

   ![Downloaded file](docs/install/02-downloaded.png)

5. In your **Downloads** folder, the app will look like this:

   ![MatrixConnections in Downloads](docs/install/03-downloads-folder.png)

6. Double-click it to open it, and you'll see this:

   ![MatrixConnections first open](docs/install/04-first-open.png)

7. Press **Install** so everything works correctly.
8. When the install finishes, you'll see the MatrixConnections icon, and the app will open.

## Connect to the MatrixConnections server

This is how you connect to the server for remote connections between users: between you and me, or between you and your friends.

1. Open **Settings**, at the top right next to the minimize button.
2. Go to **Network** and press **Unlock network settings**.
3. Click **ID/Relay Server**.
4. Enter the following:
   - **ID Server:** `2.24.126.59`
   - **Key:** `xq4Vp6+BO7vdZboopPhXg+To2AT1q9DwBnjaVEDj7VM=`
5. Press **OK**. You should see a success message.

Now that your settings are configured, you'll see **Home** and **Settings** at the top left. The app will say **Ready** instead of **Ready, connect to a server**.

---

MatrixConnections is based on [RustDesk](https://github.com/rustdesk/rustdesk), licensed under AGPL-3.0.
