# Ghost Crew Manager (GCM)

[English](README.md)

GCM je bezplatná aplikácia pre Windows na správu dedicated serverov **ARK: Survival Ascended**. Servery na počítači, na ktorom beží, inštaluje, spúšťa, stráži a aktualizuje a stará sa o zálohy, módy, pluginy a nastavenia.

> **Toto je beta.** Skôr než GCM zverejníš živý server, odlož si vlastnú kópiu savov a nastavení.

## Čo treba

- 64-bitový Windows 10 alebo 11, prípadne Windows Server 2019 alebo novší.
- Priečinok, do ktorého môže GCM zapisovať, napríklad `D:\GCM`. Nie `Program Files`, tam by sa GCM nevedel sám aktualizovať.

Nič ďalšie sa neinštaluje, .NET je súčasťou.

## Inštalácia

1. Otvor [Releases](https://github.com/zocharik/gcm-releases/releases) a z najnovšieho vydania stiahni **`GCM-win-Portable.zip`**. Ostatné súbory slúžia na aktualizácie samotného GCM.
2. Celý ZIP rozbaľ do prázdneho priečinka, napríklad `D:\GCM`.
3. V tom priečinku spusti **`GCM.exe`**.
4. Pridaj server cez **Import existing server…** alebo **New server…**. GCM sám od seba žiadny server nepridá. Slovenčina sa zapína v **Settings › General**.

Ak ten istý server po páde reštartuje aj iný nástroj alebo skript, najprv ho vypni. Dva watchdogy by sa o server bili.

### Windows varuje pred neznámym vydavateľom

GCM zatiaľ nie je digitálne podpísaný, preto môže Windows SmartScreen ukázať modré okno s varovaním. Ak máš ZIP z tejto stránky, klikni na **Ďalšie informácie** a potom na **Napriek tomu spustiť**.

## Aktualizácie

GCM si nové verzie hľadá na tejto stránke sám a nepotrebuje účet ani token. Novú verziu stiahne a pred inštaláciou sa opýta. Zmeniť sa to dá v **Nastavenia › Všeobecné**.

Ak máš nainštalovanú verziu 0.7.1-beta.91 alebo staršiu, nastav **Nastavenia › Všeobecné › Kanál aktualizácií** na **Beta**. Inak GCM nenájde žiadnu aktualizáciu, kým vychádzajú len bety.

## Nahlásenie chyby

Otvor [issue](https://github.com/zocharik/gcm-releases/issues) po slovensky alebo anglicky a napíš:

- verziu GCM, je v titulku okna,
- verziu Windows,
- čo si robil, čo malo nastať a čo sa stalo.

Často pomôže priečinok `Logs` vedľa `GCM.exe`. **Issues sú verejné:** najprv z nich odstráň heslá, kľúče, odkazy na webhooky, IP adresy a mená hráčov a nikdy neprikladaj priečinok `Data`.

## Licencia

GCM sa používa zadarmo a bez záruky, pozri [podmienky používania](LICENSE.txt) (v angličtine). Licencie knižníc sú v priečinku `current\licenses` každej inštalácie.

GCM je nezávislý projekt. Nevytvára ho, neschvaľuje ani nepodporuje Studio Wildcard ani Snail Games.
