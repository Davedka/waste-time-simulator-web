Waste Time Simulator – Teljes Technikai és Felhasználói Dokumentáció
A Waste Time Simulator egy minimalista stílusú, böngészőben futó inkrementális (úgynevezett idle vagy clicker) játék. A projekt egyetlen állományból áll, amely magában foglalja a szerkezeti felépítést (HTML), a vizuális megjelenítést (CSS) és a játékmenet logikáját (JavaScript). A program célja a tiszta időkihasználás szimulálása egy letisztult, figyelemelterelés-mentes felületen keresztül.

1. Felhasználói Felület és Vizuális Megjelenés (HTML és CSS)
Az alkalmazás szándékosan egy üres, sötét képernyő hatását kelti, hogy felerősítse a minimalista hangulatot.

Főképernyő
Pontszám Kijelző: A képernyő mértani középpontjában egy nagyméretű, félkövér betűtípussal szedett számláló található. Ez mutatja a felhasználó aktuálisan birtokolt pontjainak pontos összegét. A szám lefelé kerekítve jelenik meg, hogy elkerülje a tizedesjegyek okozta vizuális zajt.

Sebesség Kijelző: A pontszám alatt egy kisebb, szürke színű szöveg tájékoztatja a játékost az aktuális termelési rátáról, azaz a másodpercenként kapott pontok számáról (pont / másodperc).

Bolt Megnyitása Gomb: A szövegek alatt helyezkedik el a Bolt (Shop) feliratú gomb. A gomb sötétszürke hátterű, amely fölé vive a kurzort világosabb árnyalatúra vált, jelezve a kattinthatóságot.

Bolt Felület (Modális Ablak)
Amikor a felhasználó rákattint a Bolt gombra, a háttér előtt megjelenik egy központosított, kerettel ellátott panel.

Aktuális Egyenleg: A bolt fejlécében a játékos újra láthatja a pontos egyenlegét, így nem kell bezárnia az ablakot a pontjai ellenőrzéséhez.

Fejlesztési Gomb: Ez a felület központi interaktív eleme. A gombon dinamikusan változik a szöveg, mindig az aktuális vásárlási árat mutatva. Ha a játékosnak nincs elég pontja, a gomb automatikusan beszürkül, a kurzor letiltó jelzést vesz fel, és a kattintás nem vált ki hatást.

Bezárás Gomb: Egy piros színű gomb a panel alján, amellyel a játékos visszatérhet az alapértelmezett, üres főképernyőre.

2. Játékmenet és Fejlesztési Logika (JavaScript)
A játék működését három fő globális változó és egy beépített időzítő határozza meg.

Alapvető Működés és Időzítés
A játék indításakor a pontok száma 0, míg a kezdő sebesség 1 pont másodpercenként. A háttérben egy folyamatosan futó időzítő (setInterval) minden 1000 ezredmásodpercben (azaz másodpercenként egyszer) hozzáadja az aktuális sebesség értékét a teljes pontszámhoz, majd azonnal frissíti a képernyőt.

A Fejlesztési Mechanizmus és Exponenciális Ár növekedés
A játék egyetlen, de rendkívül erőteljes fejlesztési lehetőséget tartalmaz: a ponttermelési sebesség duplázását.

Sebesség Növekedése: Minden sikeres vásárlásnál az aktuális másodpercenkénti pontszám megszorzódik 2-vel. A sorozat így alakul: 1, 2, 4, 8, 16, 32, 64, és így tovább.

Exponenciális Árképzés: Annak érdekében, hogy a játékmenet ne váljon túl gyorssá, a fejlesztés ára minden vásárlás után az előző ár 2.5-szeresére növekedik. A kezdeti 10 pontos árról indulva a költségek a következő képlet szerint alakulnak: Új ár = Lekerekítve(Régi ár * 2.5). Ez garantálja, hogy a játékosnak egyre több időt kell várakozással töltenie a következő szint eléréséhez.

3. Korlátozások és a Végjáték (Maximális Limit)
A szoftver tartalmaz egy szigorú felső korlátot, amely megakadályozza, hogy a számok kezelhetetlenné váljanak, vagy hogy a játékos csillagászati méretű (például több milliárdos) pontszámokat érjen el másodpercenként.

A 250 000 pont/másodperc Limit
A kódba épített állandó (MAX_PPS) meghatározza, hogy a termelési sebesség nem lépheti át a 250 000 pontot másodpercenként.

Levágási Logika: Vásárláskor a rendszer ellenőrzi a szorzás eredményét. Ha a sebesség a duplázás következtében meghaladná a 250 000-et, a JavaScript felülírja az értéket, és pontosan 250 000-re korlátozza azt.

A Bolt Lezárása: Amint a sebesség eléri a 250 000-es határértéket, a fejlesztési gomb véglegesen eltűnik a bolt felületéről. Helyette egy arany színű figyelmeztető szöveg jelenik meg: "Elérted a maximális sebességet (250 000 pont/mp)!". Ezt követően újabb fejlesztést már nem lehet vásárolni, a pontok innentől kezdve fixen, maximális sebességgel növekednek a végtelenségig.

4. Függőségek és Telepítés
A program teljesen önálló, kliensoldali alkalmazás.

Szükséges technológiák: Bármilyen modern webböngésző (például Google Chrome, Mozilla Firefox, Microsoft Edge vagy Safari).

Külső erőforrások: Nincsenek. A játék nem igényel internetkapcsolatot, nem tölt be külső betűtípusokat, ikonokat vagy szkripteket.

Futtatás: A forráskódot egy index.html nevű szöveges fájlba kell elmenteni, majd a fájlra duplán kattintva az azonnal futtatható a böngészőben.
