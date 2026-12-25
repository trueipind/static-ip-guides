# Use Angel One SmartAPI through a proxy with a static IP

Angel One only accepts SmartAPI orders that come from the static IP registered on your API key. If your Python bot runs on home broadband or a machine without a fixed IP, route the official `smartapi-python` client through an authenticated proxy and register the proxy's exit IP with Angel One. `SmartConnect` takes a `requests` style `proxies` dict, so the change is small. You can use IPv4, or IPv6 with Angel One's newer API host, `apiconnect-v2.angelone.in`. This guide covers setup, the TOTP login, verifying the IP, and troubleshooting.

## What Angel One checks

From Angel One's notice on SmartAPI changes:

- From 1 April 2026, API order execution is accepted only from your registered static IP.
- You register one primary static IP and can add an optional secondary IP for backup.
- A static IP can be mapped to only one client at a time. Family members (as SEBI defines family) can share one through a written request to the broker.
- You can change the mapped IP no more than once per calendar week.

The SmartAPI team's forum announcement adds that static IP is mandatory for order and GTT APIs, not for the others. On 5 December 2026 the team [announced that IPv6 support is live](https://smartapi.angelone.in/smartapi/forum/topic/5559/ipv6-support).

The wider background is in [static IP for Indian broker APIs](17-indian-broker-api-static-ip.md).

## IPv4 or IPv6

By default the SDK sends requests to `apiconnect.angelone.in`. That host still publishes no AAAA record, so an IPv6-only exit address can't reach it. The newer host, `apiconnect-v2.angelone.in`, does have one, and so does the streaming host. Checked on 25 December 2026:

```bash
dig +short apiconnect-v2.angelone.in AAAA    # returns an ipv6 address
dig +short smartapisocket.angelone.in AAAA   # returns an ipv6 address
dig +short apiconnect.angelone.in AAAA       # empty: no ipv6
```

To use IPv6, set `root` when you create `SmartConnect`, as in the code below. If you use a ready-made platform that still calls the old host, use an IPv4 proxy.

## Step by step

1. Get an IPv4 or IPv6 proxy: host, port, username, password.
2. Check its exit IP with curl (below).
3. Log in to the SmartAPI portal and create an app with that IP as the primary static IP. Angel One's notice describes this as **Add App**, then entering the primary static IP. The forum post describes a **New Login** flow for static IP keys. Follow whatever the portal shows today.
4. Note the new API key. Older keys created before static IP keys may not work for orders.
5. Set up TOTP for your account in SmartAPI and keep the TOTP secret safe.
6. Install: `pip install smartapi-python pyotp`.
7. Create `SmartConnect` with the proxy and log in.

## Code

```python
import os

import pyotp
from SmartApi import SmartConnect

PROXY = os.environ["PROXY_URL"]  # http://USER:PASS@HOST:PORT

obj = SmartConnect(
    api_key=os.environ["ANGEL_API_KEY"],
    root="https://apiconnect-v2.angelone.in",  # needed for ipv6
    proxies={"http": PROXY, "https": PROXY},  # smartapi calls leave from the fixed ip
)

totp = pyotp.TOTP(os.environ["ANGEL_TOTP_SECRET"]).now()
session = obj.generateSession(
    os.environ["ANGEL_CLIENT_CODE"],
    os.environ["ANGEL_PIN"],
    totp,
)
print(obj.getProfile(session["data"]["refreshToken"])["data"]["name"])
```

`generateSession` takes your client code, your PIN and the current six digit TOTP. On success it stores the JWT on the object, so later calls on `obj` are authenticated.

If you're on an older `smartapi-python` that doesn't accept `proxies`, set the proxy environment variables before importing, in a process that only runs the bot. The client uses `requests`, which reads them:

```python
import os

PROXY = os.environ["PROXY_URL"]
for v in ("HTTPS_PROXY", "https_proxy", "HTTP_PROXY", "http_proxy"):
    os.environ[v] = PROXY

from SmartApi import SmartConnect
```

## A note on TOTP

The TOTP code is computed from your secret and your machine's clock. If the clock on your VPS or Raspberry Pi drifts, the code will be wrong and login fails, which looks like an auth error but has nothing to do with the IP. Keep time synced (NTP) on the machine that runs the bot. Generate the code right before calling `generateSession`, not at startup, because each code is only valid for a short window.

## Placing an order

```python
params = {
    "variety": "NORMAL",
    "tradingsymbol": "SBIN-EQ",
    "symboltoken": "3045",
    "transactiontype": "BUY",
    "exchange": "NSE",
    "ordertype": "LIMIT",
    "producttype": "DELIVERY",
    "duration": "DAY",
    "price": "550",
    "quantity": "1",
}
order_id = obj.placeOrder(params)
print(order_id)
```

This only shows that orders go through the same proxied client. `symboltoken` and `tradingsymbol` values come from Angel One's instrument master, and the allowed field values are in the SmartAPI docs. Check them before sending a real order.

## How to check it worked

```bash
curl -x http://USER:PASS@HOST:PORT https://ifconfig.co
```

And from Python with the same proxy dict:

```python
import os
import requests

PROXY = os.environ["PROXY_URL"]
print(requests.get("https://ifconfig.co/ip", proxies={"https": PROXY}, timeout=10).text)
```

You should see an address that matches the static IP on your SmartAPI app exactly.

## Troubleshooting

**Login works, orders rejected.** Only order and GTT calls are IP checked, so login and profile succeed from any IP. Print the egress IP from inside the bot and compare it with the app's registered IP. Also make sure you're using the API key of the app that has the static IP.

**Connection errors on every call over an IPv6 proxy.** The code is still calling `apiconnect.angelone.in`, which has no IPv6. Set `root` to `https://apiconnect-v2.angelone.in`, or switch to an IPv4 exit.

**Invalid TOTP.** Check the machine clock and the secret. Don't reuse a code generated a minute ago.

**Session errors the next day.** SmartAPI sessions expire. Log in again with a fresh TOTP; it is not an IP problem.

**407 Proxy Authentication Required.** Wrong proxy username or password, or special characters in the password that need URL encoding in `PROXY_URL`.

**Can't register the IP.** It may already be mapped to another client, or you may have used this week's change.

For more on `requests` proxies, see [use a proxy with Python requests](07-python-requests-proxy.md).

## Using a dedicated static IP

Any proxy or server with a fixed public IP address that only you use works with SmartAPI. TrueIP offers [dedicated static IPs for algo trading](https://www.trueip.in/algo-static-ip/?utm_source=github&utm_medium=guides) from Mumbai, delivered as an authenticated HTTP proxy with its own host, port, username and password. For Angel One, IPv6 is ₹50 a month and IPv4 is ₹200 a month, plus 18% GST; each IP belongs to one account, is never shared or rotated, and stays the same on renewal.

## Sources

- https://www.angelone.in/news/market-updates/what-s-changing-in-angel-one-s-smartapi-access-from-april-1-2026
- https://smartapi.angelone.in/smartapi/forum/topic/5352/static-ip-based-api-keys-now-live-old-flow-still-supported-temporarily
- https://smartapi.angelone.in/smartapi/forum/topic/5559/ipv6-support
- https://smartapi.angelbroking.com/docs
- https://github.com/angel-one/smartapi-python
- https://github.com/angel-one/smartapi-python/blob/main/SmartApi/smartConnect.py
- https://pyauth.github.io/pyotp/
- https://requests.readthedocs.io/en/latest/user/advanced/#proxies

_Maintained by [TrueIP](https://www.trueip.in/?utm_source=github&utm_medium=guides). Last checked 25 December 2026._
