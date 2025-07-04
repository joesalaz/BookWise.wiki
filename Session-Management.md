### Managing Session for Users

- **Sliding Session Expiration:**  
  The app keeps users logged in as long as they’re active. Every time you click around or use the app, the session timer resets. If you’re inactive for 24 hours, you’ll be logged out automatically for security.

- **Session Timeout:**  
  If you don’t use the app for a while (like overnight or during a long break), your session will expire and you’ll need to log in again. This helps keep accounts safe.

- **Logout:**  
  There’s a logout option that lets you end your session any time you want. When you log out, your session is destroyed and you’re sent back to the landing page.

- **Session Settings:**  
  All the session settings are set up in the main app file (`server/app.js`) using the `express-session` package.

- **Why This Matters:**  
  This setup helps balance convenience (so you don’t get logged out while using the app) and security (so sessions don’t last forever if you forget to log out).

- **Future Ideas:**  
  I’m planning to add features like detecting true inactivity (not just lack of requests) and maybe remembering what you were last reading, so you can pick up right where you left off.

