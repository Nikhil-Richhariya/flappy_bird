# Flappy Bird - Self Hosted Game

A lightweight, zero-dependency HTML5 canvas game hosted entirely on an old Moto G5 Plus Android phone.

This project demonstrates how to turn an upcycled mobile device into a 24/7 web server using Termux, Node.js, and Cloudflare Tunnels—capable of serving a fully playable game to the public internet without any cloud hosting fees.

🛠️ The Tech Stack
Frontend: Vanilla HTML, CSS, and JavaScript (Client-side rendering & physics)

Server Environment: Termux (Linux environment for Android)

Web Server: Node.js http-server

Network Routing: Cloudflare Quick Tunnels (cloudflared)

Session Management: tmux

🚀 How It Was Deployed (Step-by-Step)
Environment Setup: Installed Termux on the Android device and updated packages (pkg update && pkg upgrade).

File Transfer: Used scp (Secure Copy) over SSH to move the index.html and custom image assets from a PC to the phone's local storage.

Power Management: * Acquired WakeLock via the Termux notification to prevent the CPU from sleeping.

Disabled Android's native battery optimization for the Termux app to prevent the OS from killing the background process.

Server Initialization: Spun up a local web server inside a tmux session to ensure it persists after closing the SSH connection:

```http-server -p 8080```

Public Exposure: Opened a split tmux pane and launched a Cloudflare Quick Tunnel to route public traffic to the local Android port:

```cloudflared tunnel --url http://localhost:8080```

⚠️ The Catches & Limitations
Hosting a public web server on a smartphone comes with a few unique hardware and network bottlenecks:

Temporary URLs: This project currently uses Cloudflare Quick Tunnels, which generates a random *.trycloudflare.com link. If the phone restarts or the tunnel connection drops, the URL changes permanently. (A permanent domain and Cloudflare Zero Trust setup is required for a static link).

Concurrent Traffic Spikes: While the phone handles zero game-logic processing (it's all client-side), an old Android Wi-Fi antenna can struggle with thousands of simultaneous HTTP requests. Sudden viral traffic spikes might result in dropped packets or temporary Cloudflare rate-limiting.

Thermal Throttling: Keeping an active network tunnel open 24/7 generates heat. The device needs to be kept in a well-ventilated area, and screen-off commands (termux-wake-lock) are essential to prevent screen burn-in and reduce battery temperature.

Asset Size Limits: Because the server runs on mobile Wi-Fi bandwidth, large audio or image files will create massive bottlenecks. All game physics and sound synthesis (Web Audio API) are generated strictly via code to keep the payload under a few kilobytes.

Check out more applied engineering and mobile server projects over on Instagram: @farzi_code
