## 1. Project iwxxmCore
Contains basement classes to provide intermediate level of architecture between TAC representation of data to XML-form.
Each data type of aviation weather has it's internal representation as number of java classes.
Many of them have self-describing names.
### Regular expressions
Regexps are the main part of this converter. They allow to split the initial text message to small pieces of data and link them to the corresponding class inside the data type structure.
For each old-TAC data type we have the class describing all regexps to completely parse it into java-classes.
It allows to create output XML without having initial text(TAC) message.
