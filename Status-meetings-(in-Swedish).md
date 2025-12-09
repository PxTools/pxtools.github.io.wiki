> This part is only available in Swedish and contains meeting notes from the status meeting between SCB and Statistics Norway.

# 2025-12-09
* Default data outputFormat
  - https://pxtools.slack.com/archives/C0635GQ21PH/p1762766079955249
* Parquet serializer bug
  - https://data.ssb.no/api/pxwebapi/v2/tables/14216/data/?valuecodes[TettSted]=0801&valuecodes[ContentsCode]=Areal,Bosatte&valuecodes[Tid]=2025,2024&outputFormat=parquet
* Alternative texts on for *content values* suggested new keyword that should be multilinguage `ALERNATIVE-CONTENT-TEXT`  
  **Note!** It should not be in the PX file spec.
* Row breaks in PCAxis.Core <https://github.com/PxTools/PCAxis.Core/blob/ee6701d857b590f2a91ad11075e86bd52ad9950f/PCAxis.Core/Builders/PXModelBuilderAdapter.vb#L561>
* Linking from PxWeb 2 to <https://statistics-norway.atlassian.net/browse/PXWEB2-961>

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
