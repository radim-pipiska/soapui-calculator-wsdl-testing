# SoapUI: testování SOAP služby Calculator (WSDL, XML, XPath, řetězení kroků)

Učební projekt (říjen–listopad 2026): testování SOAP API v **SoapUI 5.10.0** na veřejné demo službě třetí strany `http://www.dneonline.com/calculator.asmx?WSDL`. Nejsem autor ani provozovatel služby. Specifikace chování neexistuje, proto jsou závěry označeny jako **pozorování**, ne jako potvrzené vady.

Repozitář obsahuje také dokumenty o integrační architektuře a negativním testování (mockování v Postmanu, hraniční hodnoty, fronty zpráv), viz níže.

## Integrační architektura a negativní testování

Dokumenty ve složce `docs/`, stav je uveden u každého.

- [Návrh odpovědí mocku platební služby](docs/mocking.md): mock v Postmanu, ověřeno během běhu v Runneru a sabotážemi (8. 11. 2026)
- [Testovací sada dat pro POST /payments a Calculator](docs/boundary-testing.md): ekvivalenční třídy a hranice, fiktivní specifikace, část hodnot z pozorování na Calculatoru
- [Tři typické problémy front a otázky na analytika](docs/messaging-risks.md): návrh bez reálného brokeru
- [Asynchronní testování a polling](docs/sync-vs-async.md): návrh, sabotáže zatím neprovedeny
- [REST, SOAP a messaging očima testera](docs/rest-soap-messaging.md): srovnání, část z AI, messaging z cvičení
- Případová studie o falešně zelených testech v Postmanu (překlep v názvu proměnné, hlídač nevyhodnocených proměnných) je v repozitáři [vacation-api-integration-testing](https://github.com/radim-pipiska/vacation-api-integration-testing/blob/main/docs/postman-silent-failure-unresolved-variable.md).

## Obsah repozitáře

- `soapui/Calculator-soapui-project.xml` export projektu SoapUI (bez hesel a tajných hodnot)
- `notes.md` pozorování, experimenty a doslovné hlášky
- `docs/ai-review.md` kontrola výstupů AI (tvrzení, ověření, verdikt)
- `postman/Payment_Service_Mock.postman_collection.json` kolekce Postman pro mock platební služby (adresa mock serveru není součástí)
- `docs/` dokumenty o integrační architektuře (viz výše)
- `prompts/` verze promptů pro AI a jejich výstupy
- `screenshots/` důkazy k experimentům

## Co projekt obsahuje

Projekt `Calculator` používá dvě rozhraní (`CalculatorSoap` = SOAP 1.1, `CalculatorSoap12` = SOAP 1.2) a TestSuite `Calculator` se třemi TestCase:

| TestCase | Obsah |
|---|---|
| `Add funkce` | `Add - request` (7 + 5 = 12), `Add - overflow` (2147483647 + 1, očekává se Fault), `Add - max valid` (2147483646 + 1 = 2147483647) |
| `Divide funkce` | `Divide - request` (2 / 2 = 1) a `Divide by Zero` (2 / 0, SOAP Fault) |
| `Chain` | `Add_Prvni` (200000 + 5), Property Transfer, `Add_Druhy` (výsledek + 7 = 200012) |

Použité aserce: SOAP Response, Schema Compliance, XPath Match (včetně funkce `contains()`), Valid HTTP Status Codes, SOAP Fault / Not SOAP Fault.

## Hlavní zjištění (pozorování)

1. XPath `//AddResult` bez deklarace namespace nenajde nic, i když element v odpovědi je. Je nutné deklarovat `http://tempuri.org/`.
2. Request s chybným namespace (`tempura`) vrátil `AddResult` = `0` bez Faultu. Aserce SOAP Response a Schema Compliance zůstaly zelené, chybu zachytila až aserce na hodnotu (rozhraní SOAP 1.1).
3. Dělení nulou (2 / 0, také 0 / 0): HTTP 500, Fault `soap:Server` s `System.OverflowException` a cestou k souboru na serveru. Specifikace chybí, proto jde o pozorování.
4. 2147483646 + 1 vrátí 2147483647, 2147483647 + 1 vrátí Fault s `OverflowException`.
5. 7 / 2 vrátí 4 (ne 3): služba nedělí celá čísla s oříznutím. Mechanismus neznám.
6. Property Transfer: s volbou *Set null on missing source* hlásí přenos OK a pošle prázdný `intA`, server vrátí Fault. Bez ní přenos selže hned (`Missing match for Source XPath`). Přenesená hodnota zůstává v requestu i po běhu.
7. Wildcard v XPath Match fungoval na uzlu `faultcode` (`soap:*`), ale ne na vícerádkovém uzlu `faultstring` a ne na výsledku funkce (`normalize-space(...)`). Příčinu u `faultstring` zatím neznám, aserce je řešena funkcí `contains()`.
8. Chyba klienta (prázdný `intB`, SOAP 1.1) vrací také HTTP 500 a Fault, ale `soap:Client`. Aserce na status a SOAP Fault ji od chyby serveru neodliší, odliší ji `faultcode` a `faultstring`.

## Pracovní postup

- Očekávané hodnoty počítám ze vstupů, ne z odpovědi služby.
- U každé aserce nejdřív ověřím zelený stav, pak provedu sabotáž (změna hodnoty, namespace nebo vstupu) a zapíšu doslovnou hlášku.
- Výstupy AI ověřuji spuštěním, viz `docs/ai-review.md`.
- V TestCase `Chain` je `intA` v exportu záměrně `-1` (sentinel). Vypnutý přenos pak test shodí (`expecting [200012], actual was [6]`). Běh s povoleným přenosem hodnotu přepíše, proto ji před exportem vracím na `-1`.

## Jak spustit

1. SoapUI 5.10.0: *File → Import Project* a vyber `soapui/Calculator-soapui-project.xml`.
2. TestSuite `Calculator`: pravý klik → *Run*.
3. Služba je třetí strany a může se změnit nebo být nedostupná. Výsledky pak nemusí odpovídat.

## Stav

Uzavřeno k 20. 12. 2026. Poslední ověřený zelený běh: Calculator 31. 10. 2026, Payment Service Mock 8. 11. 2026. Otevřené body jsou na konci `notes.md`.

## Licence

MIT, viz soubor `LICENSE`. Licence se nevztahuje na kopii WSDL služby třetí strany, kterou SoapUI ukládá do projektu.
