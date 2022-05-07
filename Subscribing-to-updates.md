To subscribe to updates, send an email to <TBA> with the subject: `[op] subscribe`. In the message body, include the following:
Field|Description
---|---
`github`|(Optional) Your GitHub username, which will (eventually) be used for highlighting sections of the report emails.
`interval`|How often Caprine Operator should send you updates when they are available. This field expects a [`time.Duration`](https://pkg.go.dev/time#ParseDuration).

### Example
```
github: yourgithub
interval: 6h30m
```