# Introduction
Almost all configuration files for CIAX-v2 software (Device Driver, Macro Controller) are described with XML language. The syntax of the XML language is defined by ''XML Schema''. Here, the notations of each XML schema is outlined. 
## Device Drivers
## Macro Processor

## Common Items
### Notation of Nesting
As the structured characteristic of XML, it can be easily described multiple nesting. The counter variable is specified $_ or $a..z in the text area or even in attributes wherein the enclosed scope. These are expanded in the configuration database modules. The tag is as the following table.
| Tag | Attributes | Data Type | Remark
| --- | --- | --- | --- |
| repeat | from | Integer/Expression | Start number
| repeat | to | Integer/Expression | End number
| repeat | counter | Charactor | Variable name used as $+Letter


### Notation of Conditions
There are two kinds of condition parameters. One is static condition used for interlocking in macro or symbolize status (converting a message: "1"→"ON", "0"→"OFF"). The other is the dynamic condition used for event detection in Watch layer. Both condition parameters can handle data String by matching value, or Numeric data (Real. Integer) determine whether it is within range.
| Condition type | Data type | Element | Remark
| --- | --- | --- | ---
| Match | String | (Text) |Regular Expression
| Match | Number | (Number) | (Integer only: Oct, Hex, Dec, Signed)
| Range |  Real | Tolerance | (end excluded: X&plusmn;t) 
| Range | Real | Min | (end excluded: Min < X) 
| Range | Real | Max | (end excluded: X < Max) 
| Range | Integer | Min | (end included: Min &le; X) 
| Range | Integer | Max | (end included: X &le; Max) 

| Condition type | Reference | Elements | Expression
| --- | --- | --- | --- |
| OnChange | w/Ref | Prev,Crnt,Tol,Ref | &#124;Crnt - Ref&#124; < Tol < &#124;Prev - Ref&#124;
| OnChange | w/o Ref | Pref,Crnt,Tol | &#124;Prev - Crnt&#124; > Tol
| Compare | w/o Prev | Crnt, Ref, Tol | &#124;Crnt - Ref&#124; < Tol 
