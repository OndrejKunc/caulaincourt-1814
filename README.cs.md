# Co hlásil Caulaincourt Napoleonovi 25. února 1814

**Châtillon-sur-Seine, č. 131, Archives nationales, AF/IV/1676, 4/III, ff. 890–892. Čtvrté pracovní čtení z 11. prosince 2026.**

Z šifry vychází zpráva o tom, jak Caulaincourt zjišťoval pohyb spojeneckých vojsk. Delší pasáž spojuje cestu člověka z města do Langres s časem jeho příjezdu a odjezdu. O něco dál lze číst o pluku kyrysníků mířícím z Langres na Chaumont. **Přesné znění celého dopisu zůstává otevřené.** Nezjistil jsem zde nové podmínky míru.

[Rekonstrukce ve francouzštině a češtině](READING.md) · [Třetí průchod a důkazy](ROUND3.md) · [Srovnání s opavským telegramem](COMPARISON.md) · [Druhý průchod](PROOF.md) · [Všech 49 řádků](lines.md) · [Doklady a zkoušky](EVIDENCE.md) · [Původní zadání](BRIEF.md)

## Co se změnilo

[Čtvrtý průchod](WITNESS.md) odvozuje ze dvou jiných dopisů bez dosazování slov z č. 131 celé úseky *dit n’avoir rien ouï*, *–stillon* a za konkrétních předpokladů i *régiment*. Nově lze u 237 číst *a*. Hodinu ani následující sloveso tím nezískáme. Další zkouška páru *interroger* a *intendant* ukazuje, jak moc záleží na rozdílu 943/963. Anglické shrnutí je na [úvodní stránce](README.md).

Nejpevnější oprava je *quelques jours* u pěchoty. Více opory má také *ils paraissent croire* a *prendre* ve větě o možném zastavení armády. Další zkoušky podporují čtení *intendant*. Vesoul, transporty i doplnění *position* zůstávají hypotézami. Údaj o večerní hodině jsem oslabil.

Z dřívějších zkoušek zůstávají podstatné zejména dvě hodnoty pro R (621 a 449) a čtyři doklady pro *de la* (366). Dvojice *équipages* a *pièces* závisí na volbě 607 místo 667. Pro 1067 jako *artillerie* nemáme přímý doklad.

## Příklady ověřitelných pasáží

| Pořadí v šifře | Co vychází | Proč stojí za pozornost |
|---|---|---|
| 151–186 | Un particulier de cette ville que j’avais [envoyé] à Langres, où il arriva hier à midi et d’où il est reparti ce matin, rapporte… | Stejná trojice pro „hier à“ je u druhého časového údaje a v dopise se zachovaným rozluštěním. Význam slovesa envoyé vyplývá z věty. |
| 246–269 | Un régiment de cuirassier[s] se portant de Langres sur Chaumont | Začátek i konec místního jména Chaumont se vrací. Slabiky slova cuirassier lze ověřovat v dalších slovech. Koncové množné číslo není samostatně doloženo. |
| 291–306 a 395–399 | Que l’on construit des redoutes autour de la ville … charrettes | Vedle propojených slov v šifře nyní kontrolujeme R, T a DE LA také v č. 170 a 171. |

Slova v hranatých závorkách doplňuje editor. Reformuluji pravopis, interpunkci a některé koncovky. Text nelze citovat jako ověřený přepis rukopisu.

## Kolik se podařilo přečíst

Veřejný projekt [Cyphersolver](https://cyphersolver.com/caulaincourt1814.html) získal 132 pozic označených automatickým pravidlem, ale žádnou souvislou větu. Jeho výchozí výsledek se podařilo reprodukovat. Následující rozdělení používá jiné kritérium. Hodnotí návrhy při čtení konkrétního dopisu, včetně kontextu, a neměří úspěšnost klíče.

| Stav | Počet pozic |
|---|---:|
| A · preferovaná čtení v daném kontextu | 296 |
| B · pravděpodobné návrhy | 89 |
| C · slabé hypotézy | 30 |
| Možné předěly | 21 |
| Mezery včetně šesti koncových skupin | 29 |
| **Celkem** | **465** |

Oproti druhé verzi má devět z 38 mezer nový návrh. Dva mají stupeň B a sedm má C. Zbývá 23 mezer v textu a šest značek na konci. Z 385 pozic A nebo B odpovídá 363 jednoznačnému číslu konsenzu bez odchylky. Jedna pozice může zastupovat písmeno i celé slovo. Některé návrhy stojí na téže hypotéze, takže jejich počty nelze převádět na procenta jistoty. Fotografii rukopisu ani úplný dobový klíč jsem neměl.

## Rozložení důkazů

- [positions.tsv](positions.tsv) ukazuje každou pozici, řádek, kandidátní čísla, zvolenou variantu, čtení, hodnocení a původní výsledek. Prázdná volba ponechává nerozhodnuté číslo.
- [concordance.tsv](concordance.tsv) seskupuje návrhy podle čísel. Odhalí i neslučitelná užití. [units.txt](units.txt) je lidsky editovatelná hypotéza po jednotlivých skupinách.
- [inputs](inputs) obsahuje převzaté prameny. Jejich původ, verzi a omezení uvádí [EVIDENCE.md](EVIDENCE.md). [verification.txt](verification.txt) zaznamenává výsledky kontrol.
- Kontroly lze zopakovat bez připojení v Pythonu 3.10 nebo novějším, bez dodatečných balíčků. Spusť v této složce následující příkazy.

```sh
python3 check.py
python3 lexical.py
python3 audit.py
python3 parallels.py
python3 witness.py
python3 verify.py
```

První program kontroluje oba přepisy, porovnává řetězce mezi dokumenty, provádí permutační test a obnoví tabulky. Druhý vyřeší šest propojených slov nad uloženými výběry ze slovníků. Třetí prověřuje navržená zarovnání v kontrolních dopisech, dvojici slov i závěr šifry. Čtvrtý ověřuje nové výklady a při zadání cesty k opavským datům porovná oba projekty. Pátý testuje vybrané části se slovníky i bez nich. Poslední spouští všechny kontroly a srovná výstup s uloženým protokolem. Samotné programy neodvozují celou francouzskou rekonstrukci. Je to výsledek společného čtení francouzštiny, opakování a dobových paralel.
