**ThpsQScripted** is meant to be a fast and lightweight qScript editor. Main goal for this project is to fully support the original Neversoft qScript syntax.

**Disclaimer**: _This tool is not ready for production. Do not edit important files without a backup. This tool is provided as is and there are no any guarantees given. Use this tool at your own risk._

* [[ThpsQScriptEd\Syntax Reference|Syntax reference]]
* [[ThpsQScriptEd\Interface|Interface]]
* [[ThpsQScripted\Settings|Settings]]

## Known bugs and unsupported stuff ##
* random inside another random - aka random(@random(@x @y) @z)
* newer thug+ random
* thug2+ ifs with offset
* thug2+ endswitch?

## Bug reports
Report bugs if found any, but please make sure it's the actual tool bug and not a missing closing bracket. provide a minimum viable script to reproduce the problem in your report.

### Understanding qScript
qScript is a scripting language created by Neversoft for THPS game series. It was in use since the original release of THPS3 and was later used in most Neversoft games and derivatives of their engine (i.e. Disney's Skate Adventure, GUN, Guitar Hero, etc). The logic behind the script language was to let programmers change the game behaviour without changing actual low-level C++ code. Game parses compiled script files at runtime and calls various game functions corresponding to the scenario described in loaded scripts. This basically allows players to mod the game.

qScript was basically an advanced general-purpose replacement for ideas behind trigger files of Apocalypse engine, used for NodeArrays in early THPS games.

On the data level, qScript compiles to a binary bytecode file with a qb extension (probably stands for Q binary). There is a set of operations available, bound to specific opcodes. The basic structure of the file is as follows:

opcode_struct
{
    byte opcode
    [xx bytes optional opcode data defined by opcode type]
}

do { read opcode_struct }
while opcode != 0

For example, a new function is declared with a "script" keyword, which is converted into byte 0x23 and the end of function is declared with "endscript" keyword, converted into 0x24.

### QB compatibility mode
Unfortunately, while most THPS games are using the same qScript, it evolved over time and some new features were added, making new scripts incompatible with older games.

* THPS3 has the most limited support and the most basic set of opcodes. while some opcode were reserved for specific operations, they were not implemented yet.
* THPS4 introduced math operators (+, -, *, /, <, >, =>, >=), comma separators, switch/case clause, etc. Basically, all the stuff meant to be there from the beginning.
* THUG changed binary format of Random clause.
* THUG2 introduced additional if/else clause with offsets.

*WARNING, this feature wasn't implemented properly*
QScripted analyzes imported script and sets the compatibility level of current script. This also affects the way some specific opcodes (like random) will be saved to QB. User can (and should) track current script level by checking the bottom right corner of the application. It is only updated on import/export. If user works with a specific game, it is recommended to change Minimum QB mode to the corresponding value. It will ensure that correct export options for the game are chosen.

Please note that this only tracks script level on the opcode level. It doesn't check if a function exists in traget game exe or if you're passing correct params, etc. Synctatically correct script is not guaranteed to work in the actual game as there are more factors.




### Cheers to ###

vadru for awesome thps modding stuff.
inoX for writing THQBEditor (assisted by vadru).
TnT for bringing attention to THPS 2003 BAK files.
everyone who ever contributed to the QB format.