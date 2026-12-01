# Roundtable Trivia
A dependency-free Node.js multiplayer pub trivia website. One phone per team, up to 100 team devices per room. No player accounts.

## Run locally
Install Node.js 20 or newer. In this folder run `npm start`. Open http://localhost:3000 on the host computer. For other devices on the same Wi-Fi, open http://YOUR-COMPUTER-LAN-IP:3000 on the host as well, so the room link and QR code use the reachable address. Allow inbound TCP port 3000 through your firewall if necessary. Some corporate Wi-Fi networks isolate devices; online hosting is preferable.

## Publish online (Render example)
1. Create a GitHub repository and upload the contents of this folder (server.js, index.html, package.json, README.md).
2. Sign in at https://render.com and create a Web Service connected to the repository.
3. Select Node as runtime, `npm install` as build command, and `npm start` as start command. Use one instance. The application automatically listens on the PORT supplied by the host.
4. Choose an instance plan suitable for the event; check current pricing and sleep behavior. A continuously running instance is preferable. Deploy and open the HTTPS URL assigned to the service.
5. Create a test room and join it from a separate phone using cellular data. Check the countdown, score reveal, and final results. Before the event, run a rehearsal with several teams. This project has not been load-tested with 100 real phones.

## Run your event
Open the website, choose Set up trivia, edit the 20 sample questions or add your own, and create the room. Project the host screen. Each team picks one captain to scan the QR code or visit the displayed link, and enters a unique name. Start only after everyone joins; new teams cannot join once started. Questions appear on phones and the host display. One answer per team per question, locked on submission. A question automatically reveals when its timer expires, or the host may close it early. Advance manually. Scores are 1,000 for correct plus up to 500 based on remaining time at server receipt; wrong or missing answers score zero. Ties share rank. At the end click Show final results.

## Important limitations
Rooms and scores are stored in server memory, expire after 12 hours, and disappear on restart/redeploy; use a single instance, avoid redeploying during the event, and screenshot final scores. This is a private-event prototype, not a hardened public service. The host token and team token are kept in browser local storage; keep host device private. Use different browser profiles for host and player testing. QR images use a third-party QR service (api.qrserver.com) which receives the public room URL; the plain join link and code work independently. Polling is roughly once per second; network delays may affect speed bonuses. Questions are not persisted until exported or a room is created. No live public URL is provisioned by this package. Hosting requires an account and deployment by you.
