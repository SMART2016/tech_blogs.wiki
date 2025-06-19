# How to Expose Your Local Web App and API Using Your GoDaddy Domain — for Free!

Ever wished you could share your locally running web app with others using your own custom domain? Whether you're demoing your product or testing a chatbot interface, exposing services running on your local machine — especially when you're on a dynamic home IP and don't want to mess with routers or DNS scripts — can be a pain.

Thankfully, with **Cloudflare Tunnel**, you can expose both your local **frontend** and **backend API** to the internet using your **GoDaddy domain** or any other custom domain you may be owning , complete with **HTTPS**, **subdomain support**, and **no need for a static IP** or port forwarding. Best of all, it's **completely free**.

---

## What Are We Building?

You have:

* A Python backend API (e.g., Flask/FastAPI) running locally, say on `localhost:5000`
* A frontend (e.g., React/Vite/HTML app) running locally on `localhost:3000`
* A domain purchased on GoDaddy (e.g., `myawesomeapp.com`)
* A dynamic IP (home internet) and **no** interest in port forwarding or using a cloud server

You want:

* `https://myawesomeapp.com` to point to your **frontend**
* `https://api.myawesomeapp.com` to point to your **backend API**
* Both URLs accessible securely (HTTPS), via your GoDaddy domain

---

## Diagram: How It Works

```mermaid
flowchart TD
    subgraph Cloudflare
        CF1["Cloudflare DNS"]
        CF2["Cloudflare Edge Proxy"]
        TUNNEL[Cloudflare Tunnel]
    end

    subgraph LocalMachine
        LOCAL_APP["Frontend App :3000"]
        LOCAL_API["Backend API :5000"]
        CF_AGENT["cloudflared"]
    end

    Browser[User Browser] --> CF1 --> CF2
    CF2 -->|https://myawesomeapp.com| TUNNEL --> LOCAL_APP
    CF2 -->|https://api.myawesomeapp.com| TUNNEL --> LOCAL_API
    TUNNEL --> CF_AGENT
    CF_AGENT --> LOCAL_APP
    CF_AGENT --> LOCAL_API
```

Your local services stay behind NAT/firewall. The `cloudflared` agent on your machine creates an outbound tunnel to Cloudflare, and Cloudflare handles all public traffic over HTTPS.

---

## Step-by-Step Guide

### 1. Sign Up & Add Your Domain to Cloudflare

* Create a free Cloudflare account.
* Click **Add Site** and enter your GoDaddy domain.
* Select the **Free Plan**.
* Cloudflare will ask you to update your domain's nameservers.

### 2. Change DNS in GoDaddy to Use Cloudflare

* Log into GoDaddy > Your Domain > Manage DNS
* Change the nameservers to the ones provided by Cloudflare (e.g., `logan.ns.cloudflare.com` and `rihana.ns.cloudflare.com`)
* Wait for Cloudflare to show your domain as "Active"

Now all DNS settings for your domain will be managed through Cloudflare — not GoDaddy.

### 3. Install `cloudflared`

This is the agent that creates the tunnel from your machine to Cloudflare:

* **macOS**: `brew install cloudflare/cloudflare/cloudflared`
* **Linux**: use apt/yum based on your distro
* **Windows**: Download the binary or install via Scoop/Chocolatey

Check installation with:

```bash
cloudflared --version
```

### 4. Create and Run a Tunnel

From Cloudflare Dashboard:

* Go to **Zero Trust** > **Access** > **Tunnels**
* Click **Create Tunnel**, give it a name (e.g., `my-tunnel`)
* Follow the instructions to authenticate:

```bash
cloudflared tunnel login
```

* After logging in via browser, create the tunnel:

```bash
cloudflared tunnel create my-tunnel
```

* Then configure routing with a config file.

Create a `config.yml`:

```yaml
tunnel: my-tunnel
credentials-file: /home/youruser/.cloudflared/my-tunnel.json

ingress:
  - hostname: myawesomeapp.com
    service: http://localhost:3000
  - hostname: api.myawesomeapp.com
    service: http://localhost:5000
  - service: http_status:404
```

Start the tunnel:

```bash
cloudflared tunnel run my-tunnel
```

Cloudflare will automatically create the DNS records for you.

### 5. Test It Out!

* Go to `https://myawesomeapp.com` → should load your frontend
* Go to `https://api.myawesomeapp.com` → should hit your Python API

Congrats! You're serving a local app over HTTPS on your real domain!

---

## Bonus: Secure Your Demo with Cloudflare Access

If you don’t want the world to access your exposed app, you can add authentication:

* Go to **Zero Trust** > **Access** > **Applications**
* Create an Access Policy (e.g., only allow your email to access the app)

You’ll get a login screen before accessing your app — perfect for demos.

---

## Why Cloudflare Tunnel?

* **No static IP** or port forwarding
* **HTTPS out of the box**
* **Use your real domain and subdomains**
* **Free for development, testing, and demos**
* **No servers needed** — just your laptop and a browser

You could also try tools like `localtunnel` or `ngrok` for quick tests, but they either don’t support custom domains or require a paid plan for HTTPS + custom subdomains.

Cloudflare Tunnel is by far the most powerful and free option for this use case.

---

## Final Thoughts

This setup is perfect for building in public, demoing to clients, or quickly showing off your project — all without deploying to the cloud. Once you're done, just stop the `cloudflared` tunnel and your app disappears from the web.

So go ahead — plug your domain in, run the tunnel, and ship that chat agent demo like a boss 🚀
