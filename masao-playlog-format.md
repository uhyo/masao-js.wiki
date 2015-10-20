# Masao Playlog Format v2.1 (rc1)
## timechart
    ----[A]----[B]----[C]----[ ]...

    A: The frame where ml_mode becomes 100
    B: The frame where mL100() is executed for the first time in this sequence

    if f = 1:
        The frame number of A is 0,
        The frame number of B is 1, ...
    else (f = 0):
        The frame number of B is 0,
        The frame number of C is 1, ...

## format

    FILE : METADATA (HEADER BODY)*
    METADATA:
       magic: 0x4D 0x0E 0x50 0x0A
       version 4 octets | MPF version in Big-Endian (0x00 0x00 0x00 0x02)
       reserved: 0x00 0x00 0x00 0x0C

    HEADER:
       seed: 4 octets | initial ran_seed of succeeding BODY block in Big-Endian
       stage: 1 octet | stage number
       status: 00000fzc |
               c: 0 = aborted/miss, 1 = cleared
               z: 0 = TR1 is space, 1 = TR1 is Z
               f: 0 = (mL100がはじめて実行されるフレームに入る入力のフレーム番号=0), 1 = (... = 1) ← for backward compatibility with v2.0
       reserved: 0x00 0x00
       score: 4 octets| eventual score of this log
       length: 4 octets | length in bytes of succeeding BODY block in Big-Endian

    BODY:
       fxxxxkkk |
               f: 0 = release, 1 = press
               xxxx: interval in frames
               kkk: key code
                   0 = nop,
                   1 = LEFT
                   2 = UP
                   3 = RIGHT
                   4 = DOWN
                   5 = TR1
                   6 = X
                   7 = other
               if kkk = 7, following octet follows:
                   kkkkkkkk | k: key code.

# Masao Playlog Format v2
    FILE : METADATA (HEADER BODY)*
    METADATA:
       magic: 0x4D 0x0E 0x50 0x0A
       version 4 octets | MPF version in Big-Endian (0x00 0x00 0x00 0x02)
       reserved: 0x00 0x00 0x00 0x0C

    HEADER:
       seed: 4 octets | initial ran_seed of succeeding BODY block in Big-Endian
       stage: 1 octet | stage number
       status: 000000zc |
               c: 0 = aborted/miss, 1 = cleared
               z: 0 = TR1 is space, 1 = TR1 is Z
       reserved: 0x00 0x00
       score: 4 octets| eventual score of this log
       length: 4 octets | length in bytes of succeeding BODY block in Big-Endian

    BODY:
       fxxxxkkk |
               f: 0 = release, 1 = press
               xxxx: interval in frames
               kkk: key code
                   0 = nop,
                   1 = LEFT
                   2 = UP
                   3 = RIGHT
                   4 = DOWN
                   5 = TR1
                   6 = X
                   7 = other
               if kkk = 7, following octet follows:
                   kkkkkkkk | k: key code.

# Masao Playlog Format v1
*This version of MPF is deprecated. Do NOT use this format.*

    FILE: METADATA (HEADER BODY)*
    
    METADATA block:
       magic: 0x4D 0x0E 0x50 0x0A
       version 4 octets | MPF version in Big-Endian (0x00 0x00 0x00 0x01)
       reserved: 0x00 0x00 0x00 0x0C
    
    HEADER block:
       seed: 4 octets | initial ran_seed of succeeding BODY block in Big-Endian
       stage: 1 octet | stage number
       status:1 octet | 0x00 = aborted/miss, 0x01 = cleared
       reserved: 0x00 0x00
       score: 4 octets| eventual score of this log
       length: 4 octets | length in bytes of succeeding BODY block in Big-Endian
    
    BODY block:
       fxxxxxxx | f: 0 = release, 1 = press. xxxxxxx: interval in frames
       kkkkkkkk | k: key code. (0 = nop)