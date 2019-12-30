# Ove nedelje sam dodao
* Neprijatelje koji se pomeraju
* Neprijatelji sada povredjuju igraca
* Animacija igraca kada biva povredjen
* Dodao faze gubitka i pobede
* Dodao reset 

### Popravio sam
* Arenu za igru
* UI 

Finalni Izgled                | Gubitak    | Pobeda
:------------------:|:-----------:|:--------------:
![Finalna_faza](https://github.com/MATF-RG19/RG37-house-of-the-algorhythm/blob/master/Slike%20i%20gifovi%20projekta/finalna_faza.gif) | ![Loss](https://github.com/MATF-RG19/RG37-house-of-the-algorhythm/blob/master/Slike%20i%20gifovi%20projekta/gubitak.gif)|![Pobeda](https://github.com/MATF-RG19/RG37-house-of-the-algorhythm/blob/master/Slike%20i%20gifovi%20projekta/pobeda.gif)
# Opis 

### Animacija
Dodao sam animaciju kada neprijatelj udari igraca. Jako je slicna animaciji za pomeranje igraca, jedina razlika je sto nisam smeo da koristim samu animaciju pomeranja, jer bi se zbog nacina na koji sam napisao kod animacije prevremeno prekinule.

### Neprijatelji
Neprijatelji ove nedelje dobijaju aktivniju ulogu. Podelio sam ih na zelen i na plave. Plavi se krecu samo levo ili desno, dok se zeleni krecu samo gore ili dole. Ovo sluzi da igrac lakse ubija neprijatelje i ne gubi zivote pri tome. Svaki put kada neprijatelj skoci on ce proveriti da li skace na igraca. Ako skoci na polje gde je igrac lopta ce uraditi animaciju za primanje udarca i igrac ce izgubiti 1 zivot.

### Faze gubitka i pobede
Kada igrac pobedi sve neprijatelje pobedio je. Svaki put kada neprijtelj "umre" prestanem da ga iscrtavam i podesavam njegovu varijablu deleted na 1, da ga ne bi vise iscrtavao niti razmatrao u for loop-u. Takodje razlog za tom varijablom jeste da ne razmatra vise dodavanje poena igracu svakim for loop-om, jer kada igrac prvi put ubije slime-a zelim da mu dodelim poene u zavisnosti koliki mu je multiplication parametar.
Kada izgubi sve zivote izgubio je. Ne iscrtava se vise lopta, niti je moguce pomerati kameru niti osvetljenje.

### UI
Pomerao sam poene, multiplicator i zivote na vrh ekrana tako da su bolje vidljivi.


