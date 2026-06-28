## Why Enable JIT?

Modern websites run a lot of JavaScript, and that code needs to be fast. Instead of repeatedly reading JavaScript line by line, every browser speeds things up by using JIT to turn frequently used code into machine code that the computer runs directly. This helps complex websites feel smooth instead of slow or laggy.

Although Reynard can work without JIT, performance will be noticeably slower and some websites may not function correctly.

## Setting Up

Due to Apple’s restrictions, only Safari is allowed to use JIT by default. To enable JIT in Reynard, we’ll need a few extra steps: a loopback VPN, a pairing file from your computer, and a quick toggle in Reynard’s settings.

### Step 1: Download LocalDevVPN

1. Download the [LocalDevVPN](https://apps.apple.com/us/app/localdevvpn/id6755608044) app from the App Store on your device.
2. Open the app and press **Connect**.
3. The first time you connect, an alert will ask whether you want to add a VPN configuration. Tap **Allow**.
<p>
  <img height="400" src="https://github.com/user-attachments/assets/d10f46e2-d340-4c6d-9ce0-d481b434b071" />
  <img height="400" src="https://github.com/user-attachments/assets/96732a8f-dde8-442e-83c0-fd0f195fa4f7" />
</p>

### Step 2: Create a Pairing File

1. On your computer, download the `iloader` tool: https://iloader.app/
2. Connect your iPhone or iPad to your computer using a USB cable.
3. In iloader, select your device from the list, then click **Manage Pairing File**.
<p>
  <img width="350" src="https://github.com/user-attachments/assets/7e674d76-66af-4587-9461-65596b266c63" />
  <img width="350" src="https://github.com/user-attachments/assets/69147ab2-636b-4279-9215-dd19f38e9bdd" />
</p>

4. Click the **Place** button on the Reynard entry to transfer the pairing file to the app.
<p><img width="400" src="https://github.com/user-attachments/assets/056ce7d1-3fa7-4444-be39-42f111fbd6bf" /></p>

### Step 3: Enabling JIT in Reynard

1. On your device, open Reynard and go to **Settings** by tapping the three-dot menu (on iPhone) or opening the sidebar (on iPad).
2. Toggle the **Enable JIT** switch. The first time you do this, the app will download the Developer Disk Image files needed for JIT. Once the download finishes, restart the browser for changes to take effect.
<p>
  <img height="400" src="https://github.com/user-attachments/assets/75e6deeb-c31d-4734-b783-ce7723bf5f04" />
  <img height="400" src="https://github.com/user-attachments/assets/03e1d93e-ecb8-4064-b19a-591357972ac3" />
</p>

## Important Notice

You must be connected to **Wi-Fi** and have **LocalDevVPN turned on** whenever you want to use the browser with JIT.

If either is missing when you launch Reynard, or disconnects while you’re browsing, the app will prompt you to activate **JIT-Less Mode**. This lets you keep browsing without JIT until the next time you relaunch the app.

<p>
  <img height="400" src="https://github.com/user-attachments/assets/97e5994b-0d7f-44b0-97ca-52e1211bc9e5" />
  <img height="400" src="https://github.com/user-attachments/assets/3a257141-28af-4ad9-a7d5-70dabbe22c74" />
</p>