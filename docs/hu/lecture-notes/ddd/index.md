# Domain-driven design

## Mi a DDD?

Képzeljük el, hogy a játékboltban bevezetnek egy új szabályt: egy megrendelést már nem lehet módosítani, ha kiszállították. Ezt a szabályt be kell tartani a webes felületen, a mobilalkalmazásban és a REST API-n keresztül érkező kéréseknél is. Ha mindegyik helyen külön írjuk meg, akkor a következő szabályváltozásnál könnyen előfordul, hogy valahol elfelejtjük átírni, és a rendszer máshogy fog viselkedni attól függően, honnan érkezik a kérés.

Ez azért fontos, mivel egy adatvezérelt rendszerben az üzleti szabályok folyamatosan változnak, és minél nagyobb a rendszer, annál nehezebb követni, hol vannak. Erre a problémára ad egy lehetséges választ a domain-driven design.

A *Domain-driven design* egy szoftvertervezési megközelítés, amelyet Eric Evans írt le 2003-ban megjelent könyvében (*Domain-Driven Design: Tackling Complexity in the Heart of Software*). Az alapgondolata az, hogy a szoftver szerkezetét és nyelvezetét az **üzleti terület** (*domain*) határozza meg, nem pedig a használt technológia (adatbázis, keretrendszer, felhasználói felület).

!!! example ""
    Vegyük egy játékbolt adatbázisát. Itt a domain a kereskedelem: termékek, kategóriák, vevők, megrendelések, számlák. A DDD szerint a kódnak ezeket a fogalmakat és szabályokat kell tartalmaznia, vagyis az üzlet működését kell tükröznie.

Fontos tehát, hogy a DDD nem egy konkrét technológia vagy keretrendszer, hanem egy gondolkodásmód és minták gyűjteménye. A háromrétegű architektúrában az **üzleti logikai rétegre** fókuszál.

## Alapfogalmak

### Domain és domain modell

- **Domain**: az a valós problématerület, amelyet a szoftver kiszolgál, például oktatásszervezés (gondoljunk a Neptunra), banki ügyintézés vagy raktárkezelés.
- **Domain modell**: a domain fogalmainak, kapcsolatainak és szabályainak leképezése a kódban. Ez nem csak adatokat tartalmaz, hanem **viselkedést** is, vagyis az üzleti szabályok magukban a modell objektumaiban élnek.

!!! note "Anemikus és gazdag modell"
    Ha az entitásaink csak adatmezőkből állnak (getter/setter), és minden logika külső szolgáltatásosztályokban van, azt *anemikus domain modellnek* nevezzük. Ezzel ellentétben a DDD a „gazdag” modellt részesíti előnyben: például az `Order` osztály maga tudja, hogyan kell hozzáadni egy tételt, és mikor nem lehet már módosítani.

### Közös nyelv (ubiquitous language)

A fejlesztők és az üzleti szakértők **egyetlen, közös szókincset** használnak, és ez a szókincs jelenik meg a kódban is: az osztályok, metódusok és változók nevében. Ha a szakértő arról beszél, hogy egy termék forgalmazását leállítjuk, akkor a kódban is egy ugyanígy elnevezett művelet legyen (például a `StopSellingProduct`), ne egy általános módosítás. Ez fontos, mivel így a kódot a domain ismerője is el tudja olvasni, a félreértések pedig korán kiderülnek.

## Bounded context

Egy nagyobb rendszerben ugyanaz a szó a különböző részeken mást jelenthet. Gondoljuk végig, mit jelent a „termék” a játékboltban:

- a raktárban egy fizikai darab, amelynek van helye és készletmennyisége,
- az értékesítésben egy katalóguselem árral, leírással és kategóriával,
- a szállításnál pedig egy csomag, amelynek a súlya és a mérete számít.

Ha mindezt egyetlen `Product` osztályba próbálnánk belezsúfolni, egy hatalmas, komplex és átláthatatlan osztályt kapnánk. Erre ad megoldást a **bounded context** (határolt kontextus): ez egy jól elhatárolt rész, amelyen belül a modell és a közös nyelv egyértelmű. Minden kontextusnak saját modellje van, a kontextusok közötti kapcsolatokat (*context map*) pedig külön, tudatosan tervezzük meg.

A bounded context gyakran jó kiindulópont arra is, hogy hol vágjuk fel a rendszert modulokra vagy mikroszolgáltatásokra.

## Építőelemek

A DDD-nek vannak úgynevezett taktikai mintái (tactical patterns), ezek adnak konkrét eszközöket a domain modell felépítéséhez. Nézzük a legfontosabbakat.

### Entity

Olyan objektum, amelynek **identitása** van, és ez az identitás az élettartama során nem változik, akkor sem, ha az attribútumai igen. Két vevő akkor is két különböző vevő, ha ugyanaz a nevük, a megkülönböztetés tehát az azonosítójuk alapján történik.

### Value object

Olyan objektum, amelynek **nincs identitása**, kizárólag az értéke számít. Két value object akkor egyenlő, ha minden attribútumuk egyenlő. Ilyen például egy cím vagy egy pénzösszeg (érték és pénznem).

### Aggregate

Összetartozó entitások és value objectek csoportja, amelyet az adatmódosítások szempontjából **egy egységként** kezelünk. Minden aggregate-nek pontosan egy **aggregate root** eleme van: kívülről csak erre lehet hivatkozni, a belső elemek csak ezen keresztül érhetők el és módosíthatók. Az aggregate root felel azért, hogy az üzleti szabályok (invariánsok) az egész csoportra mindig teljesüljenek.

!!! example ""
    A játékboltban az `Order` (megrendelés) az aggregate root, az `OrderItem` (megrendelés tétel) pedig a része. Tételt tehát nem közvetlenül adunk hozzá, hanem a megrendelésen keresztül. Így a megrendelés maga tudja ellenőrizni, hogy például egy már kiszállított megrendeléshez nem lehet új tételt felvenni.

Az aggregate egyben a **konzisztencia határa** is.

### Repository

A DDD-ben a repository az aggregate-ek tárolásáért és visszakereséséért felel. A domain réteg számára úgy viselkedik, mint egy memóriabeli gyűjtemény, és elrejti, hogy az adat valójában hol és hogyan tárolódik (relációs adatbázis, NoSQL, külső szolgáltatás).


```csharp
class ProductRepository : IProductRepo
{
    List<Product> List() { ... }
    Product FindById(int Id) { ... }
    void Add(Product entity) { ... }
    void Delete(Product entity) { ... }
    void Update(Product entity) { ... }
}
```

A DDD szemlélethez azonban az áll közelebb, amikor a repository a domain nyelvén megfogalmazott műveleteket kínál:

```csharp
class ProductRepository : IProductRepo
{
    void AddProductToCategory( Product p, Category c ){...}
    void StopSellingProduct( Product p ){...}
}
```

A `StopSellingProduct` hívásból rögtön látszik, mi történik üzleti szempontból, míg egy `Update` hívásból ez nem derül ki.

A repository entitásonként vagy entitáscsoportonként készül (a DDD-ben ez a csoport az **aggregate**), nem táblánként, és a metódusai a domain nyelvén fogalmazódnak meg. Ez azért fontos, mivel így domain-specifikus nézetet kapunk az adatbázisról, szemben például a LINQ-ban megfogalmazott általános lekérdezésekkel. A repository interfésze a domain réteg része, a megvalósítása pedig az adatelérési rétegben van.

!!! note "Repository és Entity Framework"
    Az Entity Framework mellett nem érdemes külön repository réteget írni, mert az EF maga is ellátja ezt a szerepet: a `DbContext` és a `DbSet`-ek pont a Repository és a Unit of Work mintát valósítják meg. Ettől függetlenül néha célszerű lehet saját repository-t készíteni, ha azt is el szeretnénk rejteni, hogy az adatelérés EF-fel működik. Máshol a repository minta mindenképp jó választás.

## Miért fontos?

- **Az üzleti logika a kód középpontjába kerül.** A szabályok egy helyen, a domain modellben vannak, nem szóródnak szét a felhasználói felület, a szolgáltatások és az SQL lekérdezések között.
- **Karbantarthatóság.** A technológia (adatbázis, ORM, keretrendszer) lecserélhető anélkül, hogy a domain modellt át kellene írni, hiszen az nem függ tőlük.
- **A komplexitás kezelhető marad.** A bounded contextek és az aggregate-ek segítenek egy nagy rendszert kisebb, önállóan is érthető részekre bontani.
- **Tesztelhetőség.** A domain modell adatbázis és egyéb infrastruktúra nélkül, egyszerű unit tesztekkel is ellenőrizhető.

!!! warning "Mikor nem éri meg?"
    A DDD akkor hasznos igazán, ha a domain bonyolult, sok üzleti szabállyal. Egy egyszerű, főleg adatrögzítésből és megjelenítésből álló alkalmazásnál a plusz absztrakció inkább felesleges terhet jelent, ott nem érdemes használni.
