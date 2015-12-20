### The Basics

CalendarToSlack looks at our Outlook calendar and updates your Slack presence to *Away* whenever you have an event. An away message specific to the calendar event is shown next to your Slack name. The away message is controllable via a custom filter (see [Custom Away Messages](#custom-away-messages)).

![image](https://cloud.githubusercontent.com/assets/1224017/11919799/a297140c-a721-11e5-8df5-cc96bc3e9af5.png)

- **Presence** - Slack's presence, *Away* or *Auto*. *Away* is displayed as gray and italicized.
- **Away Message** - The away message set by CalendarToSlack, e.g. `| Meeting`.

### Calendar Event Statuses

When you create an Outlook event, its default status is "Busy". You can set more specific statuses like "Out of Office" or "Working Elsewhere:

![image](https://cloud.githubusercontent.com/assets/1224017/11919746/aba09fa6-a720-11e5-8d84-1d2ab0b964ce.png)

CalendarToSlack uses these event status to control your Slack presence.

- "Out of Office" and "Busy" events mark you *Away* in slack.
- "Free", "Working Elsewhere", and "Tentative" don't mark you *Away*, but will still use [custom away messages](#custom-away-messages).

### Custom Away Messages

CalendarToSlack uses the calendar event's status (e.g. "Busy" or "Tentative") and subject (e.g. "Rob's Awesome Meeting") to set a custom away message as part of your Slack last name. The default away messages are `Away` for "Busy" calendar events and `OOO` for "Out of Office" events.

You can configure a **whitelist** to set more specific away messages based on the event's subject. If the subject matches (case insensitive) a token in the whitelist, the token from the whitelist will be used as the away message.

**Example:** If the whitelist contains the tokens `Meeting` and `Lunch`, and an event occurs with the subject "Rob's Awesome Meeting", the away message will be `Meeting` (and not `Rob's Awesome Meeting`).

Away messages are also used with "Free", "Working Elsewhere", and "Tentative" events. For these, if a token in the whitelist matches the event subject (e.g. `Lunch`), it'll be used for the away message even though your Slack presence will remain *Active* (green). For these default-*Active* calendar events, if no whitelist match is found, no away message will be set.

### The `/back` Slash Command

**TODO**