# Episode 3: FortiWeb CVE-2026-142383

> Patched FortiWeb? You are not done yet. The firmware update closes the hole, but it does not remove admin accounts that attackers already created.

- Site guide (full write-up, video): https://lucian-ceusan.vercel.app/rezolvari-cyber/fortiweb-cve-2026-142383
- Episode list: https://lucian-ceusan.vercel.app/minutul-educativ
- LinkedIn post: [https://www.linkedin.com/feed/update/urn:li:activity:7543333461445709824/](https://www.linkedin.com/feed/update/urn:li:activity:7543333461445709824/)
- Post text (EN + RO): [post.md](post.md)

## The facts (checked against sources)

- Fortinet advisory FG-IR-26-280, published 9 Dec 2026: improper access control in the FortiWeb management GUI, unauthenticated, CVSS 9.8, listed as exploited.
- Lava Security (16 Dec 2026) saw exploitation from 15 Dec: attackers create backdoor admin accounts; upgrading does not remove accounts already planted.
- Fixed in 8.0.6, 7.6.10, 7.4.14, 7.2.13.

## How to fix it: 5 steps

1. Upgrade to 8.0.6, 7.6.10, 7.4.14 or 7.2.13 (or newer).
2. Until then, disable HTTP/HTTPS management on internet-facing interfaces.
3. Review the admin list: any account you did not create?
4. Check recent logins and SSH sessions.
5. If you find one, treat the device as compromised and rotate the passwords stored in its configuration.

## Sources

- Fortinet PSIRT: https://fortiguard.fortinet.com/psirt/FG-IR-26-280
- Lava Security: https://lava.security/blog/fortiweb-cve-2026-142383-exploited-in-the-wild
- CyberSecureFox: https://cybersecurefox.com/en/lava-fortiweb-attacks-leave-admin-backdoors-after-patch/

I did not test these steps on a real FortiWeb. Follow the Fortinet advisory for your exact version.
