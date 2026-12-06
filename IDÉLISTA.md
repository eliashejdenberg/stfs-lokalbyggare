# Idélista – STFs lokalbyggare

Idéer som ännu inte är byggda. Lägg till nya längst ner.

## 1. Numrerade uppvärmningsplattformar – ✅ klar 2026-11-22
- Varje uppvärmningsplattform får ett nummer (U1, U2, U3 …) som syns i ritningen, i 3D och i utskriften.
- Numreringen sker automatiskt när plattformar läggs ut, men numret ska gå att ändra.
- *Numrera om* sorterar efter placering, till exempel vänster till höger och uppifrån och ned.

## 2. Träningspodielängd som går att dra ut åt sidorna – ✅ klar 2026-11-22
- Podielängden ska kunna dras ut i både längd och bredd, så att den blir en flexibel yta.
- Varje stång behöver 1,5 m × 3 m.
- Stängerna placeras automatiskt så att så många som möjligt får plats på ytan.
  - Programmet provar både liggande och stående stångplatser (1,5 × 3 m eller 3 × 1,5 m) och väljer det som ger flest stänger.
  - Om en blandning av riktningar ger fler platser kan den användas.
- Antalet stänger och lyftare visas på ytan och räknas i packlistan.
- Yta som blir över visas, så att man ser hur mycket som behövs för nästa stång.

## 3. Redigera rum med 1 cm noggrannhet – ✅ klar 2026-12-06
- I dag hoppar rummens hörn och väggar 25 cm åt gången. Det ska gå att flytta dem i steg om 1 cm.
- Exakta mått ska också kunna skrivas in.

## 4. Fristående väggar – ✅ klar 2026-12-06
- Väggar ska kunna läggas till som inte sitter ihop med andra väggar eller hör till ett rum, till exempel en mellanvägg eller en skärmvägg mitt i en hall.
- Väggen ska ha längd, tjocklek och vinkel och gå att flytta och rotera.

## 5. Höjd på väggar och väggsektioner – ✅ klar 2026-12-06
- Höjden ska kunna ställas in för en hel vägg eller för en del av en vägg, till exempel en lägre vägg under ett fönster eller en halvvägg.
- Höjden ska synas i 3D och i siktkontrollerna.

## 6. Vägghängda chinsräcken – ✅ klar 2026-12-06
- En ny symbol för chinsräcke som monteras på en vägg.
- Räcket fäster mot närmaste vägg när det placeras och visas i ritningen, i 3D och i packlistan.

## 7. Rumsgränser utan väggar – ✅ klar 2026-12-06
- Ett rum ska kunna delas upp i flera rum med gränser som inte är väggar, till exempel uppvärmning och träningsyta i samma hall.
- Gränsen ritas som en streckad linje och har ingen vägg i 3D.
- Varje del får eget namn, egen yta och egen rumstyp.

## 8. Dela in ett rum i mindre rum – ✅ klar 2026-12-06
- Ytterväggarna ritas som ett rum. Sedan delas det in i mindre rum genom att rita väggar inuti.
- Det yttre rummet räknar bara den fria yta som blir kvar. Ytan för de inre rummen och väggarna dras av.
- Ytan i m² stämmer då för varje rum utan att något räknas två gånger.

## 9. Färg på golv och väggar – ✅ klar 2026-12-06
- Golvfärgen ska kunna väljas per rum, till exempel grått betonggolv, trägolv eller blå matta.
- Väggfärgen ska kunna väljas per rum och helst per vägg eller väggsektion.
- Färgerna ska synas i ritningen, i utskriften och i 3D.

## 10. Nödutgångar, brandsläckare och liknande – ✅ klar 2026-12-06
- Objekt för brandsläckare, defibrilator, första hjälpen och liknande saker
- Nödutgångar ska kunnas placeras ut samt nödvägar till dessa
- Allt detta ska vara ett nytt läger

## 11. SM-kittets kollin som föremål i ritningen – ✅ klar 2026-12-06
- Alla kollin från SM-kittet ska finnas som föremål som kan läggas ut i ritningen, till exempel lådor, flightcases och pallar, med rätt mått.
- Syftet är att kunna planera var kollina och emballaget förvaras i lokalen under tävlingen.
- Om utrustningen i planen kräver att ett kolli beställs ska kollit dyka upp under fliken Kontroller. Kontrollen är inte godkänd förrän kollit har fått en förvaringsplats i ritningen.

## 12. Dörrar försvinner med väggen
- När en vägg eller ett rum tas bort ska dörrarna i väggen tas bort samtidigt.

## 13. Fönster
- Fönster ska kunna sättas i väggar, på samma sätt som dörrar.
- Bredd och höjd ska gå att justera, liksom höjden från golvet till fönstrets underkant.
- Fönstren ska synas i ritningen och i 3D.

## 14. Felsök rumsindelning
- Det är krångligt att dela in rum och att lägga till nya rum intill eller inuti befintliga rum.
- Gå igenom arbetsflödet, hitta det som krånglar och gör det enklare.

## 15. Domarraden med rätt avstånd direkt
- När domarraden placeras ska domarna redan stå med rätt avstånd, det vill säga 3 m från huvuddomaren till varje sidodomare.

## 16. Numrering och namn när ett rum skapas
- Varje nytt rum får automatiskt ett nummer, till exempel Rum 1, Rum 2 och så vidare.
- När rummet har ritats öppnas en ruta som frågar vad rummet ska heta. Numret står förifyllt, så det räcker att trycka Enter för att behålla det.

## 17. Flera våningar, loft, trappor och läktare
- En plan ska kunna ha flera våningsplan, till exempel entréplan, loft och övervåning, som ritas var för sig men visas tillsammans i 3D.
- Trappor och hissar kopplar ihop våningsplanen. Flöden och nödvägar ska kunna gå mellan våningar.
- Läktare i idrottshallar ska kunna ritas med lutning (stigning per rad) och med ingångar från ett annat våningsplan, till exempel från en övre korridor.
- Siktkontrollerna ska räkna med läktarens höjd och lutning.

## 18. Tre lägen: bygga lokal, möblera för träning, planera tävling
- Skilj på tre arbetslägen:
  1. **Bygga lokalen:** väggar, ytor, dörrar, fönster och fast installation.
  2. **Möblera för träning:** lokalens vardagsuppställning, till exempel plattformar, rack, maskiner och hyllor.
  3. **Planera en tävling:** utgå från en färdig, möblerad lokal.
- Det ska gå att öppna en färdig lokal och planera en tävling utifrån den.
- När en tävling planeras i en lokal:
  - Allt som redan står i lokalen är låst från början. Ett objekt måste låsas upp aktivt innan det går att flytta.
  - Lokalens objekt går aldrig att radera. I stället kan de markeras som *Förvaras utanför lokalen*.
- **Byggguide:** allt som flyttas från sin grundplacering, eller ställs utanför lokalen, tas med i byggguiden. Där står var varje objekt står från början och var det ska stå under tävlingen.
- **Återställningsplan:** en plan för hur allt ställs tillbaka till grundplaceringen efter tävlingen.
- **Tydliga lås:** alla låsfunktioner ska tydligt visa om något är låst eller inte, både i ritningen, i egenskaperna, i objektlistan och för lager.
