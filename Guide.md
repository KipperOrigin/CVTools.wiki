# Commands
Commands are simple once you get the hand of them but might be a bit confusing to start with. Commands consist of Base Parameters, Parameters, and Flags. Base Parameters have an order, however they are not effected by Parameters or Flags.
## Signs (Brackets,Parenthesis,Braces,Greater/Lessthan)

**Paranthesis**</br>
(Parenthesis are required base and normal parameters)</br>

Example: /snbt item name (name)

**Brackets**

**Braces**</br>
{Braces are optional parameters}</br>

Example: /snbt item {name:}

**Greater/Less Than** `<Greather/Less Than are flags>`

Eample: /snbt mob `<glow>`

# Variables Guide (_Text in italics are the aforementioned variable_)
**Commands** Commands are the base part of a command that are required, and cannot be changed. For example _/snbt item name_ <name>. Would be the command while <name> would be the variable.

**Base Parameters** These are main variables for commands. These must be in order based of the syntax however; parameters, and flags do not effect the order. They will be referred to parameters or variables such as /snbt item name _<name>_

**Parameters** These are the variables for commands. They will be constructed as follows: _<parameter name>:<parameter>_. They may be optional and will be used as /snbt item name _name:<name>_

**Flags** Flags are optional variables that will only effect the command if used. And will be as such. /snbt mob _glow_ name:<name>

## Types of variables. (These may be Base Parameters, Parameters, or Flags)
**Integer** - An integer is a number that contains no decimal points. These will often need to be positive for things such as line # or a timer/duration of something.

**Double** - A double is a number that can contain decimal points, though it does not need to. These will also often need to be positive for things such as line # or a timer/duration of something.

**Location/Vector** - A location or vector consists of 3 doubles and will either be in 3 variables or as 1 separated by 2 commas.