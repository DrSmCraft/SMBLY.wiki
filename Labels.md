# Labels
## Introduction
Labels are the main mechanism in SMBLY that allows for jumping to different parts of the code, flow control and looping. 
Labels can be created in any part of the code with the ```LBL``` command. After it is created, commands can be used to jump to the position in the file where the label was created.

For example, here is a label named "start" that was declared with the ```LBL``` command.

```LBL :start```

## Label constraints
A label must consist of a leading colon ( : ) followed by a series of alpha-numeric characters.
For example, the following are valid labels:

✅ ```:start```

✅ ```:loop5```

✅ ```:ENDing```


On the other hand, the following are not valid labels:

❌ ```main``` because it is not led by a colon

❌ ```:main-one``` because it contains the minus character ( - ). Only alpha-numeric characters are allowed.


All labels must be unique. A label with the same name as a previously created label cannot be created. Labels are case-sensitive. Ie. ```.greeting``` is not the same as ```.Greeting```. Whitespaces, punctuation and other non-alphanumeric characters are not allowed.

## Utilization
Labels are utilized in commands that will jump between parts of the code. Such commands are:

* [```JUMP```](https://github.com/DrSmCraft/SMBLY/wiki/Command-Syntax-Specifications#jump)
* [```JEQ```](https://github.com/DrSmCraft/SMBLY/wiki/Command-Syntax-Specifications#jeq)
* [```JNQ```](https://github.com/DrSmCraft/SMBLY/wiki/Command-Syntax-Specifications#jnq)
