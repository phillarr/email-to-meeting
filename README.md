# Email to Meeting: From Inbox Request to Calendar Invite

Turns an email like "Can we have a call tomorrow at 2pm?" into a calendar event with a video link, an invitation and a reply. If the request is vague or the slot is taken, it prepares a draft for you to review instead.

<!-- Once the video is published, add the badge and thumbnail (and whitelist thumbnail.jpg):
[![Watch the video](https://img.shields.io/badge/YouTube-Watch%20the%20walkthrough-red?logo=youtube)](<VIDEO_URL>)

[![Watch the video on YouTube](thumbnail.jpg)](<VIDEO_URL>)
-->

Example (fictional demo data). The email, received on Tuesday, December 15, 2026:

```
Can we have a call tomorrow at 2pm about the Q1 rollout?
I'd like to go over the timeline and who owns the training sessions.
```

The event it created:

```
Sync with Laura Fontaine: Q1 rollout timeline
Wed 16/12/2026 14:00 - 14:30
Laura wants a call to go over the Q1 rollout timeline and who owns the training sessions.
```

> People and data in this demo are fictional. Any resemblance to real people is purely coincidental.

---

## How it works

A [Make](https://www.make.com) scenario with 10 modules and 4 route filters, set to run every 15 minutes:

```
Gmail › Watch emails
  → Anthropic Claude › Simple Text Prompt     (reads the request, returns JSON)
  → JSON › Parse JSON
  → Router
      ├─ [filter: Vague request, status = ambiguous]
      │    → Gmail › Create a draft email      (asks for a precise day and time)
      └─ [filter: Clear request, status = clear]
           → Google Calendar › Get Free/Busy Information
           → Router
               ├─ [filter: Slot free, 0 busy periods]
               │    → Google Calendar › Create an Event   (video link + invitation)
               │    → Gmail › Reply to an email
               └─ [filter: Slot busy, 1 or more busy periods]
                    → Gmail › Create a draft email        (asks for another time)
```

| # | Step | Role |
|---|------|------|
| 1 | Gmail › Watch emails | Picks up unread inbox emails from one sender, 5 at most per run, and marks them as read. |
| 2 | Anthropic Claude › Simple Text Prompt | Decides whether the email is a meeting request and extracts the details, as JSON. |
| 3 | JSON › Parse JSON | Splits the answer into fields. |
| 4 | Router | Vague request, or clear request. An email that isn't a meeting request matches neither route. |
| 5 | Gmail › Create a draft email | Vague: a draft in the same thread that asks which day and time work best. |
| 6 | Google Calendar › Get Free/Busy Information | Clear: looks for busy periods between the start and the end of the meeting. |
| 7 | Router | Slot free, or slot busy. |
| 8 | Google Calendar › Create an Event | Free: creates the event with the sender as guest, adds a video conference and sends the invitation. |
| 9 | Gmail › Reply to an email | Confirms in the same thread, with the date written in full and the video link. |
| 10 | Gmail › Create a draft email | Busy: a draft in the same thread that asks for another time. |

### What the AI step returns

| Field | Content |
|---|---|
| `is_meeting_request` | `true` or `false` |
| `status` | `clear`, `ambiguous`, or `null` when the email isn't a meeting request |
| `start` | ISO 8601 with the time zone offset, e.g. `2026-12-16T14:00:00+01:00`, or `null` |
| `duration_minutes` | number, 30 when the email gives no duration |
| `title` | `Sync with <first name> <last name>: <topic>` |
| `description` | one sentence on what the sender wants to discuss |
| `attendee_name` | the name in the signature, or the sender name if there is none |
| `attendee_email` | the sender's address |
| `reason` | one short sentence explaining the decision |

The rules behind it:

1. Relative dates ("tomorrow", "Thursday") are counted from the date the email was **received**, never from the current time.
2. `clear` needs one specific day **and** one specific time. Anything missing, vague, or with several options is `ambiguous`.
3. Never invent a day, a time or a duration that isn't in the email.
4. A weekday name means the next such day after the received date.
5. A time without am/pm between 1 and 7 means the afternoon.
6. Return only the JSON object: no Markdown, no code fences, no text around it.

The instructions were removed from the file. Write your own from the rules above, above the `--- EMAIL ---` block, which already maps the received date, the sender, the subject and the body.

---

## Setup

### Prerequisites
- A Make account
- A Gmail account
- A Google Calendar

### 1. Import the workflow
In Make, create a new scenario, open the `⋯` menu and choose **Import Blueprint**, then select `Email_to_Meeting.json`.
After you import it, connect your own accounts. The connections were removed from the file.

### 2. Configure the steps
- **Gmail (watch)**: replace `sender@example.com` with the sender you test with. Folder `INBOX`, unread only, mark as read: yes, limit 5.
- **Anthropic Claude**: model `claude-haiku-5-5`, max tokens `1000`. Write your instructions, and set your own time zone in them **and** in the `RECEIVED DATE` line (`Europe/Paris` by default).
- **Google Calendar (free/busy and event)**: replace `your-calendar@example.com` with your calendar in both modules.
- **Google Calendar (event)**: keep the video conference on and **Send updates** to all guests, so the invitation goes out with the link.
- **Gmail (reply)**: the date format also uses `Europe/Paris`, change it to your time zone.
- **Reply and draft texts**: adapt them to your own style.
- Set the schedule (15 minutes by default) and switch the scenario on once your tests are done.

---

## Test it

Send these from the address you set as the sender. A clear request sends a real invitation and a real reply.

1. **Clear, slot free**: "Can we have a call tomorrow at 2pm?" An event, an invitation and a reply are expected. This is the route shown in the video.
2. **Vague**: "Could we meet sometime next week?" A draft that asks for a day and time is expected.
3. **Clear, slot busy**: ask for a time when your calendar already has an event. A draft that asks for another time is expected, and no event.
4. **Not a meeting request**: for example an invoice. The scenario should stop at the first router.

Only the first case was run for the demo. Test the other three with your own emails before you switch the scenario on.

---

## Cost

The demo run (clear request, free slot) used 6 operations and 6.22 Make credits.

---

## Notes

- **AI can make mistakes.** It can misread a date, a time or a name. Clear requests are booked and confirmed without asking you first, so check the first meetings closely. This project is provided as is, with no guarantee of accuracy.
- Keep the sender filter while you test. Without it, any unread email in the inbox is read by the AI step, and anyone who writes a clear request can book a free slot.
- The free/busy check covers the calendar you select, not the other ones you may have.
- People and data in this demo are fictional. Any resemblance to real people is purely coincidental.

---

## License

[MIT](LICENSE)
