# **Basic 1**

## **Challenge Text**
Basic test of your skills to see if you can do any of these missions.  
Requirements: HTML

---

## **Level 1 (The Idiot Test)**
This is known as "The Idiot Test."  
If you cannot solve it, don’t worry. Learn step by step.  
Enter the password hidden in the HTML source.

---

## **Writeup**
This challenge is extremely straightforward.  
The hint tells us that the password is hidden in the page’s HTML.  
Opening the browser’s **View Source** or **Inspect Element** reveals the following HTML snippet:

```html
<center>
    <b>Level 1(the idiot test)</b>
</center>
<br /><br /> This level is what we call "The Idiot Test", if you can't complete it...
<br /><br />
<!-- the first few levels are extremely easy: password is 79b56553 -->
<center>
    <b>password:</b><br />
    <form action="/missions/basic/1/index.php" method="post">
        <input type="password" name="password" />
        <br /><br />
        <input type="submit" value="submit" />
    </form>
</center>
```


Inside the HTML comment we find the password:

```html
<!-- password is 79b56553 -->
```
