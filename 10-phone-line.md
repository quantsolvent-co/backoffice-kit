# 10 Business phone line (optional)

Goal: one number you give out everywhere, so your cell never ends up on a lead list.

- **Buy a local number** from Twilio and point its voice webhook at a small TwiML response that forwards to your cell, passing the caller's ID through.
- **Recording:** if you record calls, play a short consent notice first and know your state's rule (some states require every party's consent). Transcribe recordings with a speech-to-text API and file the transcript with the client's record.
- **Text messages:** forwarding or sending business texts in the US needs A2P 10DLC (application-to-person, 10-digit long code) registration of your brand and use case. Approval takes days; start early.
- **Monitor it:** a small health check that alerts once per incident if the forwarding stops working, based on the line's own error log.
