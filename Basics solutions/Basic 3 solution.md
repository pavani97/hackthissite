# HackThisSite – Basic Mission 3  
## Write‑up

### **Challenge Overview**
Basic Mission 3 hides the required password inside a file that the page itself uses.  
A little HTML sleuthing is enough to uncover it.

---

### **1. Inspect the HTML Source**
When viewing the page source, the form contains a hidden field that exposes which file the backend uses to verify the password.

```html
<form action="/missions/basic/3/index.php" method="post">
    <input type="hidden" name="file" value="password.php" />
    <input type="password" name="password" />
    <br />
    <br />
    <input type="submit" value="submit" />
</form>

The key detail is:

file = password.php

This indicates the password is stored and checked against a file named password.php.

2. Access the Password File Directly

Since the file is publicly accessible, navigating to:

https://www.hackthissite.org/missions/basic/3/password.php


reveals the content of the password file.
3. Solution

The page displays the required password:

9ec995dd


Enter this password in the mission’s input form to complete Basic Mission 3.
