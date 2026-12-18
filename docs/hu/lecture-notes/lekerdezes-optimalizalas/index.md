# Lekérdezés optimalizálás

Képzeljük el, hogy a játékbolt webshopjában a vásárló rákeres egy termékre. Amíg a boltnak csak pár száz terméke és néhány tucat megrendelése van, minden azonnal betölt. Pár év múlva viszont már százezres nagyságrendű megrendelés és több millió megrendelés tétel van az adatbázisban, és ugyanaz a keresés hirtelen másodpercekig tart. A kód közben semmit sem változott, csak az adat lett több.

Ez azért fontos, mivel egy adatvezérelt rendszerben az adat mennyisége folyamatosan nő, a felhasználók viszont ugyanolyan gyors választ várnak. 

## Mi a lekérdezés optimalizálás?

Gondoljunk egy könyvtárra. Ha a könyvtárostól egy könyvet kérünk, csak azt mondjuk meg, *mit* keresünk, azt nem, hogy *hogyan* találja meg. Ő dönti el, hogy a katalógusban néz utána, vagy végigsétál a polcok között. Az eredmény mindkét esetben ugyanaz, a ráfordított idő viszont nagyon eltérő.

Az SQL ugyanígy **deklaratív** nyelv: a lekérdezésben azt írjuk le, *milyen* eredményt szeretnénk, azt viszont nem, hogy az adatbázis-kezelő *hogyan* állítsa elő. Ugyanaz a lekérdezés tehát többféleképpen is végrehajtható, és ezek között nagyságrendi különbségek lehetnek: futhat másodpercekig vagy akár napokig is. Az optimalizálás az adatbázis-kezelő feladata: a lehetséges végrehajtási tervek közül kiválasztja azt, amelyiknek a legkisebb a becsült költsége.

A költség itt a **válaszidőt** jelenti, amelyet három tényező befolyásol:

- **I/O költség**: az adatbázisokban ez a meghatározó (írás, olvasás, pozicionálás a háttértáron),
- **CPU használat**: összetett lekérdezések, bonyolult számítások,
- **memória használat**: a gyorsítótár (cache) hatása.

## Végrehajtási terv és optimalizáló

### A lekérdezés feldolgozásának menete

Nézzük meg, milyen lépéseken megy keresztül egy lekérdezés:

1. **Elemző**: lefordítja a lekérdezést, és elkészíti belőle a **logikai tervet**.
2. **Optimalizáló**: a logikai tervből elkészíti a **fizikai tervet**, vagyis eldönti, hogyan járja be a táblákat, és hogyan kapcsolja össze őket.
3. **Sorfordító**: a fizikai tervet I/O műveletekre képezi le.
4. **Végrehajtó**: végrehajtja a műveleteket.

### Logikai terv

A logikai terv egy **elemző fa**: a levelei a relációk (táblák), a csomópontjai a műveletek, az adat pedig lentről felfelé áramlik. A műveletek a relációs algebra műveletei: Descartes-szorzat, projekció, szelekció (szűrés), összekapcsolás (join), ismétlődések szűrése, csoportosítás és rendezés.

Egy egyszerű lekérdezésnek is több, egymással **ekvivalens** logikai terve lehet, vagyis olyan tervek, amelyek ugyanazt az eredményhalmazt adják.

Az optimalizáló **ekvivalens átalakításokkal** keresi a legkisebb költségű tervet. Ilyen átalakítás például, hogy két szűrés sorrendje felcserélhető, az összekapcsolás felcserélhető és csoportosítható, illetve a szűrés levihető a join alá, ha a szűrt attribútumok csak az egyik táblában szerepelnek.

### Miért nem lehet minden tervet végignézni?

Gondoljuk végig, hány sorrendben lehet összekapcsolni *n* darab táblát. Már 7 tábla esetén 665 280 lehetőség van, 10 tábla esetén pedig 176 milliárd. Dinamikus programozással ez lecsökkenthető kb. 59 000 alternatívára, de még ez is túl sok, ráadásul a join sorrendje mellett rengeteg egyéb tényező is számít. Az optimalizálás költsége tehát túl nagy lenne, ezért a rendszer **heurisztikákat** használ, és költségbecslés alapján „levágja” a keresési tér egy részét.

A heurisztika legfontosabb szabályai:

- **szűrjünk minél előbb**: a szűrési műveleteket lefelé mozgatjuk a fában,
- **projektáljunk minél előbb**: így kevesebb attribútummal kell dolgozni,
- **a legerősebb szűréssel kezdjünk**,
- **a legszűkebb joinokkal kezdjünk**, mert így kisebb az átmeneti halmaz,
- **Descartes-szorzat** csak akkor legyen, ha a lekérdezés kifejezetten erre utasít (például `select * from Category, Product`).

### Az MS SQL Server optimalizálója

Az MS SQL Server a költséget statisztikák alapján értékeli. Egyszerűbb lekérdezésekhez egyértelműen, szabály alapon elkészíthető egy **triviális terv**. Ha ez nem lehetséges, egy háromfázisú optimalizáló dolgozik:

- **0. fázis**: egyszerű átalakítások; ha a költség egy küszöb alatt van, a terv már végrehajtható,
- **1. fázis**: kibővített átalakítások, szintén egy küszöbértékkel,
- **2. fázis**: a párhuzamos végrehajtás vizsgálata.

### Fizikai terv

A fizikai terv pontosan meghatározza, milyen műveletet hajt végre a rendszer az egyes csomópontokban. Két fajta operátorból áll: a relációkat beolvasó operátorokból, illetve a relációs algebrai műveleteket végrehajtó operátorokból. A költségbecslés alapú tervezésnél három dolgot kell eldönteni: a táblák elérési módját (lásd az [Indexek](#indexek)), a join megvalósítási módját (lásd a [Join algoritmusok](#join-algoritmusok)) és a join sorrendjét.

### Terv alternatívák és plan cache

Egy lekérdezéshez több terv is készülhet, a köztük lévő különbség hatalmas lehet: másodpercek vagy akár napok. A költség azon múlik, hogy az egyes fázisokban hány sor az eredmény, ezt pedig a rendszer **statisztikák** alapján becsli. A statisztikák legyenek naprakészek, mert elavult statisztika rossz végrehajtási tervet eredményez.

A kiszámolt tervek egy gyorsítótárba (**plan cache**) kerülnek: ha ugyanolyan szerkezetű lekérdezés érkezik, a rendszer ugyanazt a tervet használja újra. Ha viszont a statisztikák nem frissülnek, ez rossz tervhez vezethet, ezért a statisztikák frissítését be kell állítani.

## Indexek

Gondoljunk egy vastag könyvre: ha egy fogalmat keresünk benne, nem lapozzuk végig az egészet, hanem a tárgymutató alapján megnézzük, melyik oldalon van. Az adatbázisban az **index** pontosan ezt a szerepet tölti be.

### Táblaelérési módok

Alapvetően kétféle megközelítés van:

1. **Table scan** (teljes átvizsgálás): akkor használja a rendszer, ha nincs alkalmazható index, ha minden rekordra szükség van, vagy ha kicsi a tábla.
2. **Index alapú átvizsgálás**: szűrésnél, ha a szűrési feltételre van index, illetve rendezésnél, ha a rendezési feltételre van index.

Az indexelt elérési módok:

- **Clustered index scan**: az adatblokkok az index szerint rendezve vannak, és a rendszer ezen halad végig. Ha van clustered index, a table scan helyett ezt használja.
- **Nonclustered index scan**: hasonló a clustered index scan-hez.
- **Clustered / Nonclustered index seek**: a B* fa leveleit egy kezdőelemtől járja be, így tudja kiértékelni például a `>`, `<` és `between` feltételeket.

### MS SQL Server indexei

Az MS SQL Server indexei **B\* fa** alapúak, és lehetnek egyszerűek vagy összetettek.

- **Clustered index**: az adatblokkok sorrendje az index szerinti, ezért egy táblán csak egy lehet. Definiált elsődleges kulcsnál automatikusan létrejön.
- **Nonclustered index**: a levéleleme nem fizikai címet tartalmaz, hanem a rekord kulcsát a clustered indexben. Ha teljes rekordra van szükség, a rendszer ezzel a kulccsal a clustered indexből is kiolvassa a rekordot (*key lookup*). Ez dupla index olvasás.
- **Cover index** (*included column*): a B* fa leveleit kiegészítjük további oszlopokkal, így a tényleges rekordot nem kell kiolvasni.

### Jó tanácsok az indexekhez

- Egy táblán egy lekérdezésben általában csak egy indexet tud használni a rendszer, és ezt egy join művelet is „elhasználhatja”.
- Összetett indexnél a hierarchia, vagyis az oszlopok sorrendje számít.
- Ha a kulcs bármilyen kifejezésben szerepel, az optimalizáló nem tudja használni az indexet.

## Join algoritmusok

Két tábla összekapcsolására (például a `Product` és a `Category`) több algoritmus is létezik:

- **Nested loop join**: két egymásba ágyazott ciklus, a külső tábla minden sorához végignézi a belső tábla sorait. Tetszőleges méretű táblákra működik, nagyon kis táblákra ez a leggyorsabb módszer. I/O költsége a két tábla blokkszámának szorzatával arányos.
- **Hash join**: rendezetlen táblákra, ha legalább az egyik kicsi. Első menetben beolvassa a kisebb táblát, és a join oszlopa szerint vödrös hash-t épít belőle. Második menetben beolvassa a nagyobb táblát, és a hash-ben keresi a kapcsolódó rekordokat. I/O költsége a két tábla blokkszámának összegével arányos.
- **Sort merge join**: a két rendezett táblát összefésüli, vagyis egyszerre járja be őket. Ha a táblák még nincsenek rendezve, a join kulcs szerinti rendezés plusz költség. Azonos méretű táblák esetén előnyös, főleg ha már rendezettek. I/O költsége szintén a blokkszámok összegével arányos, de ha az egyik tábla jelentősen kisebb, a hash join gyorsabb.

## Miért fontos?

- **Válaszidő.** Ugyanaz a lekérdezés jó tervvel másodpercek, rossz tervvel akár napok alatt fut le, ezt a felhasználó közvetlenül érzi.
- **Erőforrás-használat.** A felesleges táblaolvasások és rendezések I/O-t, CPU-t és memóriát fogyasztanak, ami a többi lekérdezést is lassítja.
- **Skálázhatóság.** Kis adatmennyiségnél szinte minden terv gyors, a különbség a növekvő adatmennyiséggel jön elő.
- **Konkurencia.** A tranzakciókezelésnél a zárak a tranzakció végéig is megmaradhatnak. A hosszabban futó lekérdezések tehát tovább tartják a zárakat, így több várakozást és holtpontot okozhatnak.