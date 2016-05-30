## The Addie VM

Addie is an interpreted language for maximum portability. To be fast and efficient, we have chosen a register based virtual machine architecture.

### Our fixed size bytecode instruction

Bytecode instructions are fixed in size (32 bits).

### The operation layout

The OP code uses 8 bits. The structure of the remaining 24 bits depend on the OP code at hand. 

<table>
  <tr>
    <th>31-24</td> 
    <th>23-16</td>
    <th>15-8</td> 
    <th>7-0</td>
  </tr>
  <tr>
    <td>A</td> 
    <td>B</td> 
    <td>C</td>
    <td>OP</td>
  </tr>
  <tr>
    <td colspan=2>A2</td> 
    <td>C</td>
    <td>OP</td>
  </tr>
  <tr>
    <td colspan=3>A3</td> 
    <td>OP</td>
  </tr>

</table>

### The core instruction set

As Addie is interpreted, we will try to use as many high level OPs as possible. To make comprehension simpler, we divide the OP codes into the core set and the extended set. The OP prefix and OP suffix are for mnemonics only, the two are baked together into a single byte.

|OP prefix|OP suffix|Description|
|---|---|----------|
|load-const| |Load a value into a register. The value is the constant index of the frame constants given by A2 and the register is in C|
|call|noarg<br>fixarg<br>vararg|Call a subroutine. The first operand is the return register. The second is the function to call. The following registers are the arguments.|
|s-call|noarg<br>fixarg<br>vararg|Call a subroutine. Merges a deref and a call operation. Works like call, but with the second operand being an unresolved symbol.|
|deref| |Translate a unresolved symbol to a value|
|ret||Return from a subroutine|
|jmp-if-true|r0<br>rx |Conditional jump|
