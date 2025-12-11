# **Basic 10 – Writeup**

## **Challenge Overview**
Sam moves away from hiding files and instead relies on a client-side authentication check. The flaw: the system trusts a cookie without validating it on the server. This opens the door to a classic attack known as **cookie poisoning**.

## **What’s Happening Behind the Scenes**
When you load the page, nothing obvious happens visually. The password isn’t displayed anywhere. Instead, your access is determined by a browser cookie.

If the server blindly trusts values stored in cookies, then modifying them becomes a trivial bypass.

## **Inspecting the Cookies**
Open dev tools:

- **Firefox:** `Ctrl + Shift + I` then go to Storage  
- **Chrome / Edge:** `Ctrl + Shift + I` then Application → Cookies

You will find a cookie:

```txt
level10_authorized = no
```

This single value blocks your access.

## **The Exploit: Editing the Cookie**
Change the value:

```txt
no
```

to:

```txt
yes
```

Your cookie should now read:

```txt
level10_authorized = yes
```

With this change made, submit **any password** on the Level 10 page, and the server grants access.

## **Why This Works**
The server uses the cookie as the final authority on whether you are authorized. Because the cookie is stored client-side, you can rewrite it freely. Proper authentication must always rely on server-controlled values, not editable client-side data.

## **Final Result**
Cookie poisoning bypasses the entire level simply by flipping:

```txt
level10_authorized = yes
```

