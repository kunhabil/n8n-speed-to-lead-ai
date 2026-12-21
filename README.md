# Speed to Lead: AI Lead Response Workflow (n8n)

**Every new lead gets a personalised reply in under 60 seconds, 24/7, and is qualified, routed to the right person and logged automatically.**

Built by **Tatkun Habila** with n8n + OpenAI. This demo is configured for a dental clinic, but it adapts to any service business: clinics, cleaning companies, real estate, salons, repairs and agencies.

![Full workflow](screenshots/full-diagram.png)

## The problem

Most service businesses don't lose leads to competitors. They lose them to slow replies. A form submitted at night often isn't seen until the next morning, and by then the customer has booked elsewhere.

## What the workflow does

1. **Capture**: a webhook receives the website form (name, phone, email, service, preferred date, budget, location, message).
2. **Clean**: fields are trimmed and normalised, the phone number is converted to international format, and a lead ID and timestamp are added.
3. **Qualify with AI**: an AI Agent (OpenAI + Structured Output Parser) classifies the request, scores it **hot / warm / cold**, decides whether it's qualified, and writes a personalised SMS and email.
4. **Route**: a Switch node sends the lead to the right staff member (emergency, cosmetic, orthodontics, general check-up, other).
5. **Respond instantly**: the lead gets an SMS (Twilio) and an email (Gmail) using their name and the service they asked for.
6. **Alert staff**: the assigned staff member gets a full summary by email; hot leads also trigger an SMS alert.
7. **Log**: every lead is appended to Google Sheets with its score, assigned staff and delivery status.
8. **Reply to the form**: returns `200 {"status": "received"}`.

**Error handling:** the SMS and email nodes use *Continue on Fail*, so one failed send doesn't stop the rest. A separate Error Trigger workflow emails the admin with the failed node and the lead's details, so no lead is lost.

## Screenshots

| Step | Screenshot |
|---|---|
| Overview | ![](screenshots/00-overview-note.png) |
| Capture and clean | ![](screenshots/01-capture-and-clean.png) |
| AI qualification | ![](screenshots/02-ai-qualify.png) |
| Combine and route | ![](screenshots/03-combine-and-route.png) |
| Assign staff | ![](screenshots/04-assign-staff.png) |
| Merge and instant replies | ![](screenshots/05-merge-and-instant-replies.png) |
| Staff notification and hot-lead alert | ![](screenshots/06-notify-staff-and-hot-alert.png) |
| Log and respond | ![](screenshots/07-log-and-respond.png) |

## Tech stack

n8n · OpenAI (gpt-4o-mini) · Twilio · Gmail · Google Sheets

## Files

- `workflows/speed-to-lead-main.json`: the main workflow
- `workflows/speed-to-lead-error-handler.json`: the error handler workflow

## How to use it

1. In n8n, import both JSON files (**Workflows → Import from File**).
2. Connect your own credentials: OpenAI, Twilio, Gmail, Google Sheets and the n8n API (for the error handler).
3. Replace the placeholders: staff names, emails and phones in the five *Assign Staff* nodes, the Twilio *From* number, `YOUR_GOOGLE_SHEET_ID`, the admin email, and `[CLINIC NAME]` / `[SERVICE AREA]` in the AI prompt.
4. Publish the error handler, then set it as the main workflow's **Error Workflow** in Settings.
5. Point your website form at `https://<your-n8n>/webhook/new-lead`, test it, then publish.

No API keys or secrets are included in this repository.

## Want this for your business?

I build AI automation systems for service businesses. Reach out on [LinkedIn](https://www.linkedin.com/in/tatkunhabila) or X [@_CooKun](https://x.com/_CooKun).
