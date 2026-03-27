# VS Code Local LLM Setup

Connect a local LLM to VS Code on Windows with zero cloud dependency — complete confidentiality, unlimited tokens, full control.

## 🎯 Why Local LLM?

When you use cloud-based AI services, your code is sent to external servers. For commercial projects, NDA-protected code, or sensitive data — that's a dealbreaker.

**Local LLM gives you:**
- ✅ Code stays within your network — zero data transmission
- ✅ No token limits — unlimited usage
- ✅ No subscriptions — run on your hardware
- ✅ Works offline — complete independence
- ✅ Full control — choose models, context size, speed

## 📋 Prerequisites

You need:
1. **VS Code** (latest version)
2. **Continue extension** (VS Code Marketplace)
3. **Local LLM server** running an OpenAI-compatible API
   - Recommended: Open WebUI + Ollama over HTTPS
   - Must have self-signed SSL certificate

## 🚀 Step 1: Install Continue Extension

1. Open VS Code
2. Go to **Extensions** (`Ctrl + Shift + X`)
3. Search for **"Continue"**
4. Click **Install**

That's it. Continue is now ready.

## 🔐 Step 2: Fix SSL Certificate Issue

If your server uses a self-signed certificate, Continue will fail with:
```
self signed certificate in certificate chain
```

### Option A: Trust Your CA Certificate (Recommended)

**Export the certificate:**
1. Open your server URL in Chrome: `https://your-server.lan`
2. Click the **padlock** icon → **Certificate** → **Details**
3. Go to **Details** tab → Click **Export**
4. Choose format: **Base64-encoded ASCII, single certificate (.cer)**
5. Save to: `C:\certs\ai-lab-ca.crt`

**Set environment variable** (PowerShell as Administrator):
```powershell
[System.Environment]::SetEnvironmentVariable("NODE_EXTRA_CA_CERTS", "C:\certs\ai-lab-ca.crt", "User")
```

✅ This is secure — VS Code will only trust your specific certificate while all other SSL checks remain active.

### Option B: Disable SSL Verification (Quick but Less Secure)

⚠️ Only use this if Option A doesn't work.

**Edit VS Code settings** (`Ctrl + Shift + P` → `Preferences: Open User Settings (JSON)`):
```json
{
    "http.proxyStrictSSL": false
}
```

**Set environment variable** (PowerShell as Administrator):
```powershell
[System.Environment]::SetEnvironmentVariable("NODE_TLS_REJECT_UNAUTHORIZED", "0", "User")
```

⚠️ Warning: This disables SSL verification for ALL of VS Code — Git, extensions, updates will ignore invalid certificates. Use only if necessary.

## ⚙️ Step 3: Configure Continue

1. Open VS Code
2. Click **Continue** icon in sidebar (left panel)
3. Click **Settings** (gear icon)
4. Edit `config.yaml`:

```yaml
models:
  - name: My Local Model
    provider: openai
    model: your-model-name
    apiBase: https://your-server.lan/v1
    apiKey: your-api-key-here
    requestOptions:
      verifySsl: false
    roles:
      - chat
      - edit
      - apply
```

**Important:** Use `provider: openai`, not `provider: ollama` — if your server serves models at `/v1/models`, it's OpenAI-compatible.

### Multiple Models Example

```yaml
models:
  - name: Fast Model
    provider: openai
    model: mistral-7b
    apiBase: https://your-server.lan/v1
    apiKey: your-api-key

  - name: Smart Model
    provider: openai
    model: neural-chat-7b
    apiBase: https://your-server.lan/v1
    apiKey: your-api-key

  - name: Local Opus
    provider: openai
    model: your-local-model
    apiBase: https://your-server.lan/v1
    apiKey: your-api-key
```

## 🔄 Step 4: Restart VS Code

**Fully restart VS Code** — don't just reload, close it completely and open again.

Environment variables only load on startup.

## ✨ You're Done!

You now have:
- ✅ Full AI assistant: chat, inline editing, code autocomplete
- ✅ Your code never leaves your network
- ✅ Unlimited tokens — no monthly limits
- ✅ Works completely offline
- ✅ Total control over everything

## 🛠️ Troubleshooting

### "self signed certificate in certificate chain"
- Did you restart VS Code? (Full restart, not reload)
- Is `NODE_EXTRA_CA_CERTS` environment variable set? Check: `$env:NODE_EXTRA_CA_CERTS` in PowerShell
- Try Option B (disable SSL) temporarily to verify the issue is SSL-only

### "Method Not Allowed" or 404 errors
- Check: use `provider: openai` not `provider: ollama`
- Verify your `apiBase` is correct: should be `https://your-server.lan/v1`
- Make sure `/v1/models` endpoint exists on your server

### Model not responding
- Check your LLM server is running
- Verify network connectivity: `ping your-server.lan`
- Check firewall allows HTTPS (port 443)
- Verify `model` name matches actual model on server

### Continue won't connect at all
- Check firewall — Continue needs HTTPS access to your server
- Verify `apiBase` URL is reachable: try opening in browser
- Check `apiKey` is correct

## 📚 Server Setup Reference

### Ollama + Open WebUI (Recommended)

1. **Install Ollama**: https://ollama.ai
2. **Run Ollama server:**
   ```bash
   ollama serve
   ```
3. **Install Open WebUI**: https://github.com/open-webui/open-webui
4. **Run Open WebUI with HTTPS:**
   ```bash
   docker run -d -p 3000:8080 --name open-webui ghcr.io/open-webui/open-webui:main
   ```
5. **Setup self-signed certificate** (nginx reverse proxy recommended)

### Self-Signed Certificate Generation

```powershell
# Generate private key and certificate (Windows PowerShell)
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes -subj "/CN=your-server.lan"

# Verify certificate
openssl x509 -in cert.pem -text -noout
```

## 🔒 Security Notes

- Self-signed certificates are fine for local networks
- Keep your `apiKey` secret — don't share it
- Only expose LLM server to trusted networks
- Consider firewall rules — restrict access to your machine
- Environment variables are user-level — each Windows user has their own

## 📖 Further Reading

- [Continue Documentation](https://continue.dev)
- [Ollama GitHub](https://github.com/jmorganca/ollama)
- [Open WebUI GitHub](https://github.com/open-webui/open-webui)
- [OpenAI API Reference](https://platform.openai.com/docs/api-reference)

## 💡 Tips & Tricks

**Speed up responses:**
- Use smaller models (7B-13B parameters) for real-time chat
- Use larger models (30B+) for deep analysis — run async

**Better context:**
- Configure `contextLength` in Continue settings for longer context
- Use `@codebase` to let Continue search your files

**Multiple servers:**
- You can run multiple LLM servers on different ports
- Add them all to `config.yaml` with different `apiBase` URLs

## 📝 License

MIT

---

**Questions?** Create an issue or check the troubleshooting section.

**Want to contribute?** Pull requests welcome!

**Made this work? Star the repo!** ⭐
