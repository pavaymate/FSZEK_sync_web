# KK könyvfigyelő (FSZEK_sync_web)

Egyoldalas, telefonra optimalizált webapp, ami a megadott FSZEK könyvek
**Központi Könyvtár (KK)** példányainak állapotát mutatja.

- FSZEK linkek beillesztése (egyszerre több is, soronként egy)
- Könyvenként az összes KK példány: lelőhely, jelzet, állapot (kölcsönözhető / kikölcsönözve + lejárat)
- Tömör, soros nézet ikonokkal (✓ kölcsönözhető, ✕ kikölcsönözve + lejárat), rendezés
- Egyéni sorrend: hosszan nyomva a sort húzással átrendezhető, a rendezés menüben „Egyéni sorrend” néven megmarad
- „Frissítés” gomb az összes könyvre
- Törlés a listából (kuka ikon)
- Mentő link: a lista visszaállítható egy linkből, ha a böngésző adatai törlődnek
- A lista és az utolsó állapot a telefon böngészőjében marad (localStorage)

## Hogyan működik

Nincs szerver: a böngésző közvetlenül a `fszekonline.fszek.hu` oldalról kéri le
az adatokat (a könyvtár szervere engedi a CORS-t). Lépések könyvenként:

1. Lekéri a rekord oldalt, ebből kiolvassa a címet és a példánylista munkamenet-URL-jét.
2. Ugyanazt a példánylista kérést küldi, amit a könyvtár oldala, és a válaszban lévő
   `itemsJson` adatból kiszűri a KK példányokat (`KK …` lelőhely vagy „Központi Könyvtár”).

## Közzététel (GitHub Pages)

Settings → Pages → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save.
Pár perc múlva elérhető: `https://pavaymate.github.io/FSZEK_sync_web/`.
Telefonon: Megosztás → „Hozzáadás a kezdőképernyőhöz”.
