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
| Sudionik |  Korisnik |
| Preduvjeti | Korisnik ima pristup internetu |
| Početna Situacija | Korisnik je u aplikaciji i neregistriran |
| Opis osnovnog tijeka | 1. Korisnik ulazi u sučelje za prijavu <br> 2. Ako želi napraviti novi račun, bira opciju "Registriraj se." <br> 3. Korisnik unosi podatke koji se onda autentificiraju (provjera jedinstevnosti u bazi za registraciju ili provjera postojanja za login) <br> 4.a) Pri uspješnoj prijavi, korisnik pristupa aplikaciji <br> 4.b) Pri neuspješnoj prijavi, korisnik se vraća na sučelje za prijavu. |
| Parelelne aktivnosti | / |
| Opis mogućih odstupanja (greške u sustavu) | / | 
| Završetak scenarija | Korisnik je prijavljen u sustav |
<!-- slike -->
![image](https://github.com/user-attachments/assets/e8cfef17-79c6-4254-9bd7-5adb67320c8c)
![image](https://github.com/user-attachments/assets/8fbf598d-67b9-45cd-ae56-0023be04ac9b)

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

![image](https://github.com/user-attachments/assets/cff4b28f-5488-49e9-8685-a9fbd587e2b0)
<br>
![image](https://github.com/user-attachments/assets/eec8457e-6bda-4ab3-bc72-31c2a823c8e5)

</details>

<!-- 5 -->
<details>
<summary> UC5 Praćenje statusa prijavljenih nepogoda </summary>

| Element | Opis |
| :--- | :--- |
| Redni broj | UC5 | 
| Namjena | Omogućiti praćenje statusa prijavljenih nepogoda korisniku |
| Naziv | Status prijavljene nepogode |
| Opis | Korisnik vidi ažuriran status nepogode koje je prijavio |
| Glavni aktor | Web-aplikacija |
| Sudionik | Korisnik |
| Preduvjeti | Korisnik ima pristup internetu |
| Početna Situacija | Korisnik je prijavio prirodnu nepogodu u aplikaciji |
| Opis osnovnog tijeka | 1. Korisnik odabire vidjeti status nepogode koju je prijavio 2. Dohvaćanje najnovijih podataka o nepogodi iz baze                                                                                                 3. Aplikacija prikazuje najnovije informacije o traženoj nepogodi|
| Parelelne aktivnosti | / |
| Opis mogućih odstupanja (greške u sustavu) | Dohvat i prikaz pogrešnih informacija iz baze podataka |
| Završetak scenarija | Korisnik vidi najnoviji status nepogode koju je prijavio |
<!-- slike -->

![image](https://github.com/user-attachments/assets/c2bfeb0c-81b4-4b5d-a9d8-4cf1efb7c97e)
![image](https://github.com/user-attachments/assets/e6930284-8819-4380-a06e-ef68e9892ffd)

</details> 

<!-- 6. -->
<details>
<summary> UC6 Pristup informacijama za građane </summary>

| Element | Opis |
| :--- | :--- |
| Redni broj | UC6 |
| Namjena | Omogućiti pristup informacijama |
| Naziv | Pristup informacijama za građane |
| Opis | Aplikacija građanima omogućuje pristup važnim informacijama |
| Glavni aktor | Web-aplikacija |
| Sudionik | Korisnik |
| Preduvjeti | / |
| Početna Situacija | Korisnik je u aplikaciji |
| Opis osnovnog tijeka | 1. Korisnik odabire izbornik “Informacije” <br> 2. Korisnik bira kategoriju koja ga zanima od ponuđenih (sigurnosne mjere, skloništa i resursi u blizini) 2.1. Ako korisnik odabere lokacije skloništa ili resursa, aplikacija pristupa lokaciji korisnika, te iz baze podataka pristupa informacijama ovisno o regiji (grad/županija) |
| Parelelne aktivnosti | / |
| Opis mogućih odstupanja (greške u sustavu) | 2.1 problemi pristupa lokaciji |
| Završetak scenarija | Korisnik dobija informacije |
<!-- slike -->
![image](https://github.com/user-attachments/assets/741087a3-0b2b-4df3-aadc-1af95800c125)
![image](https://github.com/user-attachments/assets/2d4288e0-2155-4340-acef-bf5d9b6dcd2f)

</details>


<!-- 9 -->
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

<!-- 16 -->
<details>
<summary> UC16 Promjena statusa prijavljene nepogode </summary>

| Element | Opis |
| :--- | :--- |
| Redni broj | UC16 |
| Namjena | Mijenjanje statusa prijavljenih nepogoda |
| Naziv | Promjena statusa prijave |
| Opis | Administrator ima mogućnost promjenit status određene prijave|
| Glavni aktor | Web-aplikacija|
| Sudionik | Administrator|
| Preduvjeti | Pristup internetu|
| Početna Situacija | Korisnik je prijavio novu prirodnu nepogodu|
| Opis osnovnog tijeka | Administrator uzima podatke iz baze podataka o prirodnoj nepogodi koja je označena kao da treba provjeru. Provjerava ispravnost danih podataka te na temelju toga prihvaća ili odbija prijavu. Status prijave se ažurira u bazi podataka.|
| Parelelne aktivnosti | / |
| Opis mogućih odstupanja (greške u sustavu) | Podatci nisu dobro spremljeni i/ili dohvaćeni u bazi podataka|
| Završetak scenarija |Ažuriran status nepogode koju je korisnik prijavio u aplikaciji|
<!-- slike -->
![image](https://github.com/user-attachments/assets/69815447-b666-4e96-8ca1-ec6c990b5e0f)
![image](https://github.com/user-attachments/assets/f254afe7-8076-466d-90c6-5f342e363781)

</details> 







