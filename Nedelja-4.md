# Ove nedelje sam dodao
* Animaciju poskoka
* Animaciju udarca o neprijatelja
* Plave linije koje idu ka sredini ekrana (linije za ritam)
* Globalni tajmer po kom se svi objekti pomeraju
* Crni kvadratić koji je pokazatelj kada bi igrač trebalo da se pomeri
* Tekst koji prikazuje poene
* Neprijatelje
* Interakcije sa neprijateljima

### Popravio sam
* Animacije da izgledaju prirodnije
* Plave linije (Sada se iscrtavaju po globalnoj promenljivoj i animirane su tako da idu ka sredini ekrana)
* Sklonio sam većinu glutRedisplay()-ova, jer se sada sve računa po globalnoj promenjljivoj
* Broj frejmova koji se prikazivao po sekundi je bio mali pa sam povećao koliko se iscrtavanja dešava po sekundi

Slika 1                    | Slika 2
:-------------------------:|:-------------------------:
![Nedelja 4.1](https://github.com/MATF-RG19/RG37-house-of-the-algorhythm/blob/master/Slike%20i%20gifovi%20projekta/Nedelja4.1.png) | ![Nedelja 4.2](https://github.com/MATF-RG19/RG37-house-of-the-algorhythm/blob/master/Slike%20i%20gifovi%20projekta/Nedelja4.2.png)

Gif1                  | Gif 2     | Gif 3
:------------------:|:-----------:|:--------------:
![Gif 1](https://github.com/MATF-RG19/RG37-house-of-the-algorhythm/blob/master/Slike%20i%20gifovi%20projekta/ubijanje_neprijatelja_i_skakanje_u_ritmu.gif)| ![Gif 2](https://github.com/MATF-RG19/RG37-house-of-the-algorhythm/blob/master/Slike%20i%20gifovi%20projekta/Pomerajuce_Linije)|![Gif 3](https://github.com/MATF-RG19/RG37-house-of-the-algorhythm/blob/master/Slike%20i%20gifovi%20projekta/pomeranje_linija_i_igraca.gif)
# Opis 

### Animacija
Napravio sam dve animacije ove nedelje. Jedna je skakutanje loptice (Gif 3), a druga je udaranje neprijatelja (Gif 1)
Obe su napravljene time što ubacujem globalnu promenljivu animation_timer u sinusnu funkciju,
```
ball_z_position=0.1 + sin(5*animation_timer*pi)/10;
```
gde 0.1 označava početno stanje loptice (izdignuto po z osi za 0.1).

### Bitmape
Prvobitno mi je bio izazov da iscrtavam bitmape, jer radimo u 3D prostoru, a ne u 2D. Tek sam naknadno shvatio da mogu da iscrtavam bitmape u 2D prostoru pa tek onda da nastavim sa radom u 3D. Napravio sam bitmape za oblike koji izgledaju kao linija i kao kvadrat. Animaciju linija sam uradio tako što sam iscrtavao svaku liniju ponaosob i pomerao ih za iste vrednosti s leva na desno i s desna na levo. U trenutku kada stignu u sredinu vratim ih na početak i iznova pomeram. One samo služe kao pokazatelj igraču kada treba da se pomeri tj. u kom trenutku će dobiti pojene ako se pomeri. Interno postoji brojač koji određuje da li se igrač pomerio u pravo vreme ili ne.

### Neprijatelji
Kod neprijatelja sam primenjivao tehnike blendovanja i prozirnosti oblika. Obojio sam ih sve zelenom bojom i stavio alpha koeficijent da bude oko 0.5, taman dovoljno da se vidi da su providni. Napravio sam strukturu koja opisuje neprijatelja. Svi neprijatelji će imati health (života - koliko puta mora da se udari neprijatelj da bi nestao), x i z koordinatu zarad iscrtavanja. Postavio sam random položaje neprijatelja u odnosu na matricu (mogu da se iscrtaju samo na mestima gde je 0 u matrici, tj. nema ništa na tim poljima). Dodata je i interakcija sa neprijateljima. Svaki put kada igrač pokuša da ide na polje neprijatelja desiće se animacija udarca neprijatelja i neprijatelj će izgubiti 1 život. Kada izgubi 2 života neprijatelj će nestati (neće se iscrtavati više).


