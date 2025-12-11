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

The server sends the password to whatever email is stored in the value attribute. Since this is client-side, it can be altered using developer tools.

Exploitation Steps

Open Developer Console in your browser.

Locate the hidden input and edit:

value="sam@hackthissite.org"


Replace it with your own email address.

Submit the form.

You will be redirected to a confirmation page:

Password reminder successfully sent to <Your Email Address>


If your HackThisSite profile uses the same email, you will receive a message like:

Sam,
Here is the password: '3bcb223b'.

Conclusion

The level demonstrates how insecure it is to store sensitive logic (like email recipients) on the client side. Any hidden field can be manipulated, making this form vulnerable to Form Field Tampering.
