# Chat Functionality
## Specifications
This will be using IRC Specification as a Base/Reference.

https://datatracker.ietf.org/doc/html/rfc1459

### Message Format
https://datatracker.ietf.org/doc/html/rfc1459#section-2.3
```
<message>  ::= [':' <prefix> <SPACE> ] <command> <params> 
<prefix>   ::= <nick> [ '!' <user> ] [ '@' <host> ]
<command>  ::= <letter> { <letter> } | <number> <number> <number>
<params>   ::= <SPACE> [ ':' <trailing> | <middle> <params> ]
```
