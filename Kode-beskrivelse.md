# Funktionsoversigt
Her beskriver jeg de relevante funktioner, variabler mm. i min todo app.

## Flowcharten

Hvis du vil se en oversigt over selve "flowet" i appen kan du trykke [her](https://www.figma.com/board/qn44PYYVAVWFrcv8S76jnZ/todo-flowy-C?node-id=8-592&t=iowlROyR4hK9oFlV-1).

## Start side

### retrieveData
1. Kigger i localStorage og retriever det relevante data
1. Hvis der ikke findes data, laver den et tomt dataset og gemmer det til fremtiden
1. Kalder setMode hvis der er en light/dark præference, ellers defaulter den til light mode
1. Kalder buildPage 

### buildPage
1. Generer den viewport som vores lister senere hen skal være i
1. Hvis den ikke kan huske den sidst valgte liste, ELLER hvis der er tomt, vises der en pil nedad med en tekst om at lave eller vælge en liste.
1. Genererer de knapper jeg skal bruge, ny task og ny liste. De har en click eventlistener som triggerer 
1. Genererer en edit og en delete knap, med eventlistener knapper der kan slette eller edite den relevante liste
1. eventListeners skal også have fejlhåndtering til hvis der ikke er valt en liste
1. Kalder populateList med det data der er

### setMode
Lille funktion der bare sætter light/dark mode efter hvad der står i dataen

### populateList
1. Genererer et liste element med et navn og gider det en click-baseret eventlistener som kalder showList
1. Looper igennem dataen og opretter list items med navne baseret på gemte listers navne
1. giver alle list items en eventlistener der skifter elementet fra trin 1 til itemets navn og kalder fetchList med listens navn som argument

### fetchList kræver et navn på en liste
fetchList dykker ned i dataen og finder den liste som brugeren trykkede på, enten via ID eller navn og kalder updateView med listens indhold

### updateView kræver et object
1. updateView genererer en liste med items der indeholder navnet på listen samt et listitem for hver task i min "listeview". 
2. Giver hver task en eventlistener der kan trække dem frem til manipulation med viewTask
3.  
