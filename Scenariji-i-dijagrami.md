<!-- 2. -->
<details>
<summary> UC2 Login i registracija </summary>

| Element | Opis |
| :--- | :--- |
| Redni broj | UC2 |
| Namjena | Omogućavanje prijave korisniku |
| Naziv | Login i registracija |
| Opis | Korisnik se prijavljuje u aplikaciju |
| Glavni aktor | Web-aplikacija |
| Sudionik | Korisnik |
| Preduvjeti | Korisnik ima pristup internetu |
| Početna situacija | / |
| Opis osnovnog tijeka | 1. Korisnik ulazi u sučelje za login <br> 2. Ako želi napraviti novi račun, bira opciju "Registriraj se." <br> 3. Korisnik unosi podatke koji se onda autentificiraju (provjera jedinstvenosti u bazi za registraciju ili provjera postojanja za login) | 
| Parelelne aktivnosti | / |
| Opis mogućih odstupanja (greške u sustavu) | / |
| Završetak scenarija | Korisnik je prijavljen u sustav |
<!-- slike -->

</details>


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

![image](https://github.com/user-attachments/assets/f77c2fcb-178c-41b7-9520-d26ce9882eb8)
<br>
![image](https://github.com/user-attachments/assets/d32bf030-4b01-44de-a8d3-596905d9f8d0)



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
![image](https://github.com/user-attachments/assets/4cd87b20-dd6e-448e-92e0-9e771b579ab5)
<br>
![image](https://github.com/user-attachments/assets/1b06e868-5ef8-4fa8-b5bd-6ea5e89ee9e3)


</details>