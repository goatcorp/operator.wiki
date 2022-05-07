# Guide
If you want to update your reader information, send an email to the Operator with the subject line `[op] update`. The body of the email follows the same conventions as subscribing. If you specify a field but leave it empty, that will be interpreted as deleting the value (unless you try to delete the reporting interval).

# Example
```
github:
interval: 3h
```

This deletes any stored GitHub username, and adjusts your report interval to 3 hours.

```
interval: 30m
```

This adjusts your report interval to 30 minutes, without affecting your stored GitHub username.

After sending the update request, you will receive a confirmation email.