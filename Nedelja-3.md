# Ove nedelje sam dodao
* Dodao Spotlight svetlo koje je iznad igraca
* Dodao matricu terena (trenutno n x n matrica koja odgovara poljima terena gde su -1 zidovi,1 igrac, 0 prazna polja i u budcnosti neprijatelji sa 2)
* Onemogucio prolazak kroz zidove
* Dodao animacije igraca 
* Dodao jos jedno osvetljenje (van spotlight-a)
### Popravio sam
* Mnoge probleme sa spotlight svetlom
* Bagove sa animacijom

Slika 1                    | Slika 2
:-------------------------:|:-------------------------:
 ![Nedelja 3.1](https://github.com/MATF-RG19/RG37-house-of-the-algorhythm/blob/master/Slike%20i%20gifovi%20projekta/Nedelja3.1.png) | ![Nedelja 3.2](https://github.com/MATF-RG19/RG37-house-of-the-algorhythm/blob/master/Slike%20i%20gifovi%20projekta/Nedelja3.2.png)



# Opis 
### Spotlight svetlo
Spotlight svetlo je bio najveći izazov ove nedelje. Imao sam mnogo problema koje sam na kraju uspeo da rešim, ali su zahtevale dosta vremena. Prvi problem je bio taj što sam zamenio kockice za jednu skaliranu kocku. Spotlight nije hteo da radi na skaliranu kocku. Na kraju sam pretpostavio da je zbog normala i kako opengl postavlja normale _cube_ objekta na same ivice (to pretpostavljam pošto se spotlight pojavljivao samo kada bih ga pomerio blizu ivice kocke). Na kraju sam vratio vise malih kocki i spotlight je normalno radio. 
Drugi problem kod Spotlight svetla jeste što specularno svetlo nije htelo da mi radi kako treba. Svaki put kad bih uključio igricu spotlight bi mi sijao jarkom plavom, crvenom ili obicnom (belom) svetlošću. Nisam mogao da razumem zašto se program menjao pri svakom uključivanju pa sam samo odlučio da isključim specularnu komponentu.

### Animacija
Igrac je bio u stanju da se pomera u vise pravaca u isto vreme i time se vise nisu  koordinate objekta igrača podudarale sa koordinatam tabele. To sam popravio time što sam ograničio pomeranje igrača sve dok se animacija pomeranja ne završi.
Pored toga, animacija sada po nekoj globalnoj promenljivoj računa koordinate loptice i pomera je do sledeće kocke.

### Matrica
Dodao sam matricu koja ce se koristiti u računanju položaja svih neprijatelja, zidova, igrača i kako interaguju objekti jedni sa drugima.

