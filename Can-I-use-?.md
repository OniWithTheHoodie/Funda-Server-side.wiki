Ik heb onderzoek gedaan met behulp van de website caniuse.com om te zien welke HTML- en CSS-elementen worden ondersteund en welke niet door verschillende browsers.

# HTML

Hier gaan we het hebben over de HTML syntax die ik heb gebruikt of wilde implementeren binnen mijn  project.

# CSS

Hier gaan we het hebben over de CSS syntax die ik heb gebruikt of wilde implementeren binnen mijn  project.

### CSS Nesting

CSS-nesting is een beetje tricky. Het is handig als je jouw code netjes en overzichtelijk wilt hebben, omdat het nesten van selectoren van de parent voor minder herhaling zorgt. Ook heeft het invloed op hoe jouw code geschreven wordt.

CSS-nesting is handig, maar niet alle browsers ondersteunen het. Nieuwere versies doen dat wel, terwijl oudere versies dat niet doen. Internet Explorer ondersteunt het helemaal niet, en veel mobiele browsers doen dat ook niet.

![image](https://github.com/OniWithTheHoodie/Funda-Server-side/assets/144009897/01709959-a5e4-4acf-8c0f-5f81ca138b0e)

**Mogelijke oplossingen ?**

Je kunt Sass installeren met Node en het vervolgens in je server.js importeren. Hiermee kun je CSS nesten, zoals je dat normaal zou doen. Sass compileert de geschreven CSS-syntax naar standaard CSS, dat alle browsers kunnen lezen. Als alternatief kun je CSS schrijven zonder te nesten, totdat andere browsers dit wel ondersteunen


***


### CSS scroll-timeline

Ik zag leuke effecten met scroll-timeline op CodePen, maar het wordt door bijna alle browsers niet ondersteund. De reden hiervoor is dat het nog vrij nieuw is; het is pas in 2022 uitgekomen. Het is hoogstwaarschijnlijk nog in ontwikkeling om het toegankelijk te maken voor andere browsers, net als alle andere tools die eerder zijn uitgebracht.

![image](https://github.com/OniWithTheHoodie/Funda-Server-side/assets/144009897/44888aae-e9c7-4fb5-8dfa-b411cfe012ac)

### Mogelijke oplossingen ?

Ik had opgezocht naar andere alternatieven waar ik misschien wat mee kan doen en het zijn er genoeg opties.

**1. transitions en animations**


![image](https://github.com/OniWithTheHoodie/Funda-Server-side/assets/144009897/a94e96f7-a807-4c96-b267-25c7184607d3)

![image](https://github.com/OniWithTheHoodie/Funda-Server-side/assets/144009897/0042b641-423f-4c84-8d13-fc711b224374)


**2. scroll snap**

![image](https://github.com/OniWithTheHoodie/Funda-Server-side/assets/144009897/03aa653e-b14a-48fc-8380-1015d92db07e)


**3. parallax**

Alleen, zoals je kunt zien, worden deze tools ook niet allemaal ondersteund. Op zich kunnen ze worden gebruikt, maar wat er gebeurt als een browser verouderd is, is dat het effect niet werkt. De browser scrollt dan gewoon met de standaard scroll van de browser zelf.


