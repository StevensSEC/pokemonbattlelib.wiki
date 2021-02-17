# ROM Research

This document contains notes that may be useful if you are reverse engineering the pokemon roms.

Notable Offsets: http://tccphreak.shiny-clique.net/debugger/addresses.htm

# RNG

### Pokemon Diamond (USA)

LCRNG function is at offset `0x0201b9ec`.

Decompilation:
```c
uint32_t LCRNG(void)
{
    uint32_t uVar1;
    
    uVar1 = *(int32_t *)0x201ba08 * **(uint32_t **)0x201ba04 + *(int32_t *)0x201ba0c;
    **(uint32_t **)0x201ba04 = uVar1;
    return uVar1 >> 0x10;
}
```
From this, we can safely assume that:
- address `0x201ba04` is the LCRNG state
- address `0x201ba04` and `0x201ba0c` are constants

Note the `uVar1 >> 0x10`, which tells us that the LCRNG actually returns a `uint16`, despite the other variables being `uint32`