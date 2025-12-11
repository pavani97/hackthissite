# **Basic 5 – Writeup**

## **Challenge Overview**
Sam has attempted to secure his email password-retrieval system by preventing users from writing their own forms. Instead of improving authentication, he embedded the email address directly into the form.

## **Relevant Vulnerability**
**Form Field Tampering**

The HTML form contains a hidden input field specifying the admin’s email:

```html
<form action="/missions/basic/5/level5.php" method="post">
    <input type="hidden" name="to" value="sam@hackthissite.org">
    <input type="submit" value="Send password to Sam">
</form>
```

The server sends the password to whatever email is stored in the value attribute.

### Exploitation Steps

Open Developer Console in your browser.

Locate the hidden input and edit:

```txt
value="sam@hackthissite.org"
```

Replace it with your own email address.

Submit the form.

You will be redirected to a confirmation page.


Conclusion

The level demonstrates how insecure it is to store sensitive logic (like email recipients) on the client side. Any hidden field can be manipulated, making this form vulnerable to Form Field Tampering.
