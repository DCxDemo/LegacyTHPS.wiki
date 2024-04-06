[[Return to ThpsQScriptEd|ThpsQScriptEd]]

## qScript opcode reference table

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
|0x12|Less than| THPS4 | Math: < |
|0x13|Less than or equal| THPS4 | Math: <= |
|0x14|Greater than| THPS4 | Math: > |
|0x15|Greater than or equal| THPS4 | Math: >= |
|0x16|Hash symbol| THPS3 | Any variable/struct/array name etc.|
|0x17|Integer|THPS3|An integer number|
|0x18|Reserved?| ? | |
|0x19|Reserved?| ? | |
|0x1A|Float|THPS3|A float number|
|0x1B|String|THPS3|Raw text data|
|0x1C|Param string?|THPS3|?|
|0x1D|Reserved?| ? | |
|0x1E|Vector|THPS3|A three dimensional vector (0,0,0)|
|0x1F|Pair|THPS3|A two dimensional vector (0,0)|
|0x20|Begin|THPS3|Repetition loop opening bracket
|0x21|Repeat|THPS3|Repetition loop condition
|0x22|Break|THPS3|Repetiton loop break
|0x23|Script | THPS3 | Script opening bracket |
|0x24|End Script | THPS3 | Script closing bracket |
|0x25|If| THPS3 | If clause opening operator |
|0x25|Else| THPS3 | If clause otherwise operator |
|0x25|Else if| THPS3 | If clause else if operator |
|0x25|End if| THPS3 | If clause closing operator |