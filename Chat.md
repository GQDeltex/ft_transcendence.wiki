# Chat Functionality
## Specifications
This will be using IRC Command Lingo as Baseline

https://datatracker.ietf.org/doc/html/rfc1459

### Message Format Example
```json
{
  "prefix": "",
  "command": "privmsg",
  "args": {
    "recipient": "test",
    "message": "Hello World!"
  }
}
```
