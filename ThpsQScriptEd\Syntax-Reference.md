
### Scripts ###

A function, procedure or script is defined as follows:

script <scriptname> [params]
  [some code]
endscript


### Range values ###

There are various range values defined using various brackets

someStruct = { value0 = 0 value1 = 1 value2 = 2 } 

someArray = [ { struct1 } { struct2 } ]

someVector = (0.1, 0.2, 0.3)

random ( @val1 @val2)
 

### Comments ###

commenting is supported

;this is a comment
//this is a comment too
/*
multi line comments
are not supported yet
*/

comments are only saved in q source and completely discarded in qb
keep in mind that if you don't check "remove trailing new lines,
qb file will contain an extra newline opcode for every comment line.


### Hash symbol ###

every string that was not recognized as a keyword or operator will be turned into a symbol
if a string contains space symbol, there is hash operator for those:
#"string to hash"

for words without spaces it doesn't matter whether you'll write it or not 

testword is equal to #"testword"


### Numeric types ###

1 is parsed as int
-2 is parsed as int
.5 is parsed as float
-1.5 is parsed as float too

90° is an angle in degrees. it is converted to float value in radians.
rad = deg / 180 * Pi.

by default all float values will decompile with at least 1 decimal zero, which means
1 is originally int and 1.0 is originally float


### Vectors ###

vectors are defined as 2 or 3 embraced comma separated numeric values:
(0, 0)
(640, 480)
(1.0, -1.0)
(255.0, 255.0, 255.0)
(45°, -90°, 180°)

keep in mind there is no vector4 and above.

(0, 0, 0, 0) will be converted as is: open bracket, num, comma, num, comma, etc.


### Escape sentences ###

Used in strings, these are supported: \' \" \\
Basically means that 'Razor's Edge' will be presented as 'Razor\'s Edge' in script.


### Passing arguments/parameters ###

you can pass a param using <>: SomeFunc myparam = <someparam>
to pass everything given, use <...>: SomeFunc <...> 
note that <...> is a keyword, you can't write < . . . >.


### Operators ###

be careful, minus sign will only work with spaces.
i--5 - incorrect. will compile into symbol "i--5"
i - -5 - correct. will compile to symbol "i", opcode minus, int -5

other math operators work without spaces just fine
i+5 aka i + 5 aka i+ 5 aka i +5

and/or requires space as well.
x and y aka x && y, but not x&&y
x or y aka x || y , but not x||y

not x aka !x , this one works without space


### Class property and methods ###

introduced in THPS4
Skater:GetPosition
Skater.Position

please note that due to these operators your symbols can't include : and .
this requires thorough testing since this is not supported in THPS3.


### Random ###

random code is executed using this syntax

dostuff somepram = random( @1 @2 @3 )

different randoms include random, randomnorepeat, randompermute, (someotherrandom)

! currently you can't use random inside another random, it won't compile correctly. !


### Randomrange ###

randomrange is a different type of random.
it simply generates a random float value within the range.
It's being followed by a vector2 value instead of randomjumps @.

randomRange (0.5, 10.5)


### NodeArray specific stuff ###

Angle node param can be optionally visualized in degrees.
The original vector value stores angles in radians. 
so basically, while the code will look like: Angles = (180°, -180°, 180°)
it will compile into: Angles = (~3.1415, ~-3.1415, ~3.1415)
see numeric types for radian math explanation.

!!! ATTENTION !!!

This tool replaces link indices in NodeArray with the actual node name.
for this to work correctly, every node must have a name, and the same
file should contain TriggerScripts array defined AFTER NodeArray.

This feature allows you to easily reorder nodes in the array as you don't
have to care about the correct indices anymore.

NodeArray = [
  { Position = (0,10,0) Name = Node01 Class = RailNode }
  { Position = (0,20,0) Name = Node02 Class = RailNode Links = [ Node01 ] }
  //will actually compile to { Position = (0,20,0) Name = Node02 Class = RailNode Links = [ 0 ] }
  //cause Node01 index is 0 in this array
]