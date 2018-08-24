## Table of contents

* [lmStack_Push](Stack#lmstack_push)
* [lmStack_Pop](Stack#lmstack_pop)
* [lmStack_Peek](Stack#lmstack_peek)


## lmStack_Push

Use to put a value on the top of a stack.

### Syntax

```C
void lmStack_Push(unsigned int lmStack_Value)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| unsigned int lmStack_Value | A value to put on the top of the stack. |


## lmStack_Pop

Use to remove a value from the top of a stack.

### Syntax

```C
void lmStack_Pop(void)
```

### Remarks

This function does not return the removed value. If you want to read the value from the top of the stack, use [lmStack_Peek](Stack#lmstack_peek) instead.


## lmStack_Peek

Use to read a value from the top of a stack.

### Syntax

```C
int lmStack_Peek(void)
```

### Return value

Function returns the value from the top of the stack or [lmStatus_StackEmpty](Enumerations#lmstatus) when the stack is empty.

### Remarks

The returned value may also be [lmStatus_LostFocus](Enumerations#lmstatus) or [lmStatus_GainedFocus](Enumerations#lmstatus).

This function does not remove the returned value. If you want to remove the value from the top of the stack, use [lmStack_Pop](Stack#lmstack_pop) instead.

