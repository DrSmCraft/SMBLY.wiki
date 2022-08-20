# Directives
## Introduction
Directives are essentially strings. Directives allow the programmer to store string values in SMBLY code and to utilize them later.
They are read only and cannot be modified later.

### Directive declarations
Directives are created with the ```DECLARE``` command. 


For example, the following creates a directive named ```greeting``` with a value of ```Hello, World```

```DECLARE .greeting, "Hello, World"```

## Directive Value Limitations
Directive values can contain any character that are supported by the operating system, except for new lines and double quotes. 

