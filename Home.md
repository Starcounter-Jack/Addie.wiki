## VM



### The basic Bytecode instruction

Bytecode instructions are fixed in size (32 bits). The OP code uses 8 bits. The structure of the remaining 24 bits depend on the OP code at hand.  

<table>
  <tr>
    <th>0-7</td>
    <th>8-15</td> 
    <th>16-23</td>
    <th>24-31</td> 
  </tr>
  <tr>
    <td>OP</td>
    <td>A</td> 
    <td>B</td>
    <td>C</td> 
  </tr>
  <tr>
    <td>OP</td> 
    <td>A</td> 
    <td colspan="2">D</td>
  </tr>
</table>

## The core instruction set

As Addie is (potentially) interpreted, we will try to use as many high level OPs as possible. To make comprehension simpler, we divide the OP codes into the core set and the extended set. The core set defines OP codes that makes Addie turing complete or that are very commonly used. The extended set can be viewed as an optimisation detail. There is no other reason for the core/extended distinction than to make the instruction set easier to learn.

|OP Code|Description|
|---|---|
|MOVE|Move data between registers and memory|
|CALL|Call a subroutine|
|GOTO|Jump to an address|
|RETURN|Return from a subroutine|
|IF_TRUE_GOTO|Conditional jump|
|IF_FALSE_GOTO|Conditional jump|
|CLOSURIZE|Create a closure|

