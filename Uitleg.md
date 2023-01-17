# 1. Spinner
Ik heb gebruik gemaakt van JS en CSS om een element klikbaar te maken waarna deze gaat spinnen. Dit element blijft spinnen totdat hier weer op wordt geklikt. Ik heb dit gebouwd met gebruik van CSS animaties en een eventlistener met "click" in JS.

Link: https://mokhtarakle.github.io/fix-the-flow-ui-events/#frontend
# 2. Expand
Ik heb een element gemaakt dat zichzelf blijft vergroten zolang je hier overheen hovert. Dit heb ik gebouwd door gebruik te maken van CSS animaties en :hover.

Link: https://mokhtarakle.github.io/fix-the-flow-ui-events/#design
# 3. Hopper
Door gebruik te maken van JS en CSS animaties heb ik een element gemaakt dat als het ware kan springen als je op de spatiebalk klikt. Om hier gebruik van te maken moet het element eerst actief zijn door hier naar toe te tabben. Om dit duidelijk te maken heb ik een element toegevoegd dat je dit laat weten als je over het element hovert. De interactie met de spatiebalk heb ik gemaakt door gebruik te maken van de "keyup" eventlistener en een if statements die gebruik maakt van de keyCode van de spatiebalk.

Link: https://mokhtarakle.github.io/fix-the-flow-ui-events/#and
# 4. Nuke
Omdat ik ervoor heb gekozen om maar 10 elementen interactie te geven, wilde ik op een creatieve manier de rest laten verdwijnen. Om dit waar te maken heb ik een element gemaakt dat naar de onderkant van het scherm valt als hier op geklikt wordt. Als deze vervolgens wordt ingedrukt dan begint deze op te laden en van kleur te veranderen. Als je dan loslaat komt er een element op het scherm dat het hele scherm wit maakt waarna de element verdwenen zijn. Om dit te bouwen heb ik gebruik gemaakt van CSS animatie, de "click" eventlistener en de "mouseup" en "mousedown" eventlisteners. Er is eerst een click eventlistener toegepast die de animatie toepast op het element om deze naar beneden te laten vallen. Deze wordt vervolgens vervangen door een mousedown en mouseup eventlistener. De mousedown eventlistener heeft een functie die een eerder gemaakte variabele een waarde geeft van "new Date", dit is eigenlijk een timestamp die wordt gemaakt als de muis wordt ingedrukt over het element. Ook worden hier animaties toegepast op de rest van de elementen en het verstopte element. Als de muis wordt losgelaten is de mouseup evenlistener aan de beurt, hier maak ik weer een variabele voor "new Date" en vergelijk vervolgens beide Date elementen om een waarde terug te krijgen van de ingedrukte tijd. Vervolgens maak ik gebruik van een if statement om het vervolg een minimum tijd te geven waarna het verstopte element wordt weergeven en de 10 andere elementen verstopt worden. 

Link: https://mokhtarakle.github.io/fix-the-flow-ui-events/#development
# 5. Sprint
Door gebruik te maken van de "mousedown" en "mouseup" eventlisteners en CSS animatie heb ik een element gemaakt dat als een veer wordt terug getrokken en afgeschoten. Ik heb dit gebouwd door met een classList.toggle een animatie toe te passen die in een bepaalde tijd wordt afgespeeld. Als het element wordt losgelaten voordat deze klaar is, wordt er gebruik gemaakt van de "mouseup" eventlistener om de animatie te resetten.

Link: https://mokhtarakle.github.io/fix-the-flow-ui-events/#sprint-5
# 6. Fix
Om de eerder verstopte elementen terug te laten komen heb ik een element gemaakt dat met behulp van "click" en een for loop de elementen één voor één terug laat komen. Om de elementen terug te laten komen heb ik gebruik gemaakt van style.display om deze te weergeven nadat ze met dezelfde code zijn verstopt.

Link: https://mokhtarakle.github.io/fix-the-flow-ui-events/#fix
# 7. Color scroller
Door de al gemaakte CSS variabele te veranderen in JS met Math.Random heb ik doormiddel van een "scroll" eventlistener een element scrollbaar gemaakt dat met elke scroll de kleuren verandert van de elementen. Om dit te bouwen heb ik eerst een overflow van scroll toegepast op het element en deze vervolgens een custom height gegeven om deze scrollbaar te maken. Vervolgens heb ik in JS een eventlistener toegevoegt en heb ik een variabele gemaakt die een random rgb waarde meegeeft aan de bestaande CSS variabele. Om de random rgb waarde terug te kunnen geven aan de CSS variabele moest ik een variabele maken die met Math.Random de drie RGB waardes toepaste. Hier had ik wat problemen mee omdat rgb() geen Js waarde is en ik deze dus niet als een variabele kon meegeven met de root.style.setProperty. Na wat te googlen realiseerde ik me dat dit een String waarde moest zijn en heb ik deze dus omgezet naar en string met variabele er tussen. Deze wordt vervolgens meegegeven aan .setProperty om de bestaande CSS variabele te veranderen.

Link: https://mokhtarakle.github.io/fix-the-flow-ui-events/#the
# 8. Background wave
Om de achtergrond te animeren heb ik gebruik gemaakt van een CSS gradient om de achtergrond 4 kleuren mee te geven. Deze heb ik vervolgens ingezoomd zodat je alleen de standaard kleur ziet. Vervolgens heb ik gebruik gemaakt van CSS animatie om deze te bewegen en de rest van de kleuren te laten zien. Doormiddel van "mousedown" en "mouseup" wordt het element een knop voor de animatie.

Link: https://mokhtarakle.github.io/fix-the-flow-ui-events/#flow
# 9. Mirror
Door gebruik te maken van CSS animatie en :hover heb ik een element gemaakt dat zich omdraait als hier overheen gehoverd wordt. Dit is gebouwd doormiddel van rotateY().

Link: https://mokhtarakle.github.io/fix-the-flow-ui-events/#user
# 10. Shake
Om alle elementen op het scherm naar beneden te laten vallen heb ik gebruik gemaakt van CSS animatie en de "click" eventlistener om deze te laten vallen. Zodra er op het element wordt geklikt beginnen alle elementen te shaken en vallen deze naar beneden. Om deze altijd anders te krijgen heb ik gebruik gemaakt van Math.random en CSS variabele om op dezelfde manier als de color scroller de variabele aan te passen. Dit is eigenlijk de basis voor een toekomstige deviceorientation shake.

Link: https://mokhtarakle.github.io/fix-the-flow-ui-events/#interface