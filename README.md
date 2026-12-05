# Kick Ball

Swipe through a football to kick it down a long room. The ball flies, curves, bounces and rolls back to you on a sloped floor. It is 3D, made with [OGL](https://github.com/oframe/ogl), with a retro pixel look.

Status: in development.

## Run locally

The game is one `index.html` with no build step. Serve the folder with any static server:

```
python -m http.server 8080 --bind 0.0.0.0
```

- On this PC, open `http://localhost:8080`.
- On a phone on the same Wi-Fi, open `http://<PC LAN IP>:8080`. Find the LAN IP with `ipconfig` (the "IPv4 Address" line).
- If the phone cannot connect, allow Python through the Windows Firewall for private networks.
- Add `?nogl` to the URL to see the no-WebGL fallback message.
