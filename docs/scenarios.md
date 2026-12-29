# Testovací scénáře: Přihlášení e-mailem a heslem s uzamčením účtu

Zadání: Přihlášení e-mailem a heslem. Po 5 chybných pokusech se účet na 15 minut zamkne.

Upřesnění ze zadavatele:
- Jako chybný pokus se počítá jak špatné heslo k existujícímu účtu, tak zadání neexistujícího e-mailu. Počítadlo se vynuluje po úspěšném přihlášení.
- UI zobrazuje uživateli počet zbývajících pokusů po chybném zadání a informaci o zamčení (vč. doby) po dosažení limitu.
- Účet se odemkne automaticky po 15 minutách, nebo dříve jiným způsobem (např. reset hesla / zásah admina).

## S1 Úspěšné přihlášení platnými údaji
1. Tester zadá na přihlašovací stránce platný e-mail {{USER}} a odpovídající platné heslo {{PASSWORD}} a odešle formulář.
   Expected: Uživatel je přihlášen a přesměrován do aplikace, počítadlo chybných pokusů je 0.

## S2 Přihlášení s chybným heslem (1. pokus)
1. Tester zadá platný e-mail {{USER}} a nesprávné heslo a odešle formulář.
   Expected: Přihlášení je odmítnuto, zobrazí se chybová hláška a informace, že zbývají 4 pokusy, účet zůstává odemčený.

## S3 Postupné chybné pokusy snižují počet zbývajících pokusů
1. Tester provede 2. a 3. chybný pokus přihlášení se stejným e-mailem {{USER}} a různými nesprávnými hesly.
   Expected: Po každém pokusu se zobrazené číslo zbývajících pokusů sníží o 1 (tj. 3, poté 2), účet zůstává odemčený.

## S4 Páté chybné přihlášení zamkne účet
1. Tester provede 4. a následně 5. chybný pokus přihlášení ke stejnému účtu {{USER}}.
   Expected: Po 5. chybném pokusu je účet zamčen na 15 minut a zobrazí se hláška informující o zamčení a zbývající době do odemčení.

## S5 Přihlášení se správným heslem na zamčený účet
1. Tester během doby zamčení zadá správný e-mail {{USER}} a správné heslo {{PASSWORD}}.
   Expected: Přihlášení je odmítnuto s hláškou, že účet je dočasně zamčený, i přes správné přihlašovací údaje.

## S6 Zpráva o zamčení obsahuje zbývající čas
1. Tester zkontroluje text hlášky zobrazené po zamčení účtu a případně ji obnoví (reload stránky) po několika minutách.
   Expected: Hláška uvádí, za jak dlouho bude možné se znovu přihlásit, a zbývající čas se zmenšuje / odpovídá skutečně uplynulému času.

## S7 Automatické odemčení po uplynutí 15 minut
1. Tester počká (nebo pomocí testovacího nástroje posune čas) 15 minut od zamčení účtu a poté zadá správný e-mail {{USER}} a heslo {{PASSWORD}}.
   Expected: Přihlášení proběhne úspěšně, účet je odemčen a počítadlo chybných pokusů je vynulováno.

## S8 Úspěšné přihlášení vynuluje počítadlo chybných pokusů
1. Tester provede 2 chybné pokusy přihlášení k účtu {{USER}}, poté se přihlásí se správným heslem {{PASSWORD}}, odhlásí se a znovu zadá 1 chybné heslo.
   Expected: Po úspěšném přihlášení se počítadlo vynuluje na 0; následný chybný pokus ukazuje "zbývá 4 pokusy", ne pokračování v předchozím počítání.

## S9 Neexistující e-mail se počítá jako chybný pokus
1. Tester 5x za sebou zadá e-mail, který v systému neexistuje, s libovolným heslem.
   Expected: Každý pokus se počítá jako chybný; po 5. pokusu je (fiktivní nebo reálný) účet/IP ošetřen zamčením stejně jako u existujícího účtu, aniž by hláška prozradila, že e-mail neexistuje.

## S10 Prázdné přihlašovací pole
1. Tester odešle formulář s prázdným polem e-mail, poté s prázdným polem heslo, poté s oběma prázdnými poli.
   Expected: Formulář zobrazí validační chybu k vyplnění povinných polí a neodešle požadavek na přihlášení; pokus se nezapočítává do limitu chybných pokusů.

## S11 Neplatný formát e-mailu
1. Tester zadá do pole e-mail text, který neodpovídá formátu e-mailové adresy (např. "abc"), a libovolné heslo.
   Expected: Zobrazí se validační chyba formátu e-mailu, přihlašovací pokus se neodešle a nezapočítává se do limitu chybných pokusů.

## S12 Odemčení účtu resetem hesla před uplynutím 15 minut
1. Tester má zamčený účet {{USER}} a dříve než uplyne 15 minut dokončí proces "zapomenuté heslo" a nastaví nové heslo {{PASSWORD}}.
   Expected: Po úspěšném resetu hesla je účet odemčen ihned (nečeká se na uplynutí 15 minut) a přihlášení s novým heslem proběhne úspěšně.

## S13 E-mail nerozlišuje velikost písmen
1. Tester se přihlásí s e-mailem zapsaným jinou velikostí písmen, než byl registrován (např. VELKÁ písmena místo malých), a správným heslem {{PASSWORD}}.
   Expected: Přihlášení proběhne úspěšně, systém e-mail vyhodnocuje bez ohledu na velikost písmen.

## S14 Pokus o přihlášení během zamčení neprodlužuje dobu zamčení
1. Tester během aktivního zamčení provede další pokus o přihlášení (s libovolným heslem) a poté zkontroluje zobrazenou zbývající dobu zamčení.
   Expected: Doba zamčení se dalším pokusem neprodlužuje ani neresetuje, odemčení proběhne 15 minut od původního zamčení.

## S15 Souběžné pokusy ze dvou zařízení/prohlížečů
1. Tester se pokusí přihlásit ke stejnému účtu {{USER}} současně ze dvou různých prohlížečů/zařízení, přičemž na obou zadá nesprávné heslo.
   Expected: Oba chybné pokusy se započítají do společného limitu daného účtu a po dosažení 5 chybných pokusů je účet zamčen pro přihlášení z obou zařízení.
