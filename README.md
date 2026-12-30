# Happy New Year Card + Session Monitor

A responsive New Year greeting-card website with a login/register screen, personalized greeting, floating balloon animation, sparkle button, and an owner-only session monitor.

## Run in Visual Studio Code
1. Install Node.js 18 or newer.
2. Open this folder in VS Code.
3. In the terminal run `npm install`.
4. Copy `.env.example` to `.env`.
5. Set a long random `SESSION_SECRET` and a strong `ADMIN_PASSWORD`.
6. Run `npm run dev`.
7. Open http://localhost:3000.

## User flow
- First-time visitors choose **Create account**, enter full name, username and password.
- Returning visitors choose **Log in** with username and password.
- After login, the personalized Happy New Year in Advance card opens.
- The card includes a long New Year wish, animated floating balloons, and a sparkle effect.
- The owner can expand **Website owner · Session monitor**, enter the admin password, and view short session fingerprints.

## Security / deployment
- Session IDs are bearer credentials. The dashboard intentionally shows only short fingerprints, not complete session tokens.
- The monitor can inspect only sessions created by this application, not sessions for a visitor's other websites or accounts.
- Demo user accounts are held in memory and are lost when the Node process restarts. Use a persistent database and production-ready account management before public launch.
- GitHub Pages cannot run this Node/Express backend. Deploy the server to a Node.js hosting provider and use HTTPS.
- Tell visitors clearly that this site uses login sessions and that the site owner can see session activity. Follow applicable privacy and data-protection laws.
- Do not commit `.env`, database files, passwords, or secrets to GitHub.
- Before production, add rate limiting, CSRF protection, secure password reset, persistent storage, and appropriate retention controls.
