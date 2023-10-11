``## Tasks

Nav bar realiseren

Sidebar

Card Sections

## Tools

Ik heb voornamelijk gebruik gemaakt van HTML en CSS

## Code

### Navbar
De navbar heb ik gemaakt door gebruik te maken van een nav element

`<nav> </nav>`

Hier heb ik vervolgens een Unordered List ingezet met List items die linken naar externe sites of andere sections.

#### Resultaat Navbar

![navbar result](https://github.com/latoyaln/the-client-website/assets/76912011/31f5dd39-3515-49c8-8118-7c75b1b8469a)

### Sidebar

De Sidebar is gemaakt door een aparte section te maken. Hier maak ik de sidebar 
met labels:

` <label><input type="checkbox" class="filter" value="betaald"> betaald</label>`

Ook zorg ik ervoor dat de sidebar links wordt weergeven:

`.sidebar{
    float: left;
}`

#### Resultaat Side bar

![sidebarresult](https://github.com/latoyaln/the-client-website/assets/76912011/70367447-2a23-464e-a873-884e3f836af5)

### Card Section

Ik heb ervoor gezorgd dat de initiatieven in een overzicht komen door cards te gebruiken.

`<section class="initiatieven-cards"> </section`
Deze heb ik in een section en div geplaatst

`

    <div class="cultuur card">

    </div>
` 

Ik zorg ervoor dat de kaarten naast elkaar komen en wrap gebruiken wanneer dit nodig is

`.initiatieven-cards{
  display: flex;
  flex-wrap: wrap; 
}`

Ik zorg ervoor dat er evenveel ruimte komt tussen de kaarten

`.initiatieven-cards{
  justify-content: space-evenly; 
}`

Ook heb ik de cards een schaduw gegeven zodat ze onderscheiden van de achtergrond

`  -webkit-box-shadow: 4px 7px 16px 1px #388087; 
  box-shadow: 4px 7px 16px 1px #388087;`

#### Resultaat Cards section

![Cardsresults](https://github.com/latoyaln/the-client-website/assets/76912011/959f9c39-3323-48e1-b9ea-26ebb49eb80e)
