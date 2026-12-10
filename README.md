# kosa8 code runner for Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/V5SefC?referralCode=9C_1zs&utm_medium=integration&utm_source=template&utm_campaign=generic)

An HTTP API your agents call to run untrusted or AI-written code. Each request runs in a fresh [kosa8](https://kosa8.com) microVM sandbox with its own Linux kernel, and the sandbox is deleted afterwards. Nothing runs on the Railway service itself, so agent code never touches your Railway project, its variables or its network.

## Deploy

1. Get a kosa8 API key at [app.kosa8.com](https://app.kosa8.com) (API keys). kosa8 Cloud needs a paid plan: pick one at [kosa8.com/pricing](https://kosa8.com/pricing/).
2. Click **Deploy on Railway** and paste it as `KOSA8_API_KEY`. `RUNNER_TOKEN` is generated for you.
3. Open the service URL to try it, or call it:

```bash
curl -s https://YOUR-SERVICE.up.railway.app/run \
  -H "Authorization: Bearer $RUNNER_TOKEN" -H "Content-Type: application/json" \
  -d '{"code": "print(2 + 2)", "language": "python"}'
```

The answer is kosa8's `/v1/run` result: output, exit code and files.

## Variables

| Name | What |
|---|---|
| `KOSA8_API_KEY` | Your kosa8 Cloud API key (required) |
| `RUNNER_TOKEN` | The bearer token callers must send (template generates one) |
| `KOSA8_API_URL` | Optional, default `https://api.kosa8.com` |

No dependencies: one Node file (`server.mjs`).

## License

MIT
