## Grid data
Aan de hand van de opgeleverde data kon niet in de eerste instantie een grid gemaakt worden, er miste aardig wat locaties. Daarom moest ik deze locatie gaan berekenen en dit heb ik gedaan door gebruik te maken van de [geolib library](https://github.com/manuelbieh/geolib). Met deze library kan je met latitude en longitude rekenen. Uit deze library heb ik de volgende 2 functies gebruikt 

## geolib.getRhumbLineBearing
Met deze functie kan je de hoek tussen 2 locaties berekenen, de functie verwacht een origin locatie vanwaar hij de hoek moet gaan berekenen en een destination point waarnaartoe hij de hoek moet maken.

## geolib.computeDestinationPoint
Met deze functie kan je een locatie berekenen wanneer je een bearing en een starting point locatie mee geeft. Hij zal een x aantal meter vanaf het start punt op de hoek een nieuwe locatie berekenen en terug geven als lat long.


