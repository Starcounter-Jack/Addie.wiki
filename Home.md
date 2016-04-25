## VM



### The basic Bytecode instruction

Bytecode instructions are fixed in size (64 bits). The OP code uses 8 bits. The structure of the remaining 56 bits depend on the OP code at hand. The cost of having 64 bit instructions is offset by the fact that there are combinatory instructions for common operation pairs such as MOVE_MOVE and CALL_IF_TRUE_GOTO.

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
    <td colspan=3>D3</td>
    <td colspan=3>G</td>
  </tr>
  <tr>
    <td>OP</td>
    <td colspan=4>A4</td>
    <td colspan=4>E</td>
    <td colspan=4>F</td>
    <td colspan=4>G</td>
  </tr>
  <tr>
    <td>OP</td>
    <td>A</td> 
    <td colspan=2>B2</td>
    <td colspan=2>D2</td>
    <td colspan=2>F2</td>
  </tr>
  <tr>
    <td>OP</td>
    <td colspan=3>A</td>
    <td colspan=3>B3</td>
    <td colspan=3>E3</td>
  </tr>

  <tr>
    <td>OP</td>
    <td colspan=4>A</td>
    <td colspan=4>B4</td>
    <td colspan=4>F</td>
    <td colspan=4>G</td>
  </tr>
  <tr>
    <td>OP</td>
    <td colspan=4>A</td>
    <td colspan=4>B</td>
    <td colspan=4>C4</td>
    <td colspan=4>G</td>
  </tr>
  <tr>
    <td>OP</td>
    <td colspan=4>A</td>
    <td colspan=4>B</td>
    <td colspan=4>C</td>
    <td colspan=4>D4</td>
  </tr>

</table>

Depending on the operation, the operands are of mixed numbers and sizes (8, 16, 24 or 32 bit). However, the operands always amount to 56 bits. For example, OP1 and OP2 could have the layouts OP1+A+B+C+D2+F2 and OP2+A+B2+D2+F+G.

### The core instruction set

As Addie is (potentially) interpreted, we will try to use as many high level OPs as possible. To make comprehension simpler, we divide the OP codes into the core set and the extended set. Observe that there are no operations for testing on equality, larger than, less than, etc. This is because all functions and operators in Addie are polymorphic.

|OP Code|Variants|Description|
|---|---|---|
|MOVE|r⇒r,r⇒a,a⇒a|Move data between registers and memory|
|LOAD|val⇒r|Load a value into a register|
|CALL|noarg,fixarg,vararg|Call a subroutine (by polymorphic combination or message and arguments)|
|FIXED_CALL|noarg,fixarg,vararg|Call a fixed subroutine|
|GOTO| |Jump to an address|
|RETURN|?? |Return from a subroutine|
|IF_TRUE_GOTO| |Conditional jump|
|IF_FALSE_GOTO| |Conditional jump|
|CLOSURIZE| |Create a closure|

### The extended instruction set

To make efficient use of the 64 bit instruction set, common combinations are baked into a single operation.

|OP Code|Variants|Description|
|---|---|---|
|MOVE_MOVE|9 combos|Move data between registers and memory|
|LOAD_LOAD||Load two values into two registers|
|CALL_IF_TRUE_GOTO| |Conditional jump|
|CALL_IF_FALSE_GOTO| |Conditional jump|

