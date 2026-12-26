# How to get your band's key

Apps other than Zepp Life need your band's **auth key** before the band will talk to them. The key is made when you pair the band with Zepp Life, and it is saved in your Zepp account. This page shows how to get the key for **your own band, from your own account**.

## Keep it private

- Treat the key like a password. Anyone who has it and is close to your band may be able to connect to it.
- Never post it in an issue, a chat or a screenshot.
- Do not unpair or reset the band afterwards. Pairing again makes a new key, and the old one stops working.

## What you need

- A band that is already paired with Zepp Life
- A computer with Chrome, Brave or another Chromium browser
- The same sign-in you use in Zepp Life

## Steps

1. Open [watchface.zepp.com](https://watchface.zepp.com), which is Zepp's own site, and click **Login**. Sign in with the same account you use in Zepp Life.
2. When you are back on the Watchface Maker page, open the browser console: **Cmd + Option + J** on a Mac, **Ctrl + Shift + J** on Windows or Linux.
3. Paste the code below and press **Enter**. If the browser stops you, type `allow pasting`, press Enter, and paste again.
4. An orange **Copy key** button appears on the page. Click it. The key is now on your clipboard.
5. Paste the key into the app that needs it. It is 32 characters long, using 0-9 and a-f.
6. Reload the page to remove the button.

> Only paste code into the console if you trust it. This code reads your Zepp sign-in from the page, asks Zepp's server for your list of devices, and puts the key behind a button. It sends nothing anywhere else and changes nothing in your account.

```js
(async () => {
  const cookie = (name) => document.cookie.match(new RegExp("(?:^|; )" + name + "=([^;]*)"))?.[1];
  const saved = cookie("hm-user-login-info");
  const login = saved
    ? JSON.parse(decodeURIComponent(saved)).token_info
    : { user_id: cookie("userid"), app_token: cookie("apptoken") };
  if (!login?.user_id) return console.log("Please sign in first.");

  const reply = await fetch(
    "https://api-mifit-us3.zepp.com/users/" + login.user_id + "/devices?enableMultiDevice=true",
    { headers: { apptoken: login.app_token, appname: "com.huami.midong", appplatform: "android_phone" } }
  );
  if (!reply.ok) return console.log("Zepp's server said no. Code " + reply.status);

  const bands = ((await reply.json()).items || [])
    .map((d) => {
      const info = typeof d.additionalInfo === "string" ? JSON.parse(d.additionalInfo || "{}") : d.additionalInfo || {};
      return { key: info.auth_key, inUse: d.activeStatus == 1 };
    })
    .filter((b) => b.key)
    .sort((a, b) => b.inUse - a.inUse);
  if (!bands.length) return console.log("No band key found on this account.");

  const box = document.createElement("div");
  box.style.cssText = "position:fixed;top:80px;left:50%;transform:translateX(-50%);z-index:2147483647;" +
    "background:#fff;padding:20px;border-radius:14px;box-shadow:0 8px 40px #000;display:flex;gap:12px";
  bands.forEach((band, i) => {
    const button = document.createElement("button");
    const label = "Copy key" + (bands.length > 1 ? " " + (i + 1) : "") + (band.inUse ? " (in use)" : "");
    button.textContent = label;
    button.style.cssText = "background:#e84e2c;color:#fff;border:0;border-radius:10px;padding:14px 22px;" +
      "font:600 18px sans-serif;cursor:pointer";
    button.onclick = async () => {
      try {
        await navigator.clipboard.writeText(band.key);
        button.textContent = "Copied!";
      } catch {
        button.textContent = "Copy failed, click again";
      }
      setTimeout(() => (button.textContent = label), 2500);
    };
    box.append(button);
  });
  document.body.append(box);
})();
```

If you see more than one button, use the one that says **in use**.

## If it does not work

| Message | What to do |
|---|---|
| Please sign in first | Go back to step 1, and run the code on watchface.zepp.com, not on the login page. |
| Zepp's server said no | Sign out, sign in again, and run the code again. |
| No band key found | Check that this is the account your band is paired with in Zepp Life. |

## What was tested

This way worked in December 2026 with a Xiaomi Smart Band 7, a Google sign-in, and a Chromium browser on a Mac. Other sign-ins and regions were not tested.

## Credit

The method comes from the [Gadgetbridge project's pairing guide](https://gadgetbridge.org/basics/pairing/huami-xiaomi-server/), which also lists other ways to get the key. This page is not linked to Zepp or Xiaomi.
