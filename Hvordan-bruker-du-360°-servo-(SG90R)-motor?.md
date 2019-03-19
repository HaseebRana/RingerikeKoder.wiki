 ###                                Hvordan en 360 servo funker?
![fssfd](https://github.com/HaseebRana/RingerikeKoder/blob/master/bilder/hareVturtle.PNG)
#### illustrasjon av hvordan ulike verdier vil påvirke en servomotor
Speed = Fart,\
Degrees = Vinkel
***

En 360 servo kan rotere med eller mot klokken.\
For å rotere motor med klokken dvs full fart fremover, setter vi verdien til 180.\
Dersom servo motoren skal stoppe, setter vi verdien tilnærmet lik 90.\
For å rotere motor mot klokken, dvs full fart bakover, setter vi verdien til 0.\

***
Om vi ønsker at motoren skal rotere med klokken i en lavere hastighet kan vi under koding sette verdien til et tall mellom 100 og 180. dersom ønsket er en lavere hastighet i motsatt retning kan vi sette en verdi mellom 0 og 80.  
Dette er enkelt illustrert ved bilde over. \

En grei regel å huske på er: jo nærmere verdien er til 90 jo tregere vil servo motoren rotere seg.