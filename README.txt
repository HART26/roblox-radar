ROBLOX RADAR — iPhone web app prototype

WHAT IT DOES
- Home-screen-style gaming companion interface
- Demonstration player radar and sample player list
- Local Robux spending tracker (stores totals in this browser on this device)

IMPORTANT LIMITATION
This prototype does not connect to Roblox or display real players. iOS does not allow an ordinary companion app to inject ESP or draw live through-wall outlines over Roblox. The player radar is a visual demo only.

HOW TO PUT IT ON YOUR IPHONE
The files must first be hosted on an HTTPS website. A simple option is GitHub Pages:
1. Sign in to GitHub and create a new public repository named roblox-radar.
2. Upload all files from this folder to the repository's top level.
3. In the repository, open Settings -> Pages.
4. Under Build and deployment, choose Deploy from a branch; select main and /(root), then Save.
5. Wait for GitHub Pages to publish the site. Open the published HTTPS URL in Safari on your iPhone.
6. Tap Share -> Add to Home Screen -> Add.

Do not open index.html as a local file if you want installation as a web app; service worker/offline support requires HTTPS or localhost.
