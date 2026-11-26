# Bignay Alert

Bignay Alert is one role-based app. Residents and responders get phone-friendly screens; administrators get the desktop command center.

## Run locally

Install dependencies:

```powershell
npm install
npm --prefix frontend ci
```

Start the app:

```powershell
npm run dev
```

Open `http://localhost:3000`. Sign in with a resident or responder account to see their interface, or an administrator account to open the dashboard.

To test on a phone, connect it to the same Wi-Fi as this computer and open `http://<computer-LAN-IP>:3000` (for example, `http://192.168.1.20:3000`). Windows Firewall may need to allow the connection.
