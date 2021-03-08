EsosScript is a super basic scripting language for EsosCMD.
EsosCMD contains an EsosScript parser that can be used with the `script` command.

Currently, these are the available commands as of version 0.1:

`///` - Comment. This must be on its own line.<br>
`log` - Print text to the screen.<br>
`escript` - Define the EsosScript version. This must be the first line of the script.<br>
`end` - Terminates the script.

***

Example 'hello world' script:
```
escript 0.1
/// Hello World

log Hello World!

end
```
Output:
```
Reading hello.ess...

Hello World!
```