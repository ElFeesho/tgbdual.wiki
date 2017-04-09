The console allows you to perform simple operations that may affect the currently running game.

## Available console commands
### poke [address] [value]
To overwrite a value in memory, the `poke` command can be used to write 8bit, 16bit and 32bit values (24bit values coming soon!)
#### Example
To write 128 to address `0x1234`:
`poke 0x1234 128`
This also works with hexvalues:
`poke 0x1234 0x80`

---

### peek [address]
To read a value in memory, the `peek` command can be used.
#### Example
To read a value at address `0x1234`:
`peek 0x1234`

---

### scan [value]
To find a particular value in memory, the scan command can be used. The scan command is stateful and will only show you results that are in a previous result set. 
#### Example
Given a player currently has 5 lives and we want to override that value, we will first start by scanning for 5:
```
scan 5
Found 1234 results
```
