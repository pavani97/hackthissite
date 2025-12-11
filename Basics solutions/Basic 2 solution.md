# **Basic 2**

---

## **Challenge Text**
A slightly more difficult challenge, involving an incomplete password script.  
**Requirements:** Common sense.

---

## **Level 2**
Network Security Sam created a script meant to verify passwords.  
His plan was simple:

1. Load the real password from a text file.
2. Compare it to the user-submitted password.

But Sam forgot one tiny detail…  
**He never uploaded the password file.**

---

## **Writeup**
The challenge description already reveals the weakness.  
The script expects to load a password from a text file, but since the file is missing, the script ends up comparing:

```
loaded_password = ""
user_input = ""
```

Since both are empty, the comparison evaluates as **true**.

That means the solution is surprisingly simple:

### ✔ Leave the password field empty  
### ✔ Click **Submit**

With no password to load and no password provided, the script sees both values as identical. Challenge complete.
