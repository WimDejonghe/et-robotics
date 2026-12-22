---
mathjax:
  presets: '\def\lr#1#2#3{\left#1#2\right#3}'
---

# EduBot Base

Zie pdf document op Toledo met de bouwinstructies. Maak enkel de EduBot: Base, dit is tem slide 26.

![example image](./images/1.png "EduBot: Base")

## Motorpaar

Soms kan het interessant zijn om de motoren per paar aan te sturen om een voertuig te laten rijden.

Dit kan zo:

![example image](./images/2.png "Motorpaar")

## Uitdaging

***
<div style="background-color:darkgreen; text-align:left; vertical-align:left; padding:15px;">
<p style="color:lightgreen; margin:10px">
Opdracht: 

</p>
<p style="color:white; margin:10px">Wat is de steering parameter? Wat zijn de waarden die je hieraan kan geven? Wat is het rijgedrag van het voertuig nu? Test hier veel waarden uit en trek je conclusie.</p>


</div>

***

## Uitdaging

***
<div style="background-color:darkred; text-align:left; vertical-align:left; padding:15px;">
<p style="color:lightgreen; margin:10px">
Realisatie: 

</p>
<p style="color:white; margin:10px">(1) Maak een rijdende robot die vooruit kan rijden zolang de robot in zijn rijrichting niet dichter komt dan 30cm van een obstakel. Werk vanaf nu met een MotorPair. Verklaar!</p>


</div>

***
***
<div style="background-color:darkgreen; text-align:left; vertical-align:left; padding:15px;">
<p style="color:lightgreen; margin:10px">
Realisatie: 

</p>
<p style="color:white; margin:10px">(2) Maak een programma zodat de robot exact 20cm vooruit rijd (aantal rotaties bepalen en diameter van het wiel, 5,6cm??). Trek hiervoor twee lijnen met plakband op de grond met de juiste tussenafstand.</p>
<p style="color:white; margin:10px">
!!! Maak van deze acties (bocht) een aparte functie met twee parameters. Bij de functie "rijden" geef je als eerste attribuut mee de richting van het rijden en als tweede attribuut de afstand in cm. Voorbeeld van aanroepen functie:
</p>
<ul>
<li style="color:red; margin:10px">rijden("naar_voor", 20)</li>
<li style="color:red; margin:10px">rijden("naar_achter", 20)</li>
</ul>
</p>
<p style="color:white; margin:10px">
Voer verschillende vormen van aanroepen van deze functie uit en controleer de juiste werking.
</p>
</div>

***
***
<div style="background-color:darkgreen; text-align:left; vertical-align:left; padding:15px;">
<p style="color:lightgreen; margin:10px">
Realisatie: 

</p>
<p style="color:white; margin:10px">(3) Maak een uitbreiding op het vorige zodat de robot daarna exact een bocht maakt van 90°.(meet de wiel tussenafstand : hoeveel rotaties moet het ene wiel draaien als het andere stilstaat om het voertuig 90° te laten draaien? Maak hiervoor de nodige berekeningen&tekeningen en neem deze op in uw verslag). Let op: Werk steeds met ASYNC!! Verklaar.</p>

<p style="color:white; margin:10px">
Het 90° draaien van de robot zou je ook kunnen nagaan door de ingebouwde gyrosensor te gebruiken. In deze opdracht en in volgende is het draaien op die manier niet toegelaten!! 
</p>

<p style="color:white; margin:10px">
!!! Maak van de tweede actie (bocht) ook een aparte functie met twee parameters. 
Van de tweede functie "bocht" bepaalt het eerste attribuut de draairichting en het tweede het aantal graden die de robot moet draaien. Let wel: naar_links wil zeggen dat het linkerwiel het rotatiepunt is, naar rechts : dan is het rechterwiel het rotatiepunt. Voorbeeld:
</p>
<ul>
<li style="color:red; margin:10px">bocht("naar_links", 90)</li>
<li style="color:red; margin:10px">bocht("naar_rechts", 90)</li>
</ul>
<p style="color:white; margin:10px">
In deze opdracht roep je dus de functies alleen zo aan : rijden("naar_voor", 20) en bocht("naar_links", 90)
</p>

</div>

***

***
<div style="background-color:darkred; text-align:left; vertical-align:left; padding:15px;">
<p style="color:lightgreen; margin:10px">
Realisatie: 

</p>
<p style="color:white; margin:10px">(4) Maak een uitbreiding op vorige zodat de robot een vierkant kan rijden. Maak gebruik van een for-loop waarin de vorige functies worden aangeroepen. </p>


</div>

***

