## The Addie VM

Addie is an interpreted language for maximum portability. To be fast and efficient, we have chosen a register based virtual machine architecture.

### Our fixed size bytecode instruction

Bytecode instructions are fixed in size (64 bits). The cost of having 64 bit instructions is offset by the fact that there are combinatory instructions for common operational sequences such as CALL_IF_TRUE_GOTO and MOVE_MOVE.

### Registers

There are 32 general purpose 64 bit registers named r0 to r31. The register r0 is used to store return values. In addition, there are a few fixed purpose registers.

### Addresses
Memory addresses occupy 24 bits and points to slots. Each slot is 64 bytes wide.

### The operation layout

The OP code uses 8 bits. The structure of the remaining 56 bits depend on the OP code at hand. 

<table>
  <tr>
    <th>63-56</td> 
    <th>55-48</td> 
    <th>47-40</td> 
    <th>39-32</td> 
    <th>31-24</td> 
    <th>23-16</td>
    <th>15-8</td> 
    <th>7-0</td>
  </tr>
  <tr>
    <td>A</td> 
    <td>B</td> 
    <td>C</td> 
    <td>D</td> 
    <td>E</td> 
    <td>F</td> 
    <td>G</td>
    <td>OP</td>
  </tr>
  <tr>
    <td colspan=2>A2</td>
    <td colspan=2>C2</td>
    <td colspan=2>D2</td>
    <td>G</td> 
    <td>OP</td>
  </tr>
  <tr>
    <td colspan=3>A3</td>
    <td colspan=2>D2</td> 
    <td colspan=2>F2</td> 
    <td>OP</td>
  </tr>

  <tr>
    <td colspan=4>A4</td>
    <td colspan=3>E3</td>
    <td>OP</td>
  </tr>
  <tr>
    <td colspan=5>A5</td>
    <td colspan=2>F2</td>
    <td>OP</td>
  </tr>
  <tr>
    <td colspan=6>A6</td>
    <td colspan>G</td>
    <td>OP</td>
  </tr>
  <tr>
    <td colspan=7>A7</td>
    <td>OP</td>
  </tr>

  



</table>

Depending on the operation, the operands are of mixed numbers and sizes (4, 8, 16, 24, 32, 40, 48 or 56 bit). However, the operands always amount to 56 bits. The 4 bit operands are named Al/Ah, Bl/Bh, etc.

### The core instruction set

As Addie is (potentially) interpreted, we will try to use as many high level OPs as possible. To make comprehension simpler, we divide the OP codes into the core set and the extended set. The OP prefix and OP suffix are for mnemonics only, the two are baked together into a single byte.

|OP prefix|OP suffix|Description|
|---|---|----------|
|MOVE|rr<br>ra<br>ar<br>aa|Move data between registers and memory|
|LOAD||Load a value into a register|
|CALL|noarg<br>fixarg<br>vararg|Call a subroutine (by polymorphic combination or message and arguments)|
|GOTO| |Jump to an address|
|RETURN|void,val|Return from a subroutine|
|IF_TRUE_GOTO|r0<br>rx |Conditional jump|
|IF_FALSE_GOTO|r0<br>rx |Conditional jump|
|CLOSURIZE| |Create a closure|

### The extended instruction set

To make efficient use of the 64 bit instruction set, common combinations are baked into a single operation. Also, if data types are known, fixed operations can be performed.

|OP prefix|OP suffix|Description|
|---|---|----------|
|MOVE_MOVE|rara<br>arar<br>rarr<br>arrr<br>rrrr|Move data between registers and memory.|
|LOAD_LOAD|48_8<br>32_16<br>24_24|Load two values into two registers|
|CALL_IF_TRUE_GOTO| |Conditional jump|
|CALL_IF_FALSE_GOTO| |Conditional jump|


### Static function and type instruction set

If data types and functions are statically known, fixed code operations can be performed. However, in Addie, this is not usually the case.


|OP prefix|OP suffix|Description|
|---|---|----------|
|FIXED_CALL|noarg<br>fixarg<br>vararg|Call a fixed subroutine. This can be done is there is a guarantee of a non polymorphic implementation|
|IF_EQUAL_GOTO| |Conditional jump|
|IF_NOT_EQUAL_GOTO| |Conditional jump|
|IF_SMALLER_GOTO|i<br>f|Conditional jump|
|IF_ATMOST_GOTO|i<br>f|Conditional jump|
|IF_ATLEAST_GOTO|i<br>f|Conditional jump|
|IF_LARGER_GOTO|i<br>f|Conditional jump|
|INC_IF_SMALLER_GOTO|i<br>f|Conditional jump|
|INC_IF_ATMOST_GOTO|i<br>f|Conditional jump|
|DEC_IF_ATLEAST_GOTO|i<br>f|Conditional jump|
|DEC_IF_LARGER_GOTO|i<br>f|Conditional jump|
|ADD|i<br>f|Add|
|SUB|i<br>f|Subtract|
|MUL|i<br>f|Multiply|
|INC|i<br>f|Increment|
|DEC|i<br>f|Decrement|