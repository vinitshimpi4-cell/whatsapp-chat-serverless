# WhatsApp-Style Serverless Chat App

A real-time, WhatsApp-style web chat built fully serverless on AWS — no servers to manage, near-zero cost when idle.

**Built by Vinit Shimpi** · #buildwithvinit
[LinkedIn](https://www.linkedin.com/in/vinit-shimpi-7a432b436/) · [GitHub](https://github.com/vinitshimpi4-cell)

## Architecture

```
Browser (index.html, WhatsApp-style UI)
        │  wss://  WebSocket connection
        ▼
Amazon API Gateway (WebSocket API, prod stage)
        │
        ├── $connect      ──► Lambda: ConnectFunction
        ├── $disconnect   ──► Lambda: DisconnectFunction
        ├── sendMessage   ──► Lambda: SendMessageFunction
        └── $default      ──► Lambda: DefaultFunction
                                    │
                                    ▼
                        Amazon DynamoDB (ConnectionsTable)
                        stores live connection IDs (TTL enabled)
```

One CloudFormation template (`cloudformation.yaml`) creates **all 20 resources** automatically:

| Resource | Count | Purpose |
|---|---|---|
| DynamoDB table | 1 | Stores active WebSocket connection IDs, `PAY_PER_REQUEST`, TTL cleanup |
| IAM role | 1 | Least-privilege permissions for the Lambda functions |
| Lambda functions (Node.js 22) | 4 | One per route: connect, disconnect, sendMessage, default |
| API Gateway WebSocket API | 1 | Real-time two-way connection |
| Integrations + Routes + Permissions | 4 each | Each route wired to its own Lambda |
| Stage (`prod`) | 1 | Live deployment stage |

Message flow: when a user sends a message, `SendMessageFunction` reads all connection IDs from DynamoDB and pushes the message to every connected user through API Gateway. Stale connections are pruned automatically.

## Deploy the backend (AWS Console GUI, ~5 minutes)

No CLI, no manual resource creation — one YAML upload does everything.

1. Sign in to the **AWS Management Console** and select region **Asia Pacific (Mumbai) ap-south-1** (top-right region selector).
2. Open **CloudFormation** → **Create stack** → **With new resources (standard)**.
3. Under *Prepare template* choose **Choose an existing template**, then **Upload a template file** and select `cloudformation.yaml` from this repo. Click **Next**.
4. Give the stack a name, for example `whatsapp-chat`. Click **Next**, then **Next** again.
5. At the bottom, tick the acknowledgement: *"I acknowledge that AWS CloudFormation might create IAM resources."*
6. Click **Submit** and wait until the stack status shows **CREATE_COMPLETE** (usually 2–3 minutes).
7. Open the stack's **Outputs** tab and copy the **`WebSocketUrl`** value. It looks like:
   `wss://xxxxxxxxxx.execute-api.ap-south-1.amazonaws.com/prod`
8. Open `index.html`, find `const WS_URL` at the top of the script, and paste your URL there:
   `const WS_URL = "wss://xxxxxxxxxx.execute-api.ap-south-1.amazonaws.com/prod";`

> Upload the single `cloudformation.yaml` file — not a zip. Uploading a zip causes a "null byte is not allowed" error.

## Use the chat UI

1. Make sure `WS_URL` in `index.html` is set to your stack's `WebSocketUrl` (step 8 above). If it still says `YOUR-API-ID`, the join screen will remind you.
2. Open `index.html` in your browser (double-click the file, or serve it via GitHub Pages).
3. Enter **your name** and click **Join chat** — connection is automatic.

### Test with two users

Open `index.html` in **two browser tabs** (or share the file/link with a friend):

- Tab 1: name `Vinit`, join.
- Tab 2: a different name, join.
- Send a message from one tab — it appears instantly in the other, with join notices, timestamps and WhatsApp-style bubbles/ticks.

## Cost

Designed to stay **near-zero** for learning/demo use:

- **Lambda** — pay per request; idle = no charge.
- **API Gateway WebSocket** — pay per message/connection-minute; idle = ~nothing.
- **DynamoDB** — `PAY_PER_REQUEST` billing; no provisioned capacity, idle = no charge.
- **CloudFormation** — free.

There are no EC2 instances, load balancers or NAT gateways in this stack, so nothing charges by the hour.

## Cleanup (delete everything)

1. AWS Console → **CloudFormation** → select your stack (e.g. `whatsapp-chat`).
2. Click **Delete** → **Delete stack** and confirm.
3. Wait for `DELETE_COMPLETE`. This removes the API, all 4 Lambdas, the DynamoDB table and the IAM role in one go.

## Files in this repo

| File | What it is |
|---|---|
| `cloudformation.yaml` | Single-file CloudFormation template (20 resources, 4 Lambda integrations) |
| `index.html` | WhatsApp-style chat UI — set `WS_URL` in code once, join with name only |
| `README.md` | This guide |

## Notes

- Integrations use `ApiId: !GetAtt ChatWebSocketApi.ApiId` — using `!Ref` here resolves to an invalid account-qualified ID and the stack rolls back.
- The UI connects with `?username=<name>` so join notices show the real name instead of "Anonymous".
- Region in the URL must match where you deployed (`ap-south-1` if you followed the steps above).

---

**Vinit Shimpi** · AWS | DevOps · #buildwithvinit
[LinkedIn](https://www.linkedin.com/in/vinit-shimpi-7a432b436/) · [GitHub](https://github.com/vinitshimpi4-cell)
