# Guide
To subscribe to updates, send an email to [caprine.operator@outlook.com](mailto:caprine.operator@outlook.com) with the subject: `[op] subscribe`. In the message body, include the following:
Field|Description
---|---
`github`|(Optional) Your GitHub username, which will (eventually) be used for highlighting sections of the report emails.
`interval`|How often Caprine Operator should send you updates when they are available. This field expects a value that can be parsed as a [`time.Duration`](https://pkg.go.dev/time#ParseDuration).

# Example
```
github: yourgithub
interval: 6h30m
```

If your email was well-formed, you will receive a confirmation email from Caprine Operator. Be sure to add the Operator to your Safe Senders list, or its updates will probably be flagged as spam.

If you don't get a confirmation email, you probably did something dumb like ask for a negative reporting interval.