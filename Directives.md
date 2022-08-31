# Directives
## Introduction
Directives are essentially strings. Directives allow the programmer to store string values in SMBLY code and to utilize them later.
They are read only and cannot be modified once declared.

### Directive declarations
Directives are created with the ```DECLARE``` command. 


For example, the following creates a directive named ```greeting``` with a value of ```Hello, World```

```DECLARE .greeting, "Hello, World"```


## Directive Name Limitations
A directive name must be a period ( .) followed by a sequence of alphanumeric characters. All directive names must be unique and a directive with a same name as a previous directive cannot be declared. Directive names are case-sensitive. Ie. ```.greeting``` is not the same as ```.Greeting```. Whitespaces, punctuation and other non-alphanumeric characters are not allowed.


## Directive Value Limitations
Directive values can contain any character that are supported by the operating system, except for new lines and double quotes. 
Essentially, a directive value must be a sequence of characters enclosed in a pair of double quotes ( " ).

For example, the following are valid directive values:

✅ ```"Hello World"``` which translates to ```Hello World```

✅ ```"It is a wonderful day!"``` which translates to ```It is a wonderful day!```

On the contrary, the following are not valid directive values:

❌ ```"He said "Hello"."``` because double quotes are not allowed in directive values.


