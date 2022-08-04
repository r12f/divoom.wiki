To help better controlling the device automatically, Divoom Gateway supports schedule config to create tasks based on [cron expressions](https://docs.oracle.com/cd/E12058_01/doc/doc.1014/e12030/cron_expressions.htm).

Cron expression is a very powerful tool to describe a schedule, for examples:

| Cron | Explanation |
|-|-|
| 0/10 * * * * * | Every 10 seconds |
| 0 15 10 * * * | Every day at 10:15:00 AM |
| 0 11 11 11 11 * | Every year on Nov 11 at 11:11:00 AM |

With this, we can easily create a schedule that switches between channels:

```yaml
schedules:
# At 0 seconds in every minute, show clock channel and set brightness to 10 (out of 100).
- cron: "0 * * * * *"
  operations:
  - channel set clock
  - system set-brightness 10

# At 20 seconds in every minute, show clock cloud and set brightness to 30 (out of 100).
- cron: "20 * * * * *"
  operations:
  - channel set cloud
  - system set-brightness 30

# At 40 seconds in every minute, show customPage cloud and set brightness to 80 (out of 100).
- cron: "40 * * * * *"
  operations:
  - channel set customPage
  - system set-brightness 80
```

For more on what operations we support, feel free to check our [Divoom device DSL](https://github.com/r12f/divoom/wiki/Divoom-device-DSL) doc.