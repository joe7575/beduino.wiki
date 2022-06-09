// Send a message via router.
func send_msg(address, msg) {
  system(0x040, address, msg);
}
### recv_msg

Receive a message via router.
Function returns the sender address or 0.

- *buff* is for the message
- *size* is the size of *buff* in words

```c
recv_msg(buff, size)
```

### publish_msg

Send a message to the broker.

- *topic* is the message topic number
- *msg* is message payload (array/string)

```c
publish_msg(address, topic, msg)
```

### request_msg

Read a message from the broker.
Function returns 1 (success) or 0 (no msg).

- *topic* is the message topic number
- *buff* is for the message
- *size* is the size of *buff* in words

```c
request_msg(address, topic, buff, size)
```

