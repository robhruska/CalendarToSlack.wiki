### The Basics

CalendarToSlack looks at our Outlook calendar and updates your Slack presence to *Away* whenever you have an event. An away message specific to the calendar event is shown next to your Slack name. The away message is controllable via a custom filter (see [Custom Away Messages](#custom-away-messages)).

![image](https://cloud.githubusercontent.com/assets/1224017/11919799/a297140c-a721-11e5-8df5-cc96bc3e9af5.png)

- **Presence** - Slack's presence, *Away* or *Auto*. *Away* is displayed as gray and italicized.
- **Away Message** - The away message set by CalendarToSlack, e.g. `| Meeting`. This is done by appending the message to your last name.

### Calendar Event Statuses

When you create an Outlook event, its default status is "Busy". You can set more specific statuses like "Out of Office" or "Working Elsewhere:

![image](https://cloud.githubusercontent.com/assets/1224017/11919746/aba09fa6-a720-11e5-8d84-1d2ab0b964ce.png)

CalendarToSlack uses these event status to control your Slack presence.

- "Out of Office" and "Busy" events mark you *Away* in slack.
- "Free", "Working Elsewhere", and "Tentative" don't mark you *Away*, but will still use [custom away messages](#custom-away-messages).

### Custom Away Messages

**TODO**

### The `/back` Slash Command

**TODO**