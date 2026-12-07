# alerta-telegram
Pseudo fork of https://github.com/alerta/alerta-contrib/tree/master/plugins/telegram as separate repo

## Chat routing

The chat for an alert is chosen in this order:

1. `TELEGRAM_CHAT_ID_PER_CUSTOMER_SERVICE`: the alert's customer and one of its services match.
2. `TELEGRAM_CHAT_ID_PER_CUSTOMER`: the alert's customer matches.
3. `TELEGRAM_CHAT_ID`.

```python
TELEGRAM_CHAT_ID = '-1001'
TELEGRAM_CHAT_ID_PER_CUSTOMER = {'Customer': '-1002'}
# alerts of Customer with service "security" go to a separate chat
TELEGRAM_CHAT_ID_PER_CUSTOMER_SERVICE = {'Customer': {'security': '-1003'}}
```

`TELEGRAM_FILTER_NOTIFICATION_SEVERITY` and `TELEGRAM_SOUND_NOTIFICATION_SEVERITY` apply to all chats.
