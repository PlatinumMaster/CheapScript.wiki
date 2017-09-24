So essentially, the way this works is by making an assembly script with commands inside of it that is passed to an assembler. As the assembler does not natively recognize the commands, we must define them ourselves. This is where the slightly more involved part comes in.
```R
@ ---------------------------------------------------------------------------------------------    
@ Configuration
@ ---------------------------------------------------------------------------------------------    
.align 2
.text 
.thumb

.include "./Source/commands/B2W2.s" @ Use commands from Black 2 and White 2.
.include "./Source/commands/Custom.s" @ Custom commands.
```

As you can see, I have posted a header here. Every script you make with this system *must* have this at the top. Why? I'll go over that right now.
```R
.align 2
.text 
.thumb```

These three settings each tell the assembler exactly how to export the script. These should not be changed unless otherwise designated.

```R
.include "./Source/commands/B2W2.s" @ Use commands from Black 2 and White 2.
.include "./Source/commands/Custom.s" @ Custom commands.
```
The first include would include the commands for B2W2. B2W2 can be replaced by any game in the Gen 4/5 series, however their commands have not been implemented into this system yet. 
The second include would be for custom commands which I add. Currently, these are to help with the creation of scripts - the games use a relative pointer system, I'll explain that in a bit as well. But as time goes on, you may be able to make your own scripting commands as well.