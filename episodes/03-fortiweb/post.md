# Episode 3: FortiWeb CVE-2026-142383 (LinkedIn post text, EN + RO)

Status: **not published on LinkedIn yet**. See README for the post URL placeholder.

```
Patched FortiWeb? You're not done yet.

CVE-2026-142383 (FortiWeb management GUI, CVSS 9.8) is exploited in the wild. Lava Security saw attackers creating hidden admin accounts from Dec 15. The firmware update closes the hole, but it does not remove accounts already created.

How to fix it (from Fortinet FG-IR-26-280):
1. Upgrade: 8.0.6, 7.6.10, 7.4.14 or 7.2.13 (or newer).
2. Until then: disable HTTP/HTTPS management on internet-facing interfaces.
3. Review the admin list: any account you did not create?
4. Check recent logins and SSH sessions.
5. If you find one, treat the device as compromised: rotate the passwords stored in its config.

Do you audit admin accounts after patching, or only before? Tell me in the comments.

#Fortinet #FortiWeb #CyberSecurity #Networking #InfoSec #NOC #MinutulEducativ #Romania

---

Ai făcut patch la FortiWeb? Nu ai terminat încă.

CVE-2026-142383 (interfața de administrare FortiWeb, CVSS 9.8) este exploatată. Lava Security a văzut din 15 dec. atacatori care creează conturi de admin ascunse. Actualizarea închide breșa, dar nu șterge conturile deja create.

Cum te aperi (din Fortinet FG-IR-26-280):
1. Actualizează la 8.0.6, 7.6.10, 7.4.14 sau 7.2.13 (sau mai nou).
2. Până atunci: dezactivează administrarea HTTP/HTTPS pe interfețele expuse la internet.
3. Verifică lista de admini: există vreun cont pe care nu l-ai creat tu?
4. Verifică logările recente și sesiunile SSH.
5. Dacă găsești unul, tratează dispozitivul ca fiind compromis: schimbă parolele stocate în configurație.

Auditați conturile de admin după patch sau doar înainte? Spuneți-mi în comentarii.

#Fortinet #FortiWeb #CyberSecurity #Networking #InfoSec #NOC #MinutulEducativ #Romania

=== FIRST COMMENT ===
Surse verificate / Verified sources:
Fortinet PSIRT FG-IR-26-280: https://fortiguard.fortinet.com/psirt/FG-IR-26-280
Lava Security: https://lava.security/blog/fortiweb-cve-2026-142383-exploited-in-the-wild
CyberSecureFox: https://cybersecurefox.com/en/lava-fortiweb-attacks-leave-admin-backdoors-after-patch/
(Sunt începător și explic avizele publice / I'm a beginner explaining public advisories.)
```
