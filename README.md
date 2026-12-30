# STFs lokalbyggare

Ett verktyg för att planera tävlings- och träningslokaler. Allt finns i en enda fil: `stfs-lokalbyggare.html`. Filen hette tidigare `tavlingsplanerare.html`. Sparade planer går att öppna som förut.

## Öppna på webben
När GitHub Pages är påslaget öppnas verktyget direkt på https://eliashejdenberg.github.io/stfs-lokalbyggare/. Där finns alltid den senaste versionen. Planerna sparas som filer på din egen dator, inte på webben.

## Kom igång
1. Öppna `stfs-lokalbyggare.html` i Chrome eller Edge. Inget behöver installeras.
2. En exempelplan visas första gången. Välj **Arkiv → Ny tom fil** för att börja om från början.
3. Spara med **Ctrl+S**. Planen sparas som en `.tavlingsplan.json`-fil.

## Arbetsgång
1. **Bakgrundsritning (valfritt):** Välj Arkiv → Importera bakgrundsritning (PNG, JPG eller PDF). Klicka sedan på två punkter med känt avstånd och skriv in det verkliga måttet i cm.
2. **Rum:** Använd verktyget *Rum*. Klicka hörn eller skriv längd och sväng i panelen till höger. Du kan också skriva en längd med tangentbordet och trycka Enter. *Rektangel* ritar ett rum genom att dra.
3. **Dörrar:** Använd verktyget *Dörr* och klicka på en vägg. I panelen anger du om dörren är låsbar, om den är nödutgång och vem som har nyckeln.
4. **Utrustning och roller:** Dra symboler från biblioteket till vänster, eller klicka på en symbol och sedan i ritningen.
   - Innan du klickar kan du rotera symbolen genom att hålla in **höger musknapp och dra** (15° åt gången, Alt = fritt). **R** vrider 15°.
   - När symbolen är placerad blir pekaren fri igen. Håll in **Shift** när du klickar om du vill placera flera likadana.
5. **Ytor, flöden och ackrediteringszoner:** Rita dem med respektive verktyg. Flödestyper ändrar och lägger du till under fliken *Lager*.
6. **Kameror och skärmar:** Dra konens spets för att ändra riktning och räckvidd, och kanterna för att ändra vinkeln. Brännvidd, sensor och skärmstorlek ställer du in i panelen.
7. **Kontroll:** Flikarna *Checklista* och *Packlista* uppdateras automatiskt. Varningar om säkerhetszoner (50 cm) visas längst ner i statusfältet.
8. **Export:** Klicka på Exportera. Där väljer du A4 eller A3, skala och lager, och om lagren ska ligga tillsammans, ett per sida eller i sparade kombinationer. Du kan exportera som PDF, PNG eller SVG.
   För exakt skala i PDF: välj *Spara som PDF*, sätt marginaler till *Inga* och skala till *100 %*.

## Fler verktyg
- **Bygga till rum:** väggverktyget snäpper fast mot befintliga väggar. Börja och sluta på en befintlig vägg och tryck Enter. Det nya rummet följer då de befintliga väggarna, även runt hörn och via flera rum.
- **Uppbyggnadsplanen** visar mått från varje objekt i steget till närmaste vägg eller objekt, både i ritningen och i utskriften.
- **Export:** *Kollin att beställa (sida)* finns under Innehåll. När varje lager eller kombination får en egen sida kan du välja *Sista sidan: alla lager tillsammans*.
- **Tävlingsflakets säkerhetszon** (1 m) visas som streckad ram, precis som för uppvärmningsplattformarna.
- **Ordning (vad som ligger överst):**
  - Podier, mattor och plattformar (även podielängder) ritas alltid under det som står på dem. Ställ, stänger, stolar med mera syns alltså även om plattformen placeras efteråt. I 3D står sakerna på plattformen.
  - Du ändrar ordningen med högerklick eller i egenskaperna: *Lägg överst* (Ctrl+Shift+↑), *Flytta upp ett steg* (Ctrl+↑), *Flytta ned ett steg* (Ctrl+↓) och *Lägg underst* (Ctrl+Shift+↓). Det fungerar även mellan olika lager.
- **Zoom och scrollning:**
  - Mushjulet zoomar mjukt i små steg (cirka 8 % per hack). Knapparna + och − och tangenterna + och − zoomar 15 % åt gången.
  - På en pekplatta flyttar två fingrar upp, ned eller i sidled ritningen. Nyp med två fingrar för att zooma. Ctrl + scroll zoomar alltid.
  - Under *Arkiv → Inställningar → Scrollning* väljer du om scrollning ska avgöras automatiskt, alltid zooma eller alltid panorera. Valet sparas i webbläsaren på datorn du använder.
- **Panorera:** håll in högerknappen och dra. Ett vanligt högerklick öppnar snabbmenyn. Mittenknappen, mellanslag + dra och verktyget Panorera (H) fungerar också.
- **Högerklick** öppnar en snabbmeny med bland annat rotera, gruppera, lås, uppbyggnadssteg och etikett med pil.
- **Hjälplinjer** (rosa streckade linjer) visas när det du drar linjerar med ett annat objekt eller hörn. Håll in Alt för att stänga av dem.
- **Rotera flera objekt:** markera dem och dra i den lila ringen, tryck R, eller använd knapparna under Egenskaper. Hela markeringen roterar runt sin mitt.
- **Pil-etikett (L):** klicka först på det som ska pekas ut och sedan där texten ska stå. Pilen följer med när objektet flyttas.
- **Objekt:** fliken listar allt i planen och går att söka i (namn, typ, tagg, ansvarig).
- **Uppbyggnad:** fliken har steg med tid, ansvarig och innehåll. Välj ett steg för att se hur hallen ser ut när det är klart. Planen kan skrivas ut som en sida per steg plus en lista att bocka av.
- **Kontroller:** fliken kontrollerar sikt från domare, jury och kameror till plattformen, domarnas avstånd, att klockan syns och publikens sikt (C-värde och storbildsskärm).
  - Höjder ställer du in per objekt. Läktarens stigning ställer du in på stolsblocken.
  - Gränserna är exempelvärden. Ställ in dem efter gällande regelverk.
- **3D:** knappen i toppfältet öppnar en 3D-vy. Där kan du se ut från en kameras, en domares eller en publikplats position. Första gången behövs internet, eftersom three.js hämtas från cdnjs.
- **Jämför:** knappen i toppfältet visar skillnaden mellan två planer, till exempel lördag/söndag eller din plan och en kollegas importerade plan.
  - Grönt = nytt, rött = borttaget, orange = flyttat, blått = ändrade egenskaper.

## STF:s tävlingsbestämmelser (kap. 3)
Fliken **Kontroller** innehåller STF:s regler för tävlingsområdet. **ska** är krav (✕) och **bör** är rekommendation (!). Måtten ändrar du under *Ändra*, och *Återställ STF-reglerna* tar tillbaka standardvärdena.
- **Tävlingsflak och uppvärmning (§3.4.1):** flaket är 4 × 4 m och uppvärmningsplatserna 3 m breda och 2,5–3 m långa.
- **Fri yta (§3.1.1.2):** minst 1 m fritt från föremål runt flaket.
- **Podie (§3.1.1.3):** minst 7 × 7 m (rekommenderat 10 × 10), högst 1 m högt och med trappa.
- **Bommar (§3.1.1.3):** den främre minst 2,5 m från flaket och den bakre minst 2 m. Bommarna är 5 m långa och högst 20 × 20 cm.
- **Domare (§3.1.1.9):** 4 m från flakets främre kant, på samma linje och 3–4 m från varandra.
- **Jury (§3.1.1.8):** högst 10 m från flakets mitt, mellan huvuddomaren och sidodomaren på den sida där lyftaren går upp.
- **Sekretariat (§3.1.1.10):** samma sida som lyftaren går upp, alltså samma sida som trappan.
- **Klovare (§3.1.1.6, §3.1.1.11):** stolar vid flaket, och inga klovare på podiet under lyftet.
- **Magnesia (§3.1.1.4):** nära flaket.
- **Tävlingsklockan (§3.4.5.4):** syns i uppvärmningen, för publiken eller sekretariatet, och från flaket.
- **Skärmar vid SM (§3.5.10):** försöksskärm vid tävlingsområdet, resultatskärm i uppvärmningen och resultatskärm för publiken.
- **Högtalare (§3.5.4):** högtalare i uppvärmningen.

**Lyftarens sida**, som juryn och sekretariatet kontrolleras mot, avgörs i den här ordningen:
1. Symbolen *Lyftarens ingång* (under Plattformar).
2. Flödespilen för atleter som slutar vid flaket.
3. Trappan.

Under Kontroller kan du låsa vilken av metoderna som ska användas.

**Domarkontroller** (under Teknik) placeras en vid varje domare och en vid juryn. För varje kontroll väljer du lösning: surfplatta, mobil, Raspberry Pi, färdig kontroll eller övrigt. Reglerna kontrollerar att varje domare har en kontroll inom 1,5 m och att juryn har en kontrollpanel (§3.4.4.2).

**Storlek:** podie, plattformar, bord, bänkar, avskärmningar, fotoväggar, bommar, trappor, TV-skärmar och stolsblock ändrar du genom att dra i handtagen på kanter och hörn. Motsatt sida står kvar.
- *Alt* ändrar storleken lika mycket åt båda håll.
- *Shift* behåller proportionerna.

Podiet har snabbval för storlek och knappen *Placera bommarna enligt §3.1.1.3*.

Vad varje skärm visar ställer du in i TV-skärmens egenskaper: *Visar* och *Visar tävlingsklockan*. Checklistan innehåller också sjukvård (första hjälpen, hjärtstartare, HLR) och material (desinfektion, städmaterial, domarsystem, viktändringskort med mera).

## Kollin att beställa
- **Kopiera beställning** ger bara kollinumren, till exempel "1, 2, 3, 4, 8". **Med detaljer** ger mått, vikter och yta.
- **Lokalen har:** fäll ut ett kolli och bocka i det lokalen redan har (till exempel skivstänger), eller klicka *Lokalen har allt i kollit*. Kollin som då inte behövs skickas inte.
Under **Packlista → Kollin att beställa** jämförs planen mot STF:s packlista med fasta kollin.
- **Kollin som behövs:** de kollin som täcker behovet i planen, med total vikt, volym och **golvyta för att förvara emballaget** under tävlingen (plus valfri gångmarginal).
- **Kopiera beställning / Kopiera ej använt:** listan kopieras till urklipp. Där står beställningen, eventuell brist, det som ordnas utöver kollina, kollin som inte behövs och överskott i kollin som skickas.
- **Utrustning i planen utanför packlistan:** markera *Lokalen har* eller *Ordnas* per typ, till exempel stolar och bord.
- **Redigera kollilista:** ändra kollin, innehåll, mått och vikter direkt i programmet. Du kan också importera en ny Excel- eller CSV-fil i samma format som packlistan, eller exportera listan.
  - *Alltid med* och *Aldrig med* styr enskilda kollin.
- **Behov & koppling:** bestäm hur behovet av varje artikel räknas fram ur planen, till exempel antal objekt, viktskivor, yta, omkrets, längd, fast antal eller manuellt.
  - *Extra* läggs alltid till.
  - *Lokalen har* dras av.

Nya symboler som hör till packlistan finns under **Dekor & marknadsföring**: backdrop (blå/mörk), rollup, beachflagga, draperi och eventmatta (blå/navy). Podiet har ett val för scenkanter.

## Numrerade uppvärmningsplattformar
- Nya uppvärmningsplattformar numreras automatiskt U1, U2, U3 … med första lediga nummer. Det gäller också när du placerar mallen *Uppvärmningsstation* eller kopierar en plattform.
- Numret syns stort på plattformen i ritningen, i utskriften och i 3D.
- Numret ändrar du under *Nummer* i egenskaperna.
- **Numrera om alla** (i plattformens egenskaper) numrerar alla uppvärmningsplattformar efter var de står: rad för rad uppifrån och ned, och vänster till höger i varje rad.

## Träningshall
Symbolerna finns under **Träningshall** i biblioteket.
- **Podielängd:** en flexibel yta som startar på 2 × 3 m. Dra i kanter och hörn för att göra den längre eller bredare.
  - Varje stång behöver 1,5 × 3 m. Stängerna placeras automatiskt så att så många som möjligt får plats. Programmet provar stångplatserna på längden, på tvären och en blandning av båda.
  - Varje stångplats har en träskiva i mitten, precis som de fristående plattformarna.
  - Antalet lyftare och den yta som blir över (grå) står på podiet.
  - I egenskaperna ser du hur mycket längre eller bredare ytan måste vara för att rymma en stång till.
- **Utrustning:** squatrack, powerrack, styrkelyft-comborack (bänk mellan ställningarna), viktträd (54,5 × 57 cm, 133 cm högt, max 350 kg), rigg (dra ut), fristående bänk, maskin (eget namn och mått), GHD, kettlebells och hantlar (dra ut), pinnar.
- **Soffa:** dra ut för fler platser (60 cm per plats).
- Allt räknas i packlistan under *Träningshall*, även antalet lyftplatser och sittplatser.
- Skivstängerna i ställ, rack och podielängder har samma 3D-modell som den vanliga skivstången.
- Mallen **Uppvärmningsstation** har viktställ och magnesium på varsin sida om plattformen och två stolar bakom den.

## Ytor och zoner
Rum och ytor är nu samma sak: **Ytor**. Det som tidigare var ytor (publik, atletzon, coachyta) och ackrediteringszonerna är nu **Zoner** med behörighet.
- **Yta (verktyget Yta):** en yta kan ha väggar (omklädning, förråd, träningshall) eller bara en streckad gräns (kafeteria, försäljning, sponsor, kamera, VIP, ackreditering, sekretariat, media). Välj typ och slå på eller av *Med väggar* innan du ritar. Det går att ändra efteråt med *Utan väggar (bara gräns)* i egenskaperna.
- **Zon (verktyget Zon eller biblioteket *Zoner*):** en zon har ett nummer, ett namn och en färg och taggas med vilka grupper som får vara där. Taggarna syns under zonens märke i ritningen. Ändra dem under *Vilka får vara här* i zonens egenskaper eller i behörighetsmatrisen under fliken *Zoner*. Klicka för att växla mellan tillträde, delvis och ej tillträde.
- **Behörighetskontroll:** *Kontroller* varnar när en person, en publikplats eller ett flöde ligger i en zon där gruppen inte har tillträde. *Delvis* ger en lägre varning.
- **Gamla planer** konverteras automatiskt när de öppnas: Publik → zon P, Atletzon → zon 2, Coachyta → en ny zon *Coachyta*, funktionsytor (kafeteria, sekretariat m.fl.) → ytor utan väggar och Mediazon → ytan *Media / Press*. Dopingeskortens flöde räknas som atlet.

## Stångförvaring och boxar
Under *Lyftutrustning* i biblioteket finns:
- **Stångförvaring vertikal:** trälåda 55 × 55 cm, 20,8 cm hög, för 8 stänger stående (Eleiko Vertical Bar Storage). Antalet stänger väljs i egenskaperna.
- **Stånghållare på vägg:** ett par hållare med 100 cm mellanrum, för 6 stänger liggande (Strength Shop Gun Rack). Varje hållare är 78 cm hög, 6 cm bred och 11 cm djup. Mellanrummet går att ändra. Den fäster på närmaste vägg, och ritningen visar 220 cm väggyta för stängerna. Höjd till underkant och antal stänger väljs i egenskaperna.
- **Jerkboxar** (90 cm höga) och **pullboxar** (36 cm höga) i par. Varje box är 105 × 55 cm (Eleiko). Avståndet mellan boxarna väljs i egenskaperna, och från början är det 105 cm.

## Konditionsutrustning och hyllor
Under *Träningshall* i biblioteket finns:
- roddmaskin (RowErg), med en switch i egenskaperna: liggande (244 × 61 cm, 36 cm hög, streckad ram för rekommenderat golvutrymme 274 × 122 cm) till vänster, stående (64 × 84 cm, 244 cm hög) till höger
- SkiErg med golvstativ (61 × 132 cm, 216 cm hög)
- BikeErg (122 × 61 cm, 110 cm hög), Echo bike (140 × 75 cm, 133 cm hög) och Assault bike
- löpband (storleken går att ändra)
- plyolåda (75 × 50 × 60 cm), med tre lägen i egenskaperna beroende på vilken sida som är upp: 50, 60 eller 75 cm hög
- vägghylla, som fäster på närmaste vägg; höjden på den nedersta hyllan och antalet hyllplan ställs in i egenskaperna

Alla syns i 3D och räknas i packlistan.

## Rum och väggar
- **Namn och nummer:** varje ny yta får ett nummer (Rum 1, Rum 2 … eller till exempel Omklädning 3), och en ruta frågar vad den ska heta. Tryck Enter för att behålla förslaget.
- **Fönster:** verktyget *Fönster* sätter in ett fönster i den vägg du klickar på. Bredd, höjd och höjd från golvet ställs in i egenskaperna. Fönstret syns i ritningen och i 3D.
- **Ta bort väggar:** när en yta eller vägg tas bort försvinner också dess dörrar och fönster.
- **1 cm noggrannhet:** hörn och väggar snäpper till hela centimeter när du drar dem. Steget ändras under *Inställningar → Rum och väggar snäpper till*. Piltangenterna flyttar markerade rum och väggar 1 cm (Shift 10 cm). Medan du drar ett hörn visas dess X, Y och längden på väggarna intill.
- **Exakta mått:** skriv X, Y och vägglängd i hörntabellen under rummets egenskaper. Hörnens bokstäver syns i ritningen när rummet är markerat.
- **Fristående vägg (W):** verktyget *Vägg* ritar en vägg som inte hör till något rum, till exempel en mellanvägg eller skärmvägg. Den har namn, tjocklek, höjd, färg, längd och vinkel. *R* vrider den 15°. Dörrar kan sättas i den och den räknas i packlistan.
- **Väggsektioner:** under *Väggsektioner* i rummets egenskaper har varje vägg (A–B, B–C …) egen typ, höjd och färg. ✂ delar en vägg i två sektioner, till exempel för en halvvägg under ett fönster. ↺ återställer till rummets standard. Låga väggar (under 2 m) ritas ljusare.
- **Vägghöjd:** gäller i 3D och i siktkontrollerna. Man ser över en låg vägg om ögat eller siktlinjen är högre än väggen.
- **Gräns utan vägg:** sätt en väggsektion till *Gräns* eller slå på *Bara gräns, inga väggar* för hela rummet. Gränsen ritas streckad och har ingen vägg i 3D.
- **Dela yta:** verktyget *Dela yta* (eller *Dela ytan…* i egenskaperna) delar ett rum med en linje från vägg till vägg. Välj om den nya gränsen ska vara en vägg eller bara en gräns. Delarna får eget namn, egen yta och egen rumstyp.
- **Rum i rum:** ett rum som ritas inuti ett annat dras av från det yttre rummets yta, liksom fristående väggar. Det yttre rummet visar *fri yta*, och egenskaperna visar total yta och vad som har dragits av.
- **Färger:** välj golvfärg (bland annat betong, trägolv och blå matta) och väggfärg per rum, och väggfärg per väggsektion. Färgerna syns i ritningen, i utskriften och i 3D.
- **Chinsräcke:** finns under Träningshall i biblioteket. Det fäster mot närmaste vägg när det placeras eller flyttas (håll Alt för att lossa det) och följer med när väggen flyttas. Monteringshöjden ställs in i egenskaperna.

## Säkerhet & utrymning
- Lagret **Säkerhet & utrymning** innehåller brandsläckare, brandpost, hjärtstartare, första hjälpen, nödutgångsskylt och återsamlingsplats. Brandposten och nödutgångsskylten fäster mot närmaste vägg.
- **Nödutgång** (i biblioteket) sätter in en dörr som är markerad som nödutgång. Den får en grön skylt när lagret visas.
- **Nödväg** (i biblioteket) ritar en grön streckad pil. Låt den sluta vid en nödutgång.
- Kontrollen **Nödutgångar, nödvägar och säkerhetsutrustning** under Kontroller visar:
  - ✕ om ingen nödutgång finns, eller om en nödväg inte slutar vid en nödutgång.
  - ! om brandsläckare, hjärtstartare, första hjälpen eller nödvägar saknas, eller om ett rum ligger mer än 25 m från närmaste brandsläckare.
- Exportkombinationen *Säkerhet & utrymning* skriver ut rum, dörrar och det nya lagret.

## Förvaring av kollin
- **Hylla:** under *Förvaring & kollin* i biblioteket finns en fristående hylla (76,5 × 39 cm, 146,5 cm hög). Bredd och djup ändras i egenskaperna eller med handtagen, höjden under *Höjd & uppbyggnad* och antalet hyllplan i hyllans egenskaper. Den syns i 3D och räknas i packlistan.
- Lagret **Förvaring & kollin** innehåller SM-kittets kollin som lådor i ritningen. Välj kollinummer i egenskaperna. Måtten hämtas då från kollilistan.
- Kontrollen **Kollin som beställs har en förvaringsplats** listar varje kolli som planen kräver. Den är inte godkänd förrän varje sådant kolli ligger utlagt i ritningen. Kollin som ligger utlagda men inte behövs markeras med !.
- **Lägg ut saknade kollin** (under Kontroller eller under Packlista → Kollin att beställa) lägger ut alla saknade kollin i rum som heter eller är av typen Förråd. Saknas förråd hamnar de till höger om lokalen. Dra dem sedan dit de ska stå.

## Kablar mellan objekt
1. Välj **Kabel** under *Teknik, el & nätverk* i biblioteket.
2. En meny öppnas. Välj kabeltyp: Ethernet, El, HDMI, USB, Ljud eller Övriga. Fler typer skapas under *Lager → El & kablar*.
3. Klicka på de två objekt som ska kopplas ihop. Objektet under musen ringas in, och en streckad linje visar vart kabeln går.
4. Kabeln läggs i vinkel längs golvet. Dra i kabelns punkter och mittpunkter för att flytta den. Alt-klicka på en punkt för att ta bort den. Kabeln sitter fast i objekten och följer med när de flyttas.
5. Längden avrundas uppåt till hela meter och får 3 m buffert. Den står vid kabeln i ritningen och i egenskaperna. Packlistan räknar kablarna per typ och längd.

OWLCMS-fliken lägger inte in kablar automatiskt. Den visar vilka kopplingar som behövs och bockar av dem som är ritade.

## Ny plan från en befintlig
- **Kopia:** allt följer med.
- **Bara byggnaden:** ytor, väggar (även fristående), dörrar och fönster.
- **Allt fastmonterat:** byggnaden plus fast utrustning, som riggar, träningsplattformar, rack, maskiner, väggfästa chinsräcken, brandposter, brandsläckare, hjärtstartare och eluttag. Slå på eller av *Fastmonterad* i ett objekts egenskaper för att ändra vad som räknas.

## Kablar i underlager
Under *El & kablar* i fliken **Lager** finns underlager för olika kabeltyper: **Ethernet**, **El**, **HDMI** och **Övriga**.
- Välj kabeltyp när du drar en kabel (verktyget *Kabel*), eller ändra typen i kabelns egenskaper.
- Varje underlager kan visas eller döljas för sig. Under *El* ligger också eluttagen.
- Du ändrar färg och namn direkt i listan. Knappen ━/┅ växlar mellan heldragen och streckad linje.
- **+ Nytt underlager** skapar en egen typ, till exempel *Ljud* eller *Fiber*. Tar du bort ett underlager flyttas dess kablar till *Övriga*.
- Packlistan räknar kabellängd per typ, och utskriftens teckenförklaring visar varje typ som används.

## OWLCMS och nätverk
Fliken **OWLCMS** utgår från OWLCMS upplägg (Equipment Setup) och visar vad som finns och vad som saknas: router, sekreterarens dator (kör servern, kabel), speakerns dator (kabel), tidtagarens och marshalens dator (wifi), skrivare, klocka/beslutsskärm mot lyftaren, domarkontroller, ner-signal, resultattavla, försökstavla, resultatskärm i uppvärmningen och en Mini PC per skärm.
- **Placera det som saknas** lägger ut det som fattas vid sekretariatet och en Mini PC vid varje skärm. Flytta sedan sakerna dit de ska.
- **Kopplingar räknas fram automatiskt:**
  - Skärmar kopplas till närmaste Mini PC.
  - Domarkontroller kopplas till närmaste dator (gärna en *Domar-PC* vid domarna).
  - Ner-signalen kopplas till datorn vid beslutsskärmen.
  - Datorer kopplas till routern med kabel eller wifi.
- **Kabeltyp efter längd:**
  - Video: USB-C/HDMI upp till 2 m, HDMI upp till 5 m, aktiv HDMI upp till 15 m, fiber-HDMI upp till 50 m.
  - USB: vanlig upp till 3 m, aktiv förlängning upp till 20 m, därefter trådlöst.
  - Nätverk: Cat6 upp till 90 m.
  - Varningar visas när en sträcka blir för lång.
- **Lagret *OWLCMS & nätverk*** ritar kablarna i färg med typ och längd: blå nätverk, orange HDMI, lila USB, grön ljud och grå streckad wifi.
- **Export → OWLCMS-ritning:** en ritning med kopplingarna, en lista över kopplingar och kablar att ta med, och en IP- och skärmplan. IP-planen föreslår vilken skärm i OWLCMS varje Mini PC ska visa (Scoreboard, Attempt Board, Athlete-facing Decision/Timer med flera).
- På TV-skärmar kan du välja *Visar → Klocka/beslut mot lyftaren*. Högtalare kan sättas till *Ner-signal*.

## 3D-personer
Rollerna visas som figurer i 3D:
- **Domare och jury:** kostym, och en färgad ring på golvet visar rollen.
- **Tränare:** overall.
- **Lyftare:** trikå.
- **Publik:** t-shirt.
- **Övriga funktionärer:** pikétröja.

Det finns nya roller för **Lyftare** och **Publik**. Kön (dam/herr) och klädfärg väljer du i rollens egenskaper. Knappen **Publik** i 3D-vyn fyller läktarna med åskådare.

## Samarbete via fil
- **Dela:** Spara filen och skicka den. Mottagaren öppnar den med Arkiv → Öppna fil.
- **Slå ihop:** *Arkiv → Importera planer från annan fil* lägger till en kollegas planer som nya flikar.
- **Kommentarer:** Kommentarer sparas i filen tillsammans med ditt namn. Namnet ställer du in under Arkiv → Inställningar.
- **Autosparning:** Webbläsaren autosparar också planen, men det skyddar inte mot att webbläsardata rensas. Spara därför alltid till fil.

Kortkommandon finns under **Arkiv → Kortkommandon & hjälp**.

# Lokalmöbleraren (separat version)

`lokalmobleraren.html` är en egen version av lokalbyggaren som möblerar en träningslokal automatiskt efter mål. `stfs-lokalbyggare.html` är oförändrad. Versionerna autosparar var för sig, men planfilerna går att öppna i båda.

1. **Lokal:** skapa en tom lokal med *Ny tom lokal…*, eller öppna en plan. *Tom kopia av den här* plockar undan utrustningen till listan och behåller byggnaden.
2. **Utrustning som finns:** fyll i vad som finns. Listan syns inte i ritningen förrän lokalen möbleras. Utrustning som redan står i rummet möbleras om. Låst utrustning står kvar.
3. **Mål:** välj ett förval eller ställ in lyftplatser, fri golvyta, gångvägar, zoner, väggplacering och korta avstånd var för sig. Du kan också kräva en minsta fri yta och ett minsta antal lyftplatser.
4. **Möblera lokalen:** ger tre förslag som nya planflikar: *Enligt målen*, *Mest fri yta* och *Bäst flöde*. Originalplanen ändras inte. Det som inte får plats ligger kvar i listan. Förslag som du har ändrat för hand sparas när du möblerar igen.

Varje förslag kontrolleras mot regler. Krav, riktlinjer och egna värden är märkta, och källorna med länkar finns under *Regler → Källor till reglerna*. Måtten går att ändra. Utrymmet runt utrustning som saknar källa är egna planeringsvärden. Verktyget ersätter inte lokalens utrymningsplan eller tillverkarnas anvisningar.

Sökningen är slumpstyrd. Tryck igen för nya förslag. Den ger bra förslag, men inte garanterat det bästa möjliga.

**Kunna genomföra en tävling:** målet håller en yta för flak och domare fri från tunga saker. *Visa som tävlingsläge* skapar en ny flik med flak, domare, bord, publik och uppvärmning, och en lista över vad som flyttas. Ange lyftare per grupp, antal i publiken och om plattformarna är fastbyggda. Måtten följer STF:s tävlingsbestämmelser 2026 där de finns. I trånga rum sitter domarna 3 m från flaket i stället för 4. Hur tungt något är att flytta är en egen uppskattning.

Tips från andra länder ligger under *Regler → Tips från andra länder*.
