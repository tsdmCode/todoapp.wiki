# Funktionsoversigt
Her beskriver jeg de relevante funktioner, variabler mm. i min todo app.

## Flowcharten

Hvis du vil se en oversigt over selve "flowet" i appen kan du trykke [her](https://www.figma.com/board/qn44PYYVAVWFrcv8S76jnZ/todo-flowy-C?node-id=8-592&t=iowlROyR4hK9oFlV-1).

## Start side

### retrieveData
1. Kigger i localStorage og retriever det relevante data
1. Hvis der ikke findes data, laver den et tomt dataset og gemmer det til fremtiden
1. Kalder setMode hvis der er en light/dark præference, ellers defaulter den til light mode
1. Kalder populateList med det data der er

### setMode
Lille funktion der bare sætter light/dark mode efter hvad der står i dataen, og 

### populateList
1. Genererer et liste element med et navn og gider det en click-baseret eventlistener som kalder showList
1. Looper igennem dataen og opretter list items med navne baseret på gemte listers navne
1. giver alle list items en eventlistener der skifter elementet fra trin 1 til itemets navn og kalder fetchList med listens navn som argument

### fetchList kræver et navn