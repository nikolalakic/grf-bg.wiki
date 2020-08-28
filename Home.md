## grf-bg Wiki
Način instaliranja i korišćenja Python3 skripti možeš da vidiš na [linku.](https://github.com/nikolalakic/grf-bg/blob/master/README.md)

### Betonske konstrukcije:
Opis i detalji funkcionisanja skripti iz Betonskih konstrukcija vidi u sledećem [pdf-u.](https://raw.githubusercontent.com/nikolalakic/grf-bg/master/Wiki/detaljifunkcionisanja.pdf)
### Metod konačnih elemenata (MKE):
Wiki je napisan samo za Q4 elemente pri savijanju (12 generalisanih pomeranja) jer je to trenutno moj seminarski rad. Napisaću wiki i za ravanski kada budem imao vremena.
U folderu MKE treba da se nalaze sledeći fajlovi: _Q4SavijanjePodaci.csv_, _Q4Savijanje.py_, _Q4Sredjivanje.ods_, _Q4Knn.csv_, _Q4Pnn.csv_. Prilikom pokretanja skripte kreiraće se još i _Q4_K_matrica.csv_ i Q4qnn.csv.
Zbog brze potrebe da uradim seminarski zadatak nisam olakšao način korišćenja ove skripte. Pokreće se kao i prethodne samo je "težina" u manuelnom formiranju matrice krutosti Knn i vektora čvornog opterećenja Pnn. 
Algoritam je sledeći:
1. U _Q4SavijanjePodaci.csv_ unesi osnovne podatke o sistemu i posmatranom konačnom elementu. Prilikom pokretanja skripte stvoriće se _Q4_K_matrica.csv_ koja sadrži iskodirane elemente krutosti i vektor čvornih sila **za posmatrani konačni element**, otvori _Q4_K_matrica.csv_ i nalepi je podatke u određene kolone u fajlu _Q4Sredjivanje.ods_, ponovi postupak za ostale konačne elemente.
2. Nakon nalepjivanja matrica krutosti i vektora čvornog opterećenja sledi deo kada formiraš matricu krutosti Knn i vektor čvornog opterećenja Pnn, zasad se to radi manuelno. Postojeći Knn i Pnn su šabloni kako treba uneti odgovarajuće matrice, tu nalepi sračunate Knn i Pnn. 
3. Nakon ubacivanja i kodiranja Knn i Pnn samo ponovo pokreni skriptu _Q4Savijanje.py_ i konačno dobijaš nepoznata iskodirana pomeranja qnn koji su prikazani u _Q4qnn.csv_ fajlu.

Postoji način da se potpuno automatizuje postupak, ovo je brzo rešenje za potrebe seminarskog rada.

### Metalne konstrukcije:
Radi se na skripti, za kvalitetan rad je potrebno da se upoznam sa objektno orijentisanim programiranjem.

Sve primedbe i sugestije su dobrodošle na: _nikola@lakic.one_

