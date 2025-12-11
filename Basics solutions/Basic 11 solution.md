# **Basic 11 – Writeup**

## **Challenge Overview**
This level looks deceptively simple: you land on the page and see a randomly generated song title. Every time you refresh, the song changes, but they are all by Elton John. The challenge provides no input fields and no obvious clues, which means the real path forward lies in exploring the server structure.

## **Initial Observations**
When visiting:

```txt
https://www.hackthissite.org/missions/basic/11/
```

You’ll see results such as:

I love my music! "Candle in the Wind" is the best!  
I love my music! "I Cry at Night" is the best!  
I love my music! "Weight of the World" is the best!  
I love my music! "Wouldn't Have You Any Other Way" is the best!  

Refreshing shows many Elton John songs. Naturally, you might try directories like:

```txt
.../elton
.../music
.../songs
```

But none of these paths exist.

This is our cue to **fuzz the URL**.

## **Directory Fuzzing**
Use **ffuf** with a directory wordlist (for example: `directory-list-2.3-small.txt`). The syntax:

```bash
ffuf -c -w /path/to/wordlist/ -u https://www.hackthissite.org/missions/basic/11/FUZZ -mc 200,301 -s
```

Running this reveals a single directory:

```txt
e
```

Navigate to:

```txt
https://www.hackthissite.org/missions/basic/11/e/
```

Inside, you find another directory:

```txt
l
```

Continue descending:

```txt
e/l/
e/l/t/
e/l/t/o/
e/l/t/o/n/
```

We’ve effectively walked through each letter of **elton**.

## **Fuzzing the Elton Directory**
Now fuzz the final directory using an Apache-focused wordlist:

```bash
ffuf -c -w /path/to/wordlist -u https://www.hackthissite.org/missions/basic/11/e/l/t/o/n/FUZZ -mc 200,301 -s
```

The scan finds:

```txt
.htaccess
```

Visit:

```txt
https://www.hackthissite.org/missions/basic/11/e/l/t/o/n/.htaccess
```

The file contains:

```txt
IndexIgnore DaAnswer.* .htaccess
<Files .htaccess>
require all granted
</Files>
```

This tells us a directory named **DaAnswer** is being hidden.

## **Entering the Hidden Directory**
Navigate to:

```txt
https://www.hackthissite.org/missions/basic/11/e/l/t/o/n/DaAnswer
```

This page displays:

```txt
The answer is around! Just look a little harder.
```

And here’s the twist:  
The *actual* answer is literally the word:

```txt
around
```

## **Submitting the Final Answer**
Go back to the challenge’s answer submission page:

```txt
https://www.hackthissite.org/missions/basic/11/index.php
```

Submit:

```txt
around
```

## **Final Answer**
```txt
around
```
