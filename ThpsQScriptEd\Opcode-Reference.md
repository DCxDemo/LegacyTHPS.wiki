[[Return to ThpsQScriptEd|ThpsQScriptEd]]

qScript opcode reference

|Value|Name|Game support|Comment|
|---|---|---|---|
|0x00|Terminator | THPS3 | End of the script |
|0x01|Line feed | THPS3 | End of the line (stores no additional values. Used in later games. |
|0x02|Debug line feed | THPS3 | End of the script (stores additional debug int value) ). Used in earlier games. |
|0x03|Struct | THPS3 | Struct opening bracket |
|0x04|End Struct | THPS3 | Scruct closing bracket |
|0x05|Array | THPS3 | Array opening bracket |
|0x06|End Array | THPS3 | Array closing bracket |
|0x07|Equals | THPS3 | Equals operator (=) |
|0x08|Property | THPS4 | Class property accessor |
|0x09|Comma | THPS4 | Array elements separator |
|0x0A|Subtraction| THPS4 | Math: subtraction (-) |
|0x0B|Addition| THPS4 | Math: addition (+) |
|0x0C|Division| THPS4 | Math: dividion (/) |
|0x0D|Multiplication| THPS4 | Math: multiplication (*) |
|0x0E|Condition| THPS4? | Used in condition checks |
|0x0F|End condition| THPS4? | Used in condition checks |
|0x10|Reserved?| ? | |
|0x11|Reserved?| ? | |
|0x0B|Less than| THPS4 | Math: < |
|0x0B|Less than or equal| THPS4 | Math: <= |
|0x0B|Greater than| THPS4 | Math: > |
|0x0B|Greater than or equal| THPS4 | Math: >= |