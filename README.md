PodPlay 🎀

A Spotify player styled like a classic iPod: click wheel navigation, now-playing screen, search, and real playback via the Spotify Web Playback SDK, running entirely in the browser.

Features
iPod-style click wheel UI (drag to skip next/previous track)
Live now-playing screen with album art, progress bar, and audio visualizer
Search and queue tracks directly from Spotify's catalog
Play / pause / skip controls
Spotify OAuth login via Authorization Code with PKCE (no backend or client secret required)
Requirements
A Spotify Premium account (required by Spotify's Web Playback SDK — free accounts will hit an account_error)
A Spotify Developer app (Client ID) — see Spotify Setup below
Tech Stack
Plain HTML / CSS / JavaScript, no build step or framework
Spotify Web Playback SDK
Spotify Web API (search, playback control)
Hosted on AWS EC2 with Nginx + Let's Encrypt SSL
Spotify Setup
Go to the Spotify Developer Dashboard and create an app.
Copy the Client ID and paste it into the CLIENT_ID constant near the top of the <script> block in index.html.
Under Settings → Redirect URIs, add the exact URL where the site is hosted (e.g. https://your-domain.duckdns.org/). This must match exactly, including trailing slash.
Under Users and Access, add the Spotify account email of anyone who needs to log in.

⚠️ Spotify apps start in Development Mode, limited to 5 authenticated users, and the app owner must have an active Premium subscription for the app to function at all. A wider public release requires applying for Extended Quota Mode, which currently requires a registered business and 250,000+ monthly active users.

Local Development

Since this is a static site, any local web server works. For example:

bash
python3 -m http.server 8080

Then visit http://localhost:8080, and register that same URL as a Redirect URI in your Spotify app settings for local testing.

Deployment (AWS EC2)
Launch a t2.micro/t3.micro Ubuntu 22.04 EC2 instance (free tier eligible).
Security Group: allow SSH (22, restricted to your IP), HTTP (80), and HTTPS (443) from anywhere.
Install Nginx:
bash
   sudo apt update
   sudo apt install nginx -y
Clone this repo into /var/www/podplay-site and point Nginx's root at that folder.
Point a free domain (e.g. via duckdns.org) at the EC2 instance's public IP.
Issue a free SSL certificate:
bash
   sudo apt install certbot python3-certbot-nginx -y
   sudo certbot --nginx -d your-domain.duckdns.org
Update the Spotify app's Redirect URI to match the final HTTPS URL.
Continuous Deployment

This repo auto-deploys to EC2 on every push to main via GitHub Actions (.github/workflows/deploy.yml), which SSHs into the server and runs git pull.

Required repo secrets (Settings → Secrets and variables → Actions):

Secret	Value
EC2_HOST	EC2 public IP or domain
EC2_USER	ubuntu
EC2_SSH_KEY	Private key authorized for deploy access on the server
Project Structure
podplay/
├── index.html          # entire app: markup, styles, and JS
└── .github/
    └── workflows/
        └── deploy.yml   # auto-deploy to EC2 on push to main
Notes
Tokens are stored in sessionStorage, per browser session: each visitor authenticates with their own Spotify account independently.
No backend, no database, no server-side secrets: the entire OAuth flow runs client-side using PKCE.
