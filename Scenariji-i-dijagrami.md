

<!-- 3. -->
<details> 
<summary> UC3 Prijava prirodne nepogode </summary>

| Element | Opis |
| :--- | :--- |
| Redni broj | UC3 |
| Namjena | Prijava i praćenje prirodnih nepogoda |
| Naziv | Prijava prirodne nepogode |
| Opis | Provodi se prijava prirodne nepogode |
| Glavni aktor | Web-aplikacija |
| Sudionik | Korisnik |
| Preduvjeti | Korisnik ima pristup Internetu |
| Početna situacija | / |
| Opis osnovnog tijeka | 1. Korisnik se prijavi u aplikaciju (opcionalno) <br> 2. Korisnik odabire opciju "Nova prijava" <br> 3. Korisnik ispunjava tražene podatke ( Vrsta nepogode (padajući izbornik), lokacija nepogode (ručni unos), kratki opis situacije (ručni unos), fotografije (opcionalno, prijenos sa uređaja), geografske koordinate (opcionalno – lociranje uređaja GPS-om) <br> 4. Korisnik odabire opciju "Pošalji prijavu" <br> 5. Aplikacija zaprima prijavu i sprema podatke u bazu podataka <br> 6. Aplikacija korisniku šalje podatak o statusu prijave i ID prijave u slučaju anonimnog korisnika |
| Parelelne aktivnosti | / |
| Opis mogućih odstupanja (greške u sustavu) | 5. Podaci se pogrešno spremaju u bazu <br> 6.a) Korisniku se dostavlja pogrešan ID prijave <br> 6.b) Korisniku se dostavlja pogrešan status prijave |
| Završetak scenarija | Prijava je zabilježena u bazi podataka i korisniku je omogućeno praćenje statusa prijave |

![image](https://github.com/user-attachments/assets/cff4b28f-5488-49e9-8685-a9fbd587e2b0)
<br>
![image](https://github.com/user-attachments/assets/eec8457e-6bda-4ab3-bc72-31c2a823c8e5)




</details>

<details>
<summary> UC9 Prijava potreba građana </summary>

| Element | Opis |
| :--- | :--- |
| Redni broj | UC9 |
| Namjena | Prijava i praćenje potreba unesrećenih | 
| Naziv | Prijava potreba građana |
| Opis | Provodi se prijava potreba za specifičnom vrstom pomoći |
| Glavni aktor | Korisnik |
| Sudionik | Web aplikacija |
| Preduvjeti | Korisnik ima pristup elektroničkom uređaju spojenom na Internet <br>Korisnik ima profil u aplikaciji |
| Početna situacija | Korisnik je prijavljen u sustav |
| Opis osnovnog tijeka |1.	Korisnik odabire opciju „Zatraži pomoć“ <br>2.	Korisnik iz padajućeg izbornika odabire jednu od opcija: <br>a)	Trebam hranu <br>b)	Trebam smještaj <br>c)	Trebam medicinsku pomoć <br>3.	Korisnik dodaje detaljniji opis svojih potreba (opcionalno) <br>4.	Korisnik šalje podatke aplikaciji <br>5.	Aplikacija sprema podatke u bazu <br>6.	Aplikacija šalje korisniku status njegove prijave |
| Parelelne aktivnosti | /|
| Opis mogućih odstupanja (greške u sustavu) | 5. podaci nisu dobro spremljeni u bazi <br>6. pogreška kod dohvaćanja statusa prijave iz baze podataka |
| Završetak scenarija | Zatražena pomoć spremljena je u bazu. Korisnik može pratiti status prijave |
<!-- slike -->
![image](https://github.com/user-attachments/assets/368d7ba3-4100-4ce0-b4e2-92b39380728c)

<br>
![image](https://github.com/user-attachments/assets/b4225f7f-b85f-4193-afcb-615f2946362d)





</details>