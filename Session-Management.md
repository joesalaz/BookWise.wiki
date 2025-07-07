### Managing Session for Users

# Session Management

Managing Session for Users

## How Sessions Work in BookWise

The app keeps users logged in as long as they're active. Every time you click around or use the app, the session timer resets. If you're inactive for 24 hours, you'll be logged out automatically for security.

This setup helps balance convenience (so you don't get logged out while using the app) and security (so sessions don't last forever if you forget to log out).

## Session Timeout

If you don't use the app for a while (like overnight or during a long break), your session will expire and you'll need to log in again. This helps keep accounts safe.

### What Happens When Your Session Expires

If your session expires while you're using the app:
1. You get redirected to the landing page
2. A message appears saying "Your session has expired! Please, login again."
3. The login modal opens automatically so you can log back in

## Logout

There's a logout option that lets you end your session any time you want. When you log out, your session is destroyed and you're sent back to the landing page.

## Session Settings

All the session settings are set up in a separate middleware file (server/middleware/session.js) using the express-session package. Right now, BookWise uses Express's built-in session storage, which keeps sessions in memory.

This works perfectly for development and small deployments, but it has some quirks you should know about:

- Sessions disappear when you restart the server (everyone gets logged out)
- The app uses more memory over time as sessions accumulate
- If you deploy to multiple servers, sessions won't work across them

You'll probably see a warning in your logs about this - that's totally normal and expected.

## Production Considerations

If you're planning to deploy this for real users or want to scale it up, you'll eventually want to upgrade the session storage. I'm still learning about the best options, but here's what I've found:

### Redis (Recommended)
- Fast and reliable
- Great for high-traffic apps
- Handles session cleanup automatically
- Most hosting providers support it

### Database Sessions
- Store sessions in your existing database
- Good if you don't want to add another service
- Might be slower than Redis for very busy apps

### MongoDB Sessions
- If you prefer document-based storage
- Good alternative to Redis

## When to Upgrade

Honestly? The default setup will probably work fine for most people. You might want to consider upgrading if:

- You're getting a lot of users (hundreds+ concurrent)
- You're deploying to multiple servers
- You need sessions to survive server restarts
- The memory usage warnings are bothering you

## Future Ideas

I'm planning to add features like detecting true inactivity (not just lack of requests) and maybe remembering what you were last reading, so you can pick up right where you left off.

I'm also considering adding session store upgrade instructions once I figure out the best approach for different deployment scenarios.

## Related Topics

- [Setup & Installation](Setup-&-Installation) - includes session store upgrade instructions
- [Email Verification Flow](Email-Verification-Flow)
- [Development Standards](Development-Standards)

---

**Note:** This is an area where I'm still learning, so if you have experience with session management in production, I'd love to hear your suggestions! Feel free to open an issue or contribute to the project.
