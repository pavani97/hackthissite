# HackThisSite – Basic Mission 4  
## Write‑up

### Challenge Overview
This mission revolves around a simple email‑sending script. Sam hardcoded the password into the script, but also set up a form that emails the password to his address. The flaw: the destination email address is stored directly in a hidden form field.

---

### 1. Inspect the HTML Source
Viewing the page’s HTML reveals a form with a hidden input that defines the recipient of the password email.

```html
<form action="/missions/basic/4/level4.php" method="post">
    <input type="hidden" name="to" value="sam@hackthissite.org">
    <input type="submit" value="Send password to Sam">
</form>
Exploit: Form Field Tampering

The vulnerability here is Form Field Tampering.

Using your browser’s developer tools:

Open the console or inspector.

Locate the hidden input:

value="sam@hackthissite.org"


Replace it with your own email address.

Submit the form.

The script will send the password to whatever email you placed in that field.

After submitting, the page displays:

Password reminder successfully sent to <your email>


(Note: If this email doesn’t match the one on your HackThisSite profile, you may not receive it.)

### Retrieve the Password

If done correctly, check your inbox. You will receive a message addressed to “Sam” containing the mission password:

Sam,
Here is the password: '96ebb133'.

### Solution
96ebb133


Enter this password on the mission page to complete Basic Mission 4.
