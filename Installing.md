## Prerequisites

- CalendarToSlack needs to run on the same network as your Microsoft Exchange server. It will auto-discover the server and use configured credentials to authenticate/authorize.

## Bare Minimum

Runs the app, but doesn't have support for slash commands or custom messages.

### Create a Slack application

https://api.slack.com/applications

The application `Redirect URI` should point to the URL that you're running CalendarToSlack at. CalendarToSlack has an [HTTP server that runs on port 40042](https://github.com/robhruska/CalendarToSlack/blob/master/CalendarToSlack/Http/HttpServer.cs#L53) to handle OAuth callbacks during Slack Application authorization.

Here's how ours is set up:

![image](https://cloud.githubusercontent.com/assets/1224017/13204725/fbf9c042-d89c-11e5-8357-ff94426516d4.png)

### Create a `config.txt` file in `%appdata%/CalendarToSlack` and add the following contents:

```
# Credentials used to request data from the discovered Microsoft Exchange Server.
ExchangeUsername=foo@example.com
ExchangePassword=<value>

# Slack application identity (for the Slack application you created above).
SlackApplicationClientId=<value>
SlackApplicationClientSecret=<value>

# Icon to use when posting messages to Slack (optional).
SlackbotPostIconUrl=<icon url>
```

### Build and Run

- Open Visual Studio
- Build a `Release` build
- Run `bin/Release/CalendarToSlack.exe`

Visit `http://localhost:40042/` to hit the landing page.

## Adding support for Custom Messages

*TODO. Involves manually adding users' slack API tokens into the database file.*

## Adding support for slash commands

*TODO - Involves either 1) setting up an AWS API Gateway -> Lambda -> SQS pipeline, or 2) code additions that support direct Slack-to-CalendarToSlack API calls.*