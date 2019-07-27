Gameplay part of the game is controlled in `gameplay.txt`.
Structure of gameplay action:
```
ACTION:ARGUMENT:ARGUMENT:...
```
Available actions:
```
print:TEXT
sleep:FLOAT
say:CHARACTER_ID:TEXT
question:VARIABLE_NAME:QUESTION (Saves BOOL into variable)
askinput:VARIABLE_NAME:QUESTION (Saves STRING into variable)
sayvar:CHARACTER_ID:VARIABLE_NAME:TEXT (Says text and variable as character, need to be formatted with {0}, like this: Hi, {0}!)
if:VARIABLE_NAME
else
ifend
damage:100
```