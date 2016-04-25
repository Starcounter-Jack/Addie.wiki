## VM



### Our fixed size bytecode instruction

Bytecode instructions are fixed in size (64 bits). The cost of having 64 bit instructions is offset by the fact that there are combinatory instructions for common operational sequences such as CALL_IF_TRUE_GOTO and MOVE_MOVE.

### Registers

There are 32 general purpose 64 bit registers named r0 to r31. The register r0 is used to store return values. In addition, there are a few fixed purpose registers.

### Addresses
Memory addresses are compressed to 24 bits as heap allocations are aligned on 64 byte boundaries. This currently limits the addressable memory to 1 GB of RAM. I more is needed, the alignments will be moved higher. If alignment is made on 1024 bytes, the addressable space becomes 16 GB.

### The operation layout

The OP code uses 8 bits. The structure of the remaining 56 bits depend on the OP code at hand. 

<table>
  <tr>
    <th>0-7</td>
    <th>8-15</td> 
    <th>16-23</td>
    <th>24-31</td> 
    <th>32-39</td> 
    <th>40-47</td> 
    <th>48-55</td> 
    <th>56-63</td> 
  </tr>
  <tr>
    <td>OP</td>
    <td>A</td>
    <td>B</td> 
    <td>C</td> 
    <td>D</td> 
    <td>E</td> 
    <td>F</td> 
    <td>G</td> 
  </tr>
  <tr>
    <td>OP</td>
    <td colspan=2>A2</td>
    <td colspan=2>C2</td>
    <td colspan=2>E2</td>
    <td>G</td> 
  </tr>
  <tr>
    <td>OP</td>
    <td colspan=3>A3</td>
    <td colspan=2>D2</td> 
    <td colspan=2>F2</td> 
  </tr>
  <tr>
    <td>OP</td>
    <td colspan=3>A3</td>
    <td colspan=3>D3</td> 
    <td>G</td> 
  </tr>

  <tr>
    <td>OP</td>
    <td colspan=4>A4</td>
    <td colspan=3>E3</td>
  </tr>
  <tr>
    <td>OP</td>
    <td colspan=5>A5</td>
    <td colspan=2>F2</td>
  </tr>
  <tr>
    <td>OP</td>
    <td colspan=6>A6</td>
    <td colspan>G</td>
  </tr>
  <tr>
    <td>OP</td>
    <td colspan=7>A7</td>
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


### Known type instruction set

If data types are known, fixed operations can be performed.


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