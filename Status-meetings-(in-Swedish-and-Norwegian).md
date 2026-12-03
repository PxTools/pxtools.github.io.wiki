

> This part is only available in Swedish and contains meeting notes from the status meeting between SCB and Statistics Norway.

# Future discussion topics

- See issue <https://github.com/PxTools/PxWebApi/issues/51>
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc
- Follow up: Bug in Norwegian and Oracle see <https://github.com/PxTools/PCAxis.Sql/pull/199>
- Sätta behörigheter i PxWeb boarden. Alla utvecklare behöver kunna koppla en PR till en issue i boarden för PxWeb. 
- .NET 10

# 2026-12-08
- Shortcodes for language selection (Lars Pedersen)
- Code owners som pekar på users ska vi använda teams istället. (Sjur)

# 2026-12-01
- Plugins for PxWeb (Lars Dst)
  - DSt will make the PR:s to the affected repositories and we will have a follow up meeting Petros could book this although in the next year. 
- Time plan for install tool (Petros SCB)
  - Beta this year
  - DSt will figure out where and how provied it and how to maintain it. PxTools could be the place.  
- https://github.com/PxTools/pxtools-project/issues/287
  - This is not a big issue in size. The need is an admin endpoint that takes a list of tables that should be removed from the searhindex
- https://github.com/PxTools/pxtools-project/issues/256 (Petros)
  - This is not a bug. We can close the issue.
- När kommer grafer/chart med i PxWeb
  - Inställning i PxWeb om man vill slå på.
  - Saknar keyboard navigation, kör på egen risk. Vi har inget satt datum.

# 2026-11-24
- E-posten fra Lars Pedersen, se mer på dette med språk: https://github.com/PxTools/pxtools-project/issues/130
  - Maren skapar subissues till <https://github.com/PxTools/pxtools-project/issues/130> en för startsidan och en för "tabellsidan". Startsidan borde kunna göras ganska snart tas upp på ett refinement. On återkopplar även till Lars.
- Kan PR https://github.com/PxTools/pxtools.github.io/pull/94 nå godkjennes?
  - Petros kollar PR efter mötet.
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc
  - Bug i uppdateringen av sökindexet när man enbart uppdaterar en delmängd av tabellerna och en tabell har felaktig metadata så kan den "krasha" och hindra resterande tabeller att uppdateras.

# 2026-11-17
- Performance and security in PxWeb 2 (Lars DSt)
  - Both SCB and SSB have experienced down time.
  - None of us have made a pentest on our installations.   
- How do SSB set the assembly version in PxWwbApi <https://data.ssb.no/api/pxwebapi/v2/config> (Petros)
  - They set it manually in there build pipeline 
- Different version of the Oracle dll:s (Petros)
  - We can set it to the lates patch version.
- PR review from outside person (Johannes)
  - We should change the policy so not everyone can review our PR only mebers of the organization should have that right.
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc
  - Micke mentioned <https://github.com/PxTools/pxtools-project/issues/274> this might be solved or is at least related to <https://github.com/PxTools/PxWeb2/issues/1617>
- Demo AI search (Lars)
  - Lars made a quick demo av the AI assisted search which looked promesing. They have also made a plugin system for PxWeb and the API which would be interesting to hear more about. Lars will try to set this up.  

# 2026-11-10
- pnpm <https://github.com/PxTools/PxWeb2/issues/1594>
  - Verifierat med att pnpm nu fungerar på SCB.
  - Micke ger tummen upp för att vi kan köra det på SCB.
  - Per Inge kollar med Daniel om han nändrar till pnpm eller om han vill att vi gör det.
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc
- Trusted publishing and minver 7 PR:s



# 2026-11-03

- Release PxWeb 1?
  - The Goal is to have PxWeb 2026 v1 by the end of november.
- Status bugg i API:et - Output format
  - There is a PR <https://github.com/PxTools/PCAxis.Serializers/pull/217> and a Issue <https://github.com/PxTools/PxWebApi/issues/735> for it.
  - SSB is going to to verify that it works as expected.



# 2026-10-27

- Saved queries in the PxWebApi v2 must be configured
  - Yes, you will have to configure saved queries.
- Unanswered questions from the PX meeting
  - Åsa kollar med KAS som vi kan få tillgång till chatten.
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc
- Go through issue in the `No refinement status` column on the board <https://github.com/orgs/PxTools/projects/6>
- Look at answer from Hans: https://github.com/PxTools/pxtools-project/issues/251
  - Assigned the issue to Petros





# 2026-10-13
- Dokumentasjon av lagret spørring og valg av filformat (også sendt til Petros på e-post 30. september):
  - Hans har kommentert i denne: https://github.com/PxTools/pxtools-project/issues/79
  - Vi diskuterte den i UX-møte 30. september (Maren, Bjarte, Vivianne og Åsa), og tenker at vi må dokumentere og informere tydeligere om at valg av filformat for lagrede spørringer støttes i API-et, men ikke i PxWeb (enda). Og også at vi må anbefale API-et for automatiserte uttrekk.
  - Det står litt her https://www.pxtools.net/Other/changes-in-savedquery-usage/, men ingenting om hvordan en «velger» ulike format. Det står det kun om i denne https://github.com/PxTools/pxtools-project/issues/79.
  - Kan noen (som kan API) oppdatere dokumentasjonen i PxTools? Så kan vi vise til dokumentasjonen som et svar til Hans?
  - Petros kollar med Vivianne om hon kan tänkas uppdatera infomrationen på https://www.pxtools.net/Other/changes-in-savedquery-usage/ Se SSB:s <https://www.ssb.no/api/pxwebapiv2#:~:text=Lagra%20sp%C3%B8rring%20vs%20API%2Dsp%C3%B8rring>
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc
- Go through issue in the `No refinement status` column on the board <https://github.com/orgs/PxTools/projects/6>


# 2026-10-06
- International px-meeting
  - Går igenom utkast på presentationer dmorgonen den 16:e okt
- User guide (PxWebApi v2): errors in examples and syntax (Jan B. asked Claude to propose improvements)
[pxtools-user-guide-issue.md](https://github.com/user-attachments/files/33103359/pxtools-user-guide-issue.md)
  - Bjarte skapar en issue och Åsa kompletterar med information från en annan användare som har haft likande synpunkter.
- PxWeb classic, kommer det en ny version?
  - Det kommer en i år med säkerhetsuppdateringar.
  - Ska vi sätta en end-of-life? Vi diskuterar inter och återkommer till frågan.
- Bulk download
  - Team Uno
- PR för tillåta fler tecken.
  - Ny PR där det går att konfa regex som ska användas.
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc
- Go through issue in the `No refinement status` column on the board <https://github.com/orgs/PxTools/projects/6>


# 2026-09-29
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc
- Go through issue in the `No refinement status` column on the board <https://github.com/orgs/PxTools/projects/6>


# 2026-09-15
- Routines for API-issues. Can they follow the same as other issues? How to communicate changes? Documentation
  - Vi skapar release innan uppdatering av den svenska beta-site
  - Vi releasar oftare
- Stop words were earlier ignored in search, but now will give 0 hits also combined with other search words, if not part of a phrase? Example: https://www.qa.ssb.no/statbank/?query=inntekter+for+bosatte
  - Ändra tillbaka till OR i API:et och ändra i PxWeb att AND görs om man har flera sökord.
- In API searches, &includeDiscontinued=false is now the default. Was &includeDiscontinued=true the default before?
  - Nej, inga förändringar PxWeb skickar includeDiscontinuye=true.
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc


# 2026-09-01
- Bug fix in search <https://github.com/PxTools/PxWebApi/pull/672>
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc

# 2026-08-25
- New PxWebApi release (Rune)
  - PCAxis.Sql (System.Security.Cryptography.Xml)
    - Vi tar in PCAxis.Core uppdateringar innan vi gör en ny release.
    - Petros Ny Issue ta bort våra egna paket från cooldown för dependabot. 
  - release please
    - Tumme upp ([Rune skapar issue på det](https://github.com/PxTools/PxWebApi/issues/707)) 

- Possible New features PxWebApi (Rune)
  - Scheduled admin tasks / Reindex on startup?
    - [Rune skiver en ny issue på detta](https://github.com/PxTools/PxWebApi/issues/711)

  - https://isitagentready.com/
    - /.well-known/api-catalog
    - Kan finnas någåt från Microsoft som man kan använda för att generera /.well-known/api-catalog
    - [Rune skiver en ny issue på detta](https://github.com/PxTools/PxWebApi/issues/712)

- RefPeriod should be multi lingual i Paxiom
  - Petros ny issue på det.

- Px-meeting

- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc

# 2026-08-18
- Trusted publishing for Nuget packages (Petros)
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc


# 2026-08-11
- Nordic meeting to discuss needs and changes in CNMM for example: teckenförklaring/tabell?, sortering av fotnoter, knyta tabeller till flera ämnen (primär/sekundär tabell), regional variables [[Filter for regional level](https://github.com/PxTools/pxtools-project/issues/47)]
  - Åsa bokar möte på SCB för att hitta ansvarig
- Sweden has centrally controlled node version that is too old, EOL as of a month or two ago. Affects package-lock file (removes fields newer npm versions add) and does not work with how the cooldown is setup in pxweb2. (Added by Sjur)
  - Petros kollar rutiner för uppgradering och återkopplar.
- CELLNOTE(X) is missing JSON-STAT2 and in PxWeb.
  - Åsa skapar en ny issue så tar vi det därifrån. (issue fanns redan i projektet [[Issue 126](https://github.com/PxTools/pxtools-project/issues/126)] 
- New/open issues on [[PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc)]
- PR

# 2026-06-16
- Behov av att kunna rendera länkar i global alert se även <https://github.com/PxTools/pxtools-project/issues/42>
  - Vi väntar med <https://github.com/PxTools/pxtools-project/issues/42> men vi gör en mellan variant där vi enbart byter text renderingen till en markdown rendering. **Åsa ordnar med en ny uppgift**. [Links in global alert](https://github.com/PxTools/pxtools-project/issues/181)
- Hur fungerar det att manuellt sortera när man har px-filer? Det ska gå med en txt-fil men "Vi må teste at dette forsatt fungerer i PxWebApi og utvide [eksempeldatabasen](https://github.com/PxTools/PxWebApi/tree/main/PxWeb/wwwroot/Database) slik at vi kan skrive noe tester på det."
  - **Åsa skapar en ny uppgift** för att ta fram dokumentation kring hur det fungerar med databaser baserade på PX-filer. Åsa kollar med den SAM som hade problem. Två uppgifter finns nu: En för buggen och en för dokumentationen [Sorting table list at starting page 185](https://github.com/PxTools/pxtools-project/issues/185)
- Var ska färgerna till diagrammen ligga? I config eller där övriga färger ligger?
  - Vi lägger filerna i css med övriga färger
- Banner för PxWeb 2 för att visa vilken miljö som man befinner sig i.
  - Nej, vi gör inget separat för detta. Ett tips är att använda sig av logo för att kunna indikera detta.
- Fel vid delindexering när tabeller blivit borttagna
  - Om det inte går att hämta information om en tabell under en uppdateringa av indexet så ska vi betrakta tabellen som borttagen.
  - Man får gå via API:et för att se om en indexering har gått bra. Vi skickar inga mail.
[(https://github.com/PxTools/pxtools-project/issues/137)](https://github.com/PxTools/pxtools-project/issues/137 )
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc
  - Inga nya issues

# 2026-06-10
- Standalone chart
  - PoC har gjorts på att köra diagramkomponenterna standalone utan PxWeb med goda resultat och som demonstrerades
- Handle error from indexing + removed table
  - Petros kollar med Team Uno vad som gick fel vid indexeringen. Kan vara en bug som måste rättas.
  - Lägga till en funktion för att plocka bort en tabell ifrån sökindexet.
- SDMX output format vad hände med den och Kan den användas för interntinell rapportering.
  - Koden finns kvar. Men eftersom varken SB eller SSB hade den på sin hemsida så har vi inte tagit med den i API:et.
  - Om dessa kan användas för internatinellrapportering beror på hur metadata för tabellerna ser ut. DSt använder SDMX-genereringen och de har skapat upp tabeller i databasen som överensstämmer med DSD:erna.
  - DSt har i sin backlog att försöka implementera SDMX 3, men det ligger i en obestämd framtid.  
- Saved query fråga kan man se själva API:frågan 
  - Ja, antigen ta id från sparade frågan och gå mot API-endpointen som visar innehållet av den sparade frågan eller köra den i PxWeb oh där titta under Save/API Query.
  - Vi behöver dokumnetera mer om hur den fungerar för slutanvändare. 
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc

# 2026-06-02
- How to implement graph in PxWeb2? https://github.com/PxTools/pxtools-project/issues/105
  - Vi har alla React-komponentera i ett eget package. Det kommer förmodligen blir nya React-komponenter för varje diagramtyp (vi borde publicera den på NPM)
  - Micke kollar med Peter Johansson hur man skulle kunna paketera React-komponenterna så att de kan embeddas i html sidor eller andra tekniker.
- Geografiska varabler i API:et vilka är geografiska och vilken nivå? [https://statistics-norway.atlassian.net/browse/PXWEB2-870](https://statistics-norway.atlassian.net/browse/PXWEB2-870)
  - _Alternativ 1_ - Vi skulle kunna lägga till alla kodlistor (värdemängder och grupperingar) för GEO-variabeln till varje tabell. Dock kanske det inte riktigt är det som efterfrågas se <https://www.ssb.no/statbank/table/07459> där det finns olika indelningar för kommun. Man vill antigen se det som en och samma enligt förslaget.
  - _Alternativ 2_ - Vi skulle behöva ändra i våra modeller så detta stödjs som i förslaget. Konsekvensen är att detta blir en större uppgift.
  - Vi tar upp det på nästa refinement.
- Kompetensspridning API-utveckling?
  - Ja, det är bra om fler kan vara med och lösa sådanna uppgifter. Som ett första steg planerar vi in API-uppgifter i kommande sprintar och vi tar upp dessa uppgifter på refinemnet.
- Sökindex
  - emnestruktur <StndAnalyzer> kortnavn <KeywordAnalyzer case insensitiv>
  - Maintable-id <KeywordAnalyzer case insensitiv>
  - Metaid <KeywordAnalyzer case insensitiv>
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc
  - Togs inte upp.
# 2026-05-26
- Fråga: Hur hanterar SSB sorteringsordningen på fotnoter. Är SSB nöjda med lösningen? Kan producenter själva administrera dessa.
  - SSB återanvänder tidigare fotnoter som inte längre används. De är inte helt nöjda med lösningen. Producenter kan ändra texten för vissa typer av fotnoter.
- Fråga: Vilka på SSB jobbar med Metadatasystemen och kopplingen till Statistikdatabasen möte med SCB.
  - Petros återkommer med vad som önskar diskuteras om man ska få till ett möte så att det blir rätt personer.
- SCB: Önskemål om att kunna flagga tabeller som hvd:er.
  - Det finns intresse på sikt för SSB också att kunna flagga hvd:er
  - Olika alternativ att få in det i datamodellen, Bygga vidare på samma lösning som _official statistics_, attribut, tags på tabeller, ny kolumn etc.
  - API:et har tags kanske official statistics hvd etc borde vara taggar på tabellen, det borde även gå att filtrera på taggar i API:et och i PxWeb (startsidan). 
  - Rune visade <https://dataportal.ssb.no/>
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc
  - Inga nya issues
  
# 2026-05-19
- Info: DSt har erbjudit sig att skapa en förenklad installation av API:et. Åsa har skickar info om PR för ett Powershellskript som göra en enkel installation. Kanske kan vara till inspiration.
- Info: DSt vill ha en dialog kring MCP med oss. Förslag på synkmöte med DSt kring detta. Åsa drar detta vidare dem.
- New/open issues on [PxTools](https://github.com/search?q=org%3APxTools+-repo%3APxTools%2Fpxtools-project&type=issues&s=created&o=desc
  - <https://github.com/PxTools/pxtools.github.io/issues/60> Ser ut att vara enklat att byta.
  - Rune har skapat issues för alla kända buggar för parquet och gjort en [PR](https://github.com/PxTools/pxtools.github.io/pull/58) på information om parquet formatet på pxtools. Rune Uppdaterar issues för att återinföra parquet formatat i PxWeb så att den läser formaten från konfig parquet ska vara disablat. Petros gör en ny issue på PxWeb där den ska uppdatera konfig i PxWeb utifrån konfig i API:et.  
    - <https://github.com/PxTools/PxWebApi/issues/597>
    - <https://github.com/PxTools/PxWebApi/issues/596>
    - <https://github.com/PxTools/PxWebApi/issues/595>
- PR
  - Oyvind <https://github.com/statisticssweden/PxWeb/pull/785> Rättning av en bugg vid check av RemoveSingleContents 


# 2026-05-12
- Owners gruppen på PxTools.
  - Vi tar bort alla owners förutom Rune Johannes, Micke och Petros.
  - Gruppen `pxweb-triange` ska användas för att lägga till användare som ska kunna hantera issues och backloggen.
- Vem som får göra vad i de olika repositories
  - Ändrade från admin till maintainer på PxWeb2
  - Vi skulle kunna skapa en regel Rule som begränsar vem som kan skapa taggar enligt en viss namnsättning.
- Behörighetskontrollsrutan i PxWeb.
  - Bode inte vara något problem att gp vidare på föreslagen lösning.
- [Issues](https://github.com/search?q=org%3APxTools+&type=issues&s=created&o=desc)
  - <https://github.com/PxTools/PxWebApi/issues/595> För att synliggöra issuen med parquet.
  - <https://github.com/PxTools/PxWebApi/issues/593> Dubblett på <https://github.com/PxTools/pxtools-project/issues/24>

- PR
  - I gammla PxWeb får man fel i URL som genereras för API v2 när man har RaemoveSibleContent = true och kör sparad fråga för att komma till tabellen. <https://github.com/statisticssweden/PxWeb/pull/782>

# 2026-05-05
- Ny bugg i parquet serializeren
  - Rättning på ArgumentException som ska catchas 
  - Rune Uppdaterar med info på PxRTools om att parquet är en exprimential
  - Överväga ändra DataField till DecimalField
- Info: Nytt fält i API:et för ersatta tabeller kan vara 0 till många

- [Issues](https://github.com/search?q=org%3APxTools+&type=issues&s=created&o=desc)

- PR
  - Petros Virtual root <https://github.com/PxTools/PxWebApi/pull/590>
  - Petros fix i PcAxis.Core på Linux <https://github.com/PxTools/PCAxis.Core/pull/114>

# 2026-04-28
- Ny bugg i parquet serializeren
  - Time scale parsing säkert vart det ligger, SSB kollar vidare och skapar en issue.
  - Decimalhantering samma sak här SSB undersöker vidare.
  - Notice på releasen om att det finns en bugg.
  - Kommunicera ut status för parquet formatet under utveckling. (Petros uppdaterar i dokumentationen på pxtools)
- Issues
  - Bugg i PcAxis.Core på Linux
- PR
  - (Rune): PxWebApi .NET 10 Upgrade
  - Petros Exclude zero

# 2026-04-21
- Follow up: Mabl usage
  - Petros kollar med Erik
- Discontinued tables input from Jan and how to handle references to new tables.
  - Vi vill få ut discontinued information på både metadata och data för Px och Json-stat2. Ny uppgift.
  - Ersatt av länk en eller flera tabeller, länkar till andra organisationer/databaser. Vi kollar internt och återkommer till detta i ett snare möte.
- Operators manual
  - Ny uppgift. Petros skapar en placholder i Pxtools.
- Follow up: Info Imutable releases.
  - Draft->Triggras workflow manuellt -> Published
- Usage logging distinguish between PxWeb and "regular" API users.
  - Vi vänter med dena och synkar med byte av api-klient i PxWeb
- Issues
  - https://github.com/PxTools/PxWebApi/issues/572
    - Petros will investigate and try to reproduce
  - https://github.com/PxTools/PxWeb2/issues/1229
    - Vi hanterar det på tekniskskuld möten.
  - https://github.com/PxTools/PxWebApi/issues/564
    - Markerad som bug som ska rättas.
- PR
  - [Issue in Parquet 511](https://github.com/PxTools/PxWebApi/issues/511) (see previous meeting)
    - Vändringar från förra vecka har blivit implementerade.


# 2026-04-16
- UI Test with mabl and licenses.
 - Kritin kollar på SSB och Petros kollar med Karl.
- Follow up: [Issue in Parquet 511](https://github.com/PxTools/PxWebApi/issues/511) (see previous meeting)
  - Vi använder inte TimeValu utan Code om det finns
- Remove `Microsoft.SourceLink.GitHub` dependency from all projects since it's not needed with .NET 8 SDK? [Dependabot Open PRs](https://github.com/pulls?q=is%3Aopen+is%3Apr+archived%3Afalse+sourcelink+user%3APxTools)
  - Vi tar bort dessa
- Add Depandabot cooldown to all nuget repos?
  ```yaml
      cooldown:
        default-days: 9
  ```
  - Ja, vi gör det i samma PR.
- Repos som icke har issues aktiverat. Ska vi aktivera det?
  - Vi skapar ett projekt där alla repositorys som har issues är med i. Johannes gör ett utkast till kommande möte.
- Everyone, please try to visit <https://github.com/pulls/review-requested> daily to see what needs reviewing 🙏 
  - Påminnelse till alla att titta på PR för att det inte ska ligga där aldeles för länge.
- **kl 14.30** New paragraph division in footnotes, the solution
  - Vi gör en PR så kan man testa på SCB och SSB.
  - Vi bör inte använda andra markdown funktioner än för länkar och nytt stycke i våra fotnoter.


# 2026-03-24
- Imutable releases på GitHub
  - Börjar med att testa göra det för nuget-paketen.
  - För att göra det på API:et och PxWeb 2 så behöver vi ändra på hur vi releasar dessa idag. Då vi uppdaterar Releasen med nya assets.
  - Sjur skapar issues för API och PxWeb och Petros för Nuget repos.

- PR från Johannes Meta ID
  - Johannes har testat ändringarna i specens nya klasser. De påverkar inte PxWeb 2. Men ändringen i specens är breaking som är svårt att undvika.
  - Johannes och Rune testar ändra specen för att minska antalet typer av länkar.
- PR från Johannes Search
  - Förenklat i search delen genom att ta bort Seracher klassen.

# 2026-03-17
* Code/text in output from the API
  - Bugg ny issue som får fixa, inga dubbla kolumner.
* Contacts RAW-string differs between Px files, JSON-STAT2, and the PDF
  - I core lägga till en RawContact samt uppdatera PX + JSONSTAT2 serialisern  så att den använder RAWContact (1036)
* Exempelfil på metadata
  - Vi kör på https://github.com/PxTools/PxApiSpecs/blob/feature/metaid-take-2/a_metaid_alt4.json
  - Återstår att beskriva det så att det är non-breaking i specen PxWeb2 ska kunna funkar utan uppdatera enligt nya specen.


# 2026-03-03

* PR i Spec repo
  Exempel fil på hur det ska se ut.
* Issue på Docker image
  Petros svara


# 2026-02-24
* Sökbar metaid, path
  - uppgift <https://statistics-norway.atlassian.net/browse/PXWEB2-1028> + workshop kring sök
* Decouple versioning of PxWeb with the PxWeb 2.
  - Vara bakåtkompatibla undvia. konfig blir tillbaka till refinement.
* Mkdocs maintenance status

# 2026-02-17
* Nya konfig uppdelningen i PxWeb2
  - Önskemål om att kunna merga config och språkfiler så att man kan hantera nya tillägg enklare. Ny uppgift
* Mabl tester
  - Alla tester är inte helt ok testar saker som ändras naturligt. Uppgift för att se över dom så att de blir mer robusta. Kristin kollar först med Anita som ska göra något likanade för Statistikbanken.
* Keep selection when changing language <https://statistics-norway.atlassian.net/browse/PXWEB2-910>
* Exclude zeros and missing rows Parquet? and JSON-STAT2?
* Issues on GitHub


# 2026-02-10
* Jan (https://statistics-norway.atlassian.net/browse/PXWEB2-1010)
  - Can be done in PxWeb2 but has low priority.
* Possible solution to make the start page more efficient
  - Micke and Sjur are working on fix. We will see after that what will have to be done.

# 2026-02-03
* Routing in PxWeb for saved queries  
  `pxweb/sq/<id>` should routed to `pxweb/<lang>/table/<table-id>?sq=<id>&outputFormat=json-stat2`  

  We should document that if you want to download the data instead of viewing it in PxWeb then you should use the API url like  
  `<api-url>/savedqueries/<id>/data`.

* Config files in PxWeb 2
  - It is ok to restructure the config file of PxWeb 2 so that settings that belong together are group together in a common group.
  - This is a breaking change in the config but it is ok that we just bump the minor version. But we must inform about this very clear in the release notes.
  - We should discuss that need to decouple the versioning of PxWeb from the name of the new generation of PxWeb that we call PxWeb 2.
* Mandatory config
  - We will start by uppdatting the configuration instructions so that make clear of which settings are mandatory. 
* Follow up on last meeting
  - Clear cache for specific table
  Inget bra sätt att itterera över saker i cachen i .NET 10 kommer man kunna itterera över Keys då skulle man kunna kolla om det finns nycklar som innehåller tabellid och i så fall rensa det ifrån cachen.
  - Suitable HTTP header for maintenance information.
X-Maintenance-Notice: start="2026-02-10T22:00Z"; duration="2h"
X-Maintenance-Notice: start="2026-02-10T22:00Z"; duration="2h"; info="https://example.com/status"



# 2026-01-27
* MATRIX in SQL parser
  - UX group will have it on the agenda next time.
* Change the default selection problem, when changing from the algorithm to saved query or from one saved query to another if only the metadata or the default data extraction is cached. Then PxWeb will show inconsistent information.
  - Petros will check if there is good way to clear the cache based on tableid.
* Maintenance status in the API
  - make it possible ta have a maintenance message in a http header. Maintenance planed YYYY-MM-DDTHH:MM:SS duration XX hours
  - Petros will check if there is any suitable http header for this already.
* Search index, add InfoFile and add possibility to configure what is searchable
  - Yes, we will create a task for this into a comming sprint.
* Can we remove mabl test on the pxtools.github.io repo.
  - Yes
* Better documentation of that is in the index.
  - Yes, we should make a task for this.
* Navigation/filter on level in search
  - Add parameter to tables endpoint to filter results to one level
* Repeated row brakes do not work in markdown
  - We should have to have <blank> <blank> <New-Row> twice.


# 2026-01-20

* Metadata links in PxWeb and in the API.
    - Johannes will check and see the status for the work and return with whats left to do. See <https://github.com/PxTools/PxApiSpecs/pull/136> and <https://github.com/PxTools/PCAxis.Serializers/tree/main/PCAxis.Serializers/Util/Metaid#readme>
    - SCB will have to add the product code in to their metadata database
    - The is a static text, `labelStringFormat` for the links i the mappings file. We should have the possibility to specify/configure a function that can resolve a better text than. A default implementation that read a file containing the mapping information would probably be a good start. how the files are generated and how often would be up to eah organization.
* Version number in PxWeb
    - Modify the release pipeline so that embed the tag into index.html or in a separate file (PXWEB2-982).
    - SCB and SSB need to replicate this to our own pipeline.

# 2026-01-13

* Bug in Norwegian and Oracle see <https://github.com/PxTools/PCAxis.Sql/pull/199>
  - Petros will look at the suggestion on where to implement the fix until next meeting.
* Sort order in table response (see previous meeting)
  - The API worked as expected the problem was in the metadata in the Statbank.
* Refering to the api as `PxWebApi v2` (see previous meeting)
  - We decided to refer to the new API as PxWebApi v2.
* Encourage people to move there PX related work to pxtools or not?
  - We decided to to push for people to move there code to pxtools. But instead we should have a new page `Community tools` or similar where we can link to other tools that could be of interest to others. 
* Search in PxWeb 2 on the start page
  - After the upgrade of `i18next` the search on the first page has been broken. It always send `en` as language. There is a PR <https://github.com/PxTools/PxWeb2/pull/1088> that should fix this.
* Should we be able to override language on savedqueries (`/sq/<sqid>`) in PxWeb 2?
  - We decided to not support it for now. 


# 2026-01-08

* Metadata links in PxWeb and in the API.
  - SCB will have to add the product code in to there metadata database
  - Johannes will check and see the status for the work and return with whats left to do. See <https://github.com/PxTools/PxApiSpecs/pull/136> and <https://github.com/PxTools/PCAxis.Serializers/tree/main/PCAxis.Serializers/Util/Metaid#readme>
* Virtulized table view. Jira 933 <https://statistics-norway.atlassian.net/browse/PXWEB2-933>
  - SSB will lower the threshold for the table before there launch.
  - Prioritize the work with Virtuooso to see if that could be a way forward.
  - If it not we should consider to clip the tabel at a certain size and have the option to expand it.
* Sort order on every level.
  - Oyvind will check if it is Norwegian text in the English response. 
* Issues on GitHub on Parquet <https://github.com/PxTools/PxWebApi/issues/511>
  - Homework for everyone to read it to the next meeting.
  - Rune will post it in the google group for more input.
* Naming in the API.
  - Suggestion to the new API as `PxWebApi v2`. Everybody should think of it and discus it on Slack.
* Bug in language
  There is a bug in the API when having multilingual PX files see <https://github.com/PxTools/PxWebApi/issues/516>

# 2025-12-16
* Updating of the spec in the API and release plans to test.
  - We plan to updated the API tomorrow at 9:30.
  - We do a code review of Oyvind PR that fixes this in PxWeb 2.
* List new keys in translation files on releases.
  - We should list new language key and config option in the release notes both for PxWeb 2 and the API.
* How should missing languages be handled in PxWeb 2
  - See <https://statistics-norway.atlassian.net/browse/PXWEB2-393> in essence 
    - Tables should only be visible if translated to that specific language.
    - You should only be able to switch to a language if the table is translated to that language.
  - The same should apply to the API. We will remove the `languageDependent` option in the Menu generation. <https://statistics-norway.atlassian.net/browse/PXWEB2-970>
* Status on dynamic titles <https://statistics-norway.atlassian.net/browse/PXWEB2-908>
  - PXWEB2-908 is included in the sprint.
  - We should do subtask to be able to follow the progress.
* Bulk download <https://statistics-norway.atlassian.net/browse/PXWEB2-238>
 - We have to schedule a workshop in March to discuss how the bulk download should work and which formats should be generated.
* The Parquet bug
  - The bug is under control
  - The cause was that the `TIMEVAL` is not following the same sort order as the values for the time value. In the API the values are returned in the same order as the are requested.
  - We should check if the files are valid in `PxEdit`
    - Johannes tested it and it looks like `PxEdit` accept the files.
  - We have to consider if we have to do something about the sort order for the time variable in the API.
* Next meeting
  - Next meeting will be after the holidays, 8 January at 9:30
* Issues
  - We will go trough the list of issues on GitHub next meeting. 

# 2025-12-09
* Default data outputFormat <https://pxtools.slack.com/archives/C0635GQ21PH/p1762766079955249>
  - We go with the idea to just updated the deafult value to `json-stat2` 
    - <https://github.com/PxTools/PxWebApi/pull/501>
* Parquet serializer bug <https://data.ssb.no/api/pxwebapi/v2/tables/14216/data/?valuecodes[TettSted]=0801&valuecodes[ContentsCode]=Areal,Bosatte&valuecodes[Tid]=2025,2024&outputFormat=parquet>
  - There is a serious bug in the parquet serializer. We should all disable it in the API. 
    - <https://github.com/PxTools/PxWebApi/pull/501>
* Alternative texts on for *content values* suggested new keyword that should be multilinguage `ALERNATIVE-CONTENT-TEXT`  
  **Note!** It should not be in the PX file spec.
  - We landed to prefix it with `CNMM` so the keyword will become `CNMM-ALTERNATIVE-CONTENTS-TEXT`
    - <https://github.com/PxTools/PCAxis.Core/pull/101>
* Row breaks in PCAxis.Core <https://github.com/PxTools/PCAxis.Core/blob/ee6701d857b590f2a91ad11075e86bd52ad9950f/PCAxis.Core/Builders/PXModelBuilderAdapter.vb#L561>
  - Only the markdown links with square brackets currently work if there are anchor tags in the links since there is already some type of escaping for that. We could possibly also add handling for the other type of markdown links.  
* Linking from PxWeb 2 to <https://statistics-norway.atlassian.net/browse/PXWEB2-961>
  - We decided that we should add the possibility to have table-id in the goto-links in PxWeb the table-id seams already be in the search index so a look there could be used to resolve possible manitables.
  - Petros will add an issue for the on the PxWeb repo. 
    - <https://github.com/statisticssweden/PxWeb/issues/778>
* Special characters in search - / etc <https://statistics-norway.atlassian.net/browse/PXWEB2-960>
  - A quick fix should be discussed in the next UX meeting if there should be a text that inform the user that he/she might have to have there search terms within quotation marks or it PxWeb 2 should add the if it find token that contains - and /
  - A issue for a more sustainable solution will also be prepared.

# 2025-12-02
* Gemensamt default format för data (Slack)
  - Vi ändrar bara default formatet till JSON-STAT2
  - Vi omvärderar senare om vi ska kunna fortsätta ändra default formatet.
* Säkerhetstester API och PxWeb.
  - Projektet har inte göra någon specifik säkerhetstest.
  - Det blir upp till varje organisation att testa sin applikation. Vi får ta det med respektive förvaltning.
* Cooldown av tredjepartskomponenter.
  - Ja, vi kör på det Jahannes och Ovind fixar det på Px-repos.
* PxUtils
  - SCB och StatFi ha haft möte om att avsätta 3 dagar i Januari för att 15,16 och 19 och ett försnack i december.
  - SSB är också intresserade att delta. De återkommer med vem.
* Minnesanteckningar.
  - Vi lägger in den på en wikisida på GitHub.
* Title fix i SQL-parsern.
  - De långa texterna finns inlästa. Det behöver komma överens om vart de ska lagras.
  - Petros tar fram ett nytt förslag på ett KEYWORD till nästa vecka.
* Radbrytningar i fotnoter (hur ser det ut på SSB?)
  - Två spaces och ny rad hos SSB.
  - Petros undersöker hur Pxaiom ersätter hash-tecken till nästa gång.
