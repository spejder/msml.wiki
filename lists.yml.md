Konfigurationen med hvilke data der skal synkroniseres til hvilke malinglister lægges i en YAML-fil ved navn `lists.yml` og denne placeres i enten den folder man kører `msml` kommandoen fra eller en underfolder til denne ved navn `config`.

Et omfattende eksempel findes på [GitHub](https://github.com/spejder/msml/blob/master/examples/lists.yml) (det er faktisk listekonfigurationen for [Bellahøj 21st Barking](https://b21b.dk)). 

Efter `lists.yml` er læst kigges der efter en `lists.override.yml` og hvis den findes overskriver værdierne heri værdierne i `lists.yml`. Der ledes efter `lists.override.yml` i samme foldere som efter `lists.yml`.

## Kort eksempel
```yml
mikroleder@b21b.dk:
  description: Ledere og assistenter i mikro-grenen.
  select:
    - org: 2227-1
      type: leaders
      relatives: false
```

På yderste niveau er en nøgle der identificerer den mailingliste der skal synkroniseres til. I dette tilfælde er der valgt mail-adressen på listen.

Det er op til mailingliste-implementation at kunne fortolke denne.

I MLMMJ's tilfælde vil den i eksemplet lede efter mailinglisten i følgende foldere:
* `/var/spool/mlmmj/b21b.dk/mikroleder`
* `/var/spool/mlmmj/mikroleder@b21b.dk`
* `/var/spool/mlmmj/mikroleder`

For hver liste følger først en `description` der alene angives af dokumentationshensyn og som udskrives under synkronisering.

Dernæst angives under `select` en eller flere parametre der skal trækkes på. For hver af disse angives:
* `org` der er den enhed der skal trækkes data fra.
* `type` der angiver hvilke medlemmer der skal synkroniseres (se nedenfor).
* `relatives` der angiver om pårørendes mailadresser også skal med.

Typen kan være:
* `leaders`: -- de der er markeret som ledere i enheden
* `leaderList`: -- de der er markeret som ledere i enheden og dens underenheder
* `members`: -- medlemmer af en enhed der _ikke_ har lederfunktion
* `waitingListMembers`: -- personer på venteliste til den pågældende enhed
* `gruppeleder`: -- skal nok trækkes på gruppens enhedsnummer
* `bestyrelsesformand`: -- skal nok trækkes på gruppens enhedsnummer
* `gruppekasserer`: -- skal nok trækkes på gruppens enhedsnummer
* `board`: bestyrelsesmedlemmer (undtaget revisor og revisorsuppleant) -- skal nok trækkes på gruppens enhedsnummer
* `webmaster`: medlemmer der er webansvarlige -- skal nok trækkes på gruppens enhedsnummer

Jeg har bemærket at nyoprettede enheder ikke nødvendighvis får tildelt en organisationskode (fx 2227-1). Man kan derfor i stedet for parameteren `org` bruge parameteren `id` der er Odoos interne id for enheden (du skal nok have gang i Chromes inspector eller lignende for at aflure id'et i et af de AJAX-requests Medlemsservice laver for at finde det).
 
## Gode spørgsmål at stille efter at have læst ovenstående:

### Hvad er egentlig forskellen på `leaders` og `leaderList`?

Tja... Opslagene sker på vidt forskellig måder. `leaderList` er væsentlig hurtigere end `leaders`.

`leaderList` kræver at lederne også står som medlemmer af enheden (det gør de også i de _fleste_ tilfælde).

`leaders` er de ledere der står opført på enhedens "stamkort" i Medlemsservice. I enkelte tilfælde ses det at de ikke er medlemmer af enheden.

Jeg skal ikke kunne siges hvorfor ledere nogen gang ikke står opført som medlemmer af enheden.

### Hvorfor er revisor og revisorsuppleant ikke med i `board`-typen?

Fordi sådan gør vi i B21B :smile:

### Det var dog en sælsom blanding af dansk og engelsk

Yes. Maybe det blywer bedre med tiden.