# Plan: Inspectie 2027 (werknaam)

## Idee
Mijn app helpt ACSI-inspecteurs om de jaarlijkse inspectieronde van de campings in hun regio volledig voor te bereiden, zodat ze niet meer zelf alles moeten opzoeken in het ERP van ACSI of online.

Nu bestaat er geen uniform systeem. Het hoofdkantoor levert geen gebruiksvriendelijke lijst aan en elke inspecteur maakt zijn voorbereiding naar eigen goeddunken. De app maakt een uniforme gegevenssheet die de inspecteur mag gebruiken, maar niet moet gebruiken.

## Gebruikers en rollen
- Wie: ACSI-inspecteurs en het ACSI-kantoor.
- Toestel: mobiel en pc.
- Registratie: inspecteurs registreren zelf, enkel met een @acsi.eu-mailadres.
- Rollen:
  - **Beheerder** (jij): beheert de app. Wat de beheerder precies mag, is nog niet bepaald (zie open vragen).
  - **Inspecteur**: kiest per regio "eigen regio" of "raadpleegregio".
- Rechten van de inspecteur:
  - Alle regio's bekijken: ja, door het regionummer in te voeren.
  - Gegevens aanpassen: enkel in de eigen regio.
- Inspecteurs wisselen op vrijwillige basis van regio, maximaal 4 jaar in dezelfde regio.
- De gegevens horen bij de regio, niet bij de inspecteur.

## Ambitie
Werkgebruik voor het ACSI-kantoor en de inspecteurs. Anderen rekenen erop, dus de app moet blijven werken en iemand moet ze onderhouden (wie, zie open vragen). Verkopen is niet genoemd.

## Versie 1 (moet)
1. Een spreadsheet (Excel of LibreOffice) met 2 kolommen uploaden, regionummer en campingnaam. Dit gebeurt de eerste keer dat een regio wordt ingevoerd.
2. Per camping een korte omschrijving: adres, openingsperiode, telefoonnummer en e-mailadres. De app zoekt dit online op.
3. Een routeplanner voor de inspectieronde.
4. Een analyse van de beoordelingen op Zoover, Trustpilot, Eurocampings.nl en andere vindbare bronnen.
5. De gegevens per regio bewaren en delen met alle ACSI-gebruikers (met account), met een download als uniforme spreadsheet.

## Zou mooi zijn
- Nog niet ingevuld.

## Later (parkeerlijst)
- Meerdere talen (nu al voorbereiden: teksten niet vastzetten in de code)
- Betalen (nu al voorbereiden: accounts zijn er al in versie 1)
- Koppeling met het ERP van ACSI, als het ERP dat ooit toelaat
- (Gegevens delen zat op de parkeerlijst, maar zit nu in versie 1.)

## Nooit
- Een inspecteur kan geen gegevens van een andere regio aanpassen dan zijn eigen regio.
- Mensen zonder @acsi.eu-adres krijgen geen toegang.
- Verdere regels: nog niet ingevuld.

## Gegevens
Eigenaar van alle gegevens is de **regio**. Alle gebruikers kunnen alles bekijken. Enkel inspecteurs van die regio kunnen aanpassen.

- **Gebruiker**: e-mailadres (@acsi.eu), rol (beheerder of inspecteur), eigen regio. Het inloggen regelt Supabase. Of een naam nodig is, is nog niet bepaald.
- **Regio**: regionummer. Heeft veel campings.
- **Camping**: naam en regionummer (uit de spreadsheet), adres, openingsperiode, telefoonnummer, e-mailadres, resultaat van de beoordelingsanalyse. Hoort bij één regio.
  - Openingsperiode en contactgegevens: enkel de actuele waarde bewaren.
  - Andere wijzigingen (bijvoorbeeld een nieuwe naam): bewaren als notitie.
- **Notitie**: tekst, bij een camping, wie en wanneer.
- **Route**: nog niet bepaald of die bewaard of telkens berekend wordt.

Privacy (AVG): bewaar zo weinig mogelijk persoonsgegevens. Het e-mailadres van de gebruiker is er zeker één. Contactgegevens van campings kunnen ook van personen zijn.

## Schermen en gebruikersverhalen
Voorstel op basis van wat je vertelde, nog te bevestigen:
- Als inspecteur wil ik mijn regionummer invoeren en zien wat al is ingegeven, zodat ik niet opnieuw moet zoeken.
- Als inspecteur wil ik bij de eerste keer een spreadsheet uploaden, zodat de app de gegevens van mijn campings opzoekt.
- Als inspecteur wil ik de gegevens van mijn eigen regio kunnen aanpassen en notities toevoegen, zodat ze actueel blijven.
- Als inspecteur wil ik een uniforme spreadsheet downloaden, zodat ik er naar eigen goeddunken mee kan werken.
- Als inspecteur wil ik een route voor mijn ronde, zodat ik de campings efficiënt kan bezoeken.
- Schermen: aanmelden en registreren, regio kiezen (eigen regio of raadpleegregio), overzicht van de campings in een regio, detail van een camping, spreadsheet uploaden, route, downloaden.

## Huisstijl
- Werknaam: Inspectie 2027
- Eerst voor mobiel en pc.
- Sfeer, kleuren, lettertypes en toon: nog niet bepaald.

## Tools
Claude Code, GitHub, Vercel, Supabase, Anthropic API

## Aandachtspunten en risico's
- **Te groot beginnen**: de moetlijst heeft vijf punten, maar elk punt is groot. De beoordelingsanalyse is het zwaarste. Schrap die als de bouw te groot wordt.
- **Login vanaf het begin**: accounts zijn nodig voor het delen. Zorg dat registratie enkel met @acsi.eu werkt (en dat het mailadres bevestigd wordt).
- **Gegevens kunnen fout zijn**: online opgezochte gegevens kunnen verouderd of verkeerd zijn. Overweeg om bij elke waarde bron en datum te bewaren, en inspecteurs hun eigen regio te laten corrigeren.
- **AI-kosten**: elke zoekopdracht of analyse kost geld. Een regio hoeft maar één keer te worden opgezocht omdat de gegevens gedeeld worden. Stel toch een limiet per gebruiker of per dag in.
- **Afhankelijk van andere sites**: reviewsites bieden niet altijd een officiële manier om gegevens op te halen. Hun voorwaarden kunnen dat beperken en ze kunnen hun opbouw wijzigen. Controleer dit voor je bouwt.
- **Geheimen in je code**: sleutels voor AI, de databank en een kaartdienst horen nooit op GitHub.
- **Privacy (AVG)**: bewaar zo weinig mogelijk persoonsgegevens. Informeer je bij ACSI over de regels.
- **Regio kiezen**: de inspecteur kiest zijn eigen regio zelf met een knop. Eerder zei je dat een regio wordt toegewezen. Dan kan elke inspecteur zich bij elke regio zetten en die aanpassen.
- **Testen**: probeer de app ook op een gsm en laat een inspecteur ze testen.
- **Werkgebruik**: iemand moet de app onderhouden als ze in gebruik is.

## Open vragen
- Hoe groot is een regio (aantal campings) en over hoeveel regio's gaat het?
- Wat mag de beheerder precies?
- Wie onderhoudt de app als ze in gebruik is?
- Wordt de regio toegewezen of kiest de inspecteur zelf? Wie controleert dat?
- Welke extra velden horen bij een camping, en welke kolommen komen in de uniforme spreadsheet bij het downloaden?
- Routeplanner: wat is het vertrekpunt, wordt de volgorde automatisch bepaald, welke kaartdienst, wordt de route bewaard?
- Beoordelingsanalyse: wat is het resultaat (een score, een samenvatting, een lijst met punten)?
- "Zou mooi zijn" en "Nooit": nog in te vullen.
- Huisstijl: naam, sfeer, kleuren met hex-code, lettertype, "je" of "u".
- Schermen en gebruikersverhalen: bevestigen of aanpassen.
- Mag ACSI-data naar externe diensten (zoeken, AI)? Dit moet bij ACSI nagevraagd worden.
- Valkuilenlijst (stap 10) nog niet doorlopen.
