# **Basic 6 – Writeup**

## **Challenge Summary**
We are given a password that has been transformed by an unknown encryption mechanism. The puzzle also provides access to the same encryption box, letting us test arbitrary strings and observe how they are encrypted. With enough trials, the cipher’s behavior becomes clear.

## **Initial Exploration**
Submitting long strings fails, so the system enforces a length limit. The longest accepted string is:

```txt
abcdefghijklmn
```

This encrypts to:

```txt
acegikmoqsuwy{
```

The first character remains unchanged, while remaining characters appear progressively shifted forward in ASCII.

## **Testing Repetition for Patterns**
A repeated-character test reveals structure. Encrypting:

```txt
aaaaaaaaaaaaaa
```

Produces:

```txt
abcdefghijklmn
```

This strongly suggests each character is shifted forward by its index. Example:

| Letter | Position | Shift | Output |
|--------|----------|--------|---------|
| a | 0 | +0 | a |
| a | 1 | +1 | b |
| a | 2 | +2 | c |
| a | 3 | +3 | d |
| a | 4 | +4 | e |
| a | 5 | +5 | f |
| a | 6 | +6 | g |
| a | 7 | +7 | h |
| a | 8 | +8 | i |
| a | 9 | +9 | j |
| a | 10 | +10 | k |
| a | 11 | +11 | l |
| a | 12 | +12 | m |
| a | 13 | +13 | n |

So the cipher uses **progressive ASCII rotation**, not a uniform shift.

## **Understanding Character Wrapping**
Characters do not wrap within the alphabet — they continue through the ASCII table. Example:

Encrypting:

```txt
zzzz
```

Results in:

```txt
z{|}
```

This matches ASCII progression:

- z + 0 → z  
- z + 1 → {  
- z + 2 → |  
- z + 3 → }  

The cipher rotates through printable ASCII characters, so decryption must subtract the index.

## **Decrypting the Given Password**
Encrypted text:

```txt
29;i46?k
```

Decryption steps:

| Char | Position | Subtract | Result |
|-------|-----------|-----------|----------|
| 2 | 0 | -0 | 2 |
| 9 | 1 | -1 | 8 |
| ; | 2 | -2 | 9 |
| i | 3 | -3 | f |
| 4 | 4 | -4 | 0 |
| 6 | 5 | -5 | 1 |
| ? | 6 | -6 | 9 |
| k | 7 | -7 | d |

## **Final Answer**
```txt
289f019d
```
