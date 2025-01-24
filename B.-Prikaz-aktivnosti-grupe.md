# Dnevnik sastajanja

_**Kontinuirano osvježavanje**_

### 1. sastanak

- **Datum**: 22. listopada 2024.
- **Prisustvovali**: Biloglav Jakov, Brzak Karlo, Dujmić Ivan, Džanija Ivan, Galić Fran, Hrupelj Vilim, Kukić Matija Luka
- **Teme sastanka**:
  - **Sastanci**:
    - Sljedeći tjedan sastanak uživo, dogovor po potrebi.
    - Utorkom u 13:00.
    - Svaki član treba ukratko objasniti što je napravio.
  - **Uloge**:
    - **Baza podataka**: Vilim
    - **Frontend**: Jakov, Fran
    - **Backend**: Karlo, Ivan Dujmić, Ivan Džanija
    - **DevOps**: Matija (praćenje commitova, verzioniranje, rješavanje konflikata, GitHub poslovi)
    - **Dokumentacija**: Matija (zajednička), svaki član za svoj dio
  - **Tehnologije**:
    - **Backend**: Python (Django)
    - **Frontend**: Next.js, React
    - **Baza podataka**: PostgreSQL
  - **Prvi zadaci**:
    - SVI naučiti Git i GitHub:
      1. Prijava (ulogiraš se)
      2. Pullaš promjene
      3. Otvaraš novu granu
      4. Radiš promjene i commitaš kada napraviš značajan dio
      5. Pushanje i otvaranje pull requesta kada završiš značajan dio
      6. Matija provjerava i upravlja.
    - Razrada specifikacija aplikacije (za prezentaciju).
    - Skica u Figmi (Ivan Dujmić).
    - Prezentacija (Fran).
    - Drugi tjedan učiti tehnologije.
    - Bolje specificirati aplikaciju drugi tjedan.
  - **Specifikacije aplikacije**:
    - **Uloge**:
      - Gost
      - Korisnik
      - Prodajna kuća
      - Admin
    - **Register**:
      - Za korisnika
      - Za kuću
    - **Login**
    - **Home page**:
      - Najpopularniji
      - Pretraživanje
    - **Listing page**
    - **Profil**:
      - Pregled
      - Uređivanje
    - **Car page**:
      - Unos novog automobila
      - Informacije o automobilu
    - **Stranica kuće**:
      - Ivan će dodatno specificirati dok radi u Figmi.

### 2. sastanak

- **Datum**: 29. listopada 2024.
- **Trajanje**: 5 sati
- **Prisustvovali**: Biloglav Jakov, Brzak Karlo, Dujmić Ivan, Džanija Ivan, Galić Fran, Hrupelj Vilim, Kukić Matija Luka

#### Teme sastanka:

- **Uvod**:

  - Kratko predstavljanje sastanka i potvrđivanje dnevnog reda.
  - Odabir zapisničara.

- **Sljedeći sastanak**:

  - Dogovor o sljedećem sastanku u utorak u 13:00 (predviđeno kraće trajanje).

- **Izvještaj o napretku**:

  - Svaki član tima iznosi kratki pregled rada do sada te planove do kraja tjedna.
  - Fokus na učenje novih tehnologija i korištenje Git-a i GitHub-a, uz savjete i pomoć po potrebi.

- **Zadaci za ovaj tjedan**:

  - Učenje novih tehnologija koje su relevantne za projekt.
  - Pisanje 4. poglavlja dokumentacije (zadužen Matija).
  - Razrada GitHub workflowa kako bi se definirali jasni koraci za commit i praćenje verzija.
  - Razrada arhitekture sustava

- **Rad na arhitekturi sustava**:

  - Razmotreni su glavni funkcionalni dijelovi aplikacije, uključujući:
    - **Home page**: Elementi poput kontaktiranja admina, prozora za prijavu/registraciju, i pretrage automobila prema lokaciji, datumu i vremenu.
    - **Register/Login**: Opcije registracije za korisnike i kompanije, uz različite zahtjeve za svaki tip korisnika (npr. broj vozačke dozvole za korisnike).
    - **Listing page**: Prikaz automobila s filterima za sjedala, vrstu vozila, cijenu i druge parametre.
    - **Profil korisnika**: Mogućnosti pregleda, uređivanja profila i praćenja rezervacija.
    - **Profil kompanije**: Više tabova za pregled i upravljanje vozilima, pregled zarade, lokacija i recenzija.
    - **Stranica automobila**: Detalji o pojedinom vozilu, uključujući mogućnost rezervacije, pregled recenzija i statistike o korištenju.
    - **Admin panel**: Upravljanje korisnicima i kompanijama, moderiranje recenzija i izvještaja, pristup statistikama cijele stranice.

- **Zaključak i zadaci do sljedećeg sastanka**:
  - Svi članovi dokumentiraju svoj rad i unose broj sati uloženih u zadatke.
  - Svaki član zadužen je za kontinuirano ažuriranje dokumentacije.
  - Priprema za sljedeći sastanak:
    - Razrada prvih dijelova aplikacije.
    - Završavanje ostalih poglavlja dokumentacije.
    - Dovršetak GitHub workflowa.

### 3. sastanak

- **Datum**: 5. studenoga 2024.
- **Trajanje**: 2 sata
- **Prisustvovali**: Biloglav Jakov, Brzak Karlo, Dujmić Ivan, Džanija Ivan, Galić Fran, Hrupelj Vilim

#### Teme sastanka:

- **Uvod:**

  - Kratko predstavljanje sastanka i potvrđivanje dnevnog reda.
  - Odabir zapisničara.
  - Potvrđeno da će svi dogovori oko koda i razvoja projekta biti na GitHubu osim kada raspravljamo o arhitekturi sustava (diskusije o arhitekturi odvijat će se uživo).
  - Dogovoreno je da se službena dokumentacija piše na hrvatskom jeziku, dok se razvoj sustava provodi na engleskom jeziku.

- **Sljedeći sastanak:**

  - Dogovoren je sljedeći sastanak za utorak u 13:00 (važan finalni sastanak).

- **Izvještaj o napretku:**

  - Svaki član tima je izvijestio o dosadašnjem radu:
    - **Jakov:** Učio React i Next.js (uključujući React hooks i Chakra UI).
    - **Karlo Brzak:** Izradio početne UML dijagrame, te učio backend.
    - **Vilim:** Izradio shemu baze podataka, opis baze te dodatno poboljšao strukturu.
    - **Ivan Dujmić:** Popravio dizajn u Figmi i uveo GitHub Project za tim.
    - **Fran Galić:** Razvio GitHub workflow, dopunio dokumentaciju i organizirao sastanak.
    - **Matija:** Radio na dokumentaciji.
    - **Ivan Džanija:** Učio backend.

- **Zajednički pregled tema i objašnjenja:**

  - **Fran:** Prikazao gdje je napisao wiki i Project Workflow na GitHubu, objasnio svrhu i način korištenja.
  - **Ivan:** Prikazao izmjene na Figma dizajnu i predstavio GitHub Project za upravljanje zadacima.
  - **Vilim:** Objasnio dizajn baze podataka i funkcionalnosti koje podržava. Diskutirano je treba li dodati još poboljšanja ili izmjena.

- **Upoznavanje tima s krajnim rokom za 1. ciklus i očekivanjima projekta:**

  - **Rok za predaju:** Petak, 15. 11. 2024.
  - **Zadaci do tada:**
    - Dovršiti 1., 2. i 4. poglavlje dokumentacije s UML dijagramima.
    - Izraditi 5. poglavlje dokumentacije - razrada arhitekture sustava.
    - Implementirati osnovne funkcionalnosti:
      1. Login i register (za korisnika).
      2. Prikaz različitih automobila za korisnika i gosta (diskusija oko ovog prijedloga).
    - Postaviti početnu verziju stranice na deployment platformu (dogovoriti tko će se time baviti).
    - Prokomentirati podjelu zadataka i organizirati rad (tko radi što i do kada).

- **Diskusija:**

  - **Pitanja za raspravu:**
    - Kako ćemo povezati bazu podataka s frontendom i backendom?
    - Trebamo li bazu unaprijed popuniti početnim podacima?
    - Koji su koraci za deployment cijelog sustava?
    - Tko će se baviti deploymentom i drugim povezanim zadacima?
    - Ima li još nešto važno što trebamo uzeti u obzir?

- **Definiranje konačnih zadataka do sljedećeg sastanka:**

  - **Matija:** Dovršiti poglavlja 1., 2. i 4. dokumentacije. Sve mora biti precizno i detaljno razrađeno.
  - **Fran i Jakov:** Izraditi front-end za Home Page i stranice za prijavu i registraciju te uskladiti projektne pakete kako bi svi koristili iste biblioteke i alate.
  - **Backend tim (Ivan Džanija, Ivan Dujmić, Karlo Brzak):** Implementirati funkcionalnosti za login i register koristeći OAuth2.0, omogućiti dohvat podataka o vozilima za front-end te uspostaviti projekt s usklađenim paketima i dev alatima. Također istražiti mogućnosti povezivanja s bazom podataka.
  - **Vilim:** Dovršiti bazu podataka, istražiti načine za punjenje baze početnim podacima, istražiti opcije za deployment baze i dopuniti sigurnosne postavke.

### 4. sastanak

- **Datum i vrijeme**: 5. studenoga 2024., 13:00
- **Mjesto**: FER
- **Zapisničar**: Fran Galić

#### Agenda:

1. **Uvod**

   - Predstavljanje dnevnog reda sastanka.
   - Odabir zapisničara.

2. **Ključne točke do petka – Rasprava i dogovor**

   - **Finalni zadaci koji moraju biti dovršeni do petka**:
     - **Dokumentacija**: Dovršiti poglavlja 1., 2. i 4. do sljedećeg sastanka (zadužen: Matija).
     - **Frontend - Register i Login stranica**: Završiti registraciju i prijavu korisnika (zadužen: Jakov).
     - **Backend - API endpointi**: Izraditi API za registraciju, prijavu, popis "Top Rated" i "Best Value" automobila (zadužen: Backend tim).
     - **Baza podataka**: Unijeti početne podatke (zadužen: Backend tim).
     - **Povezivanje frontenda i backenda**: Usuglasiti elemente frontenda i backenda te po potrebi prilagoditi sadržaj (zaduženi: Fran i Jakov - frontend; netko iz backend tima - backend).
     - **Čišćenje i organizacija koda**: Organizirati i očistiti kod za bolju preglednost (zaduženi: svi članovi tima).
     - **Deployment**: Postaviti početnu verziju stranice u produkciju (zadužen: član backend tima).
     - **Opis arhitekture sustava**: Dokumentirati arhitekturu sustava (zadužen: član backend tima).
     - **Shema baze podataka**: Ažurirati shemu baze i dokumentaciju na wiki stranici (zadužen: Vilim).
     - **Priprema prezentacije za petak**: Fran i svaki član tima priprema prezentaciju svojih dijelova projekta.

3. **Razvoj aplikacije**

   - **Frontend**:
     - Završiti cijeli frontend:
       - Home page za registriranog korisnika.
       - Stranica za gosta.
       - Defaultna stranica za autokuću.
       - Stranice za registraciju i prijavu korisnika.
   - **Backend**:
     - Osigurati API točke za registraciju i login.
     - Implementirati OAuth2.0 za prijavu putem Google-a.
     - Definirati zahtjeve i odgovor tijekom autentifikacije.
     - Implementirati API-je za dohvat podataka "Top Rated" i "Best Value" automobila za frontend.
   - **Povezivanje frontend-a s backend-om**:
     - Omogućiti razmjenu podataka i prilagoditi elemente po potrebi.
   - **Baza podataka**:
     - Dodati inicijalne podatke u bazu (npr. automobili).
     - Ažurirati shemu baze i dokumentaciju.
   - **Deployment**:
     - Deployati frontend, backend i bazu podataka.

4. **Dokumentacija**

   - **Poglavlja 1., 2. i 4.**:
     - Detaljno razraditi i dodati dijagrame.
   - **Arhitektura sustava (Poglavlje 5)**:
     - Prilagoditi shemu baze i ažurirati opise.

5. **Završni zadaci i priprema za demonstraciju**

   - Razraditi prezentaciju stranice i definirati uloge svakog člana.
   - Razmisliti o prikazu funkcionalnosti i modula asistentu.

### 5. sastanak

- **Datum i vrijeme**: 12. studenoga 2024., 13:00
- **Mjesto**: FER
- **Zapisničar**: Fran Galić

#### Agenda i zapisnik:

1. **Uvod**

   - Sastanak je trajao kraće nego obično. Glavna tema bila je pregled napretka i definiranje daljnjih koraka.

2. **Pregled napretka**

   - Prošli smo što je sve do sada napravljeno i koji su dijelovi još uvijek u radu.

3. **Zadaci i dogovori**

   **Backend tim**:

   - Rješavanje postojećih bugova vezanih za sigurnost.
   - Osigurati da login i registracija rade ispravno.
   - Podaci se moraju slati frontend timu na odgovarajući način.

   **Frontend tim**:

   - Popraviti i očistiti dosadašnji kod.
   - Razlomiti veće dijelove koda u komponente radi bolje organizacije.
   - Zajedno s backend timom raditi na ispravnom funkcioniranju login i register funkcionalnosti.
   - Urediti pristup korisnicima tako da svaki korisnik može pristupiti samo stranicama za koje ima odgovarajuće ovlasti.

   **Promjene u zaduženjima**:

   - Vilim Hrupelj prelazi iz baze podataka na frontend tim.
   - Kukić, uz dosadašnje zadatke vezane za dokumentaciju, započinje s upoznavanjem backend sustava i pomagati će backend timu.

4. **Dogovor za sljedeći tjedan**
   - Početak intenzivnijeg rada na projektima.
   - Na sljedećem sastanku definirati sve preostale zadatke i detaljno planirati daljnje korake.

# Tablica aktivnosti

## Upute za korištenje tablice aktivnosti

- Svaka aktivnost je navedena u lijevom stupcu.
- Članovi tima su navedeni u zaglavlju kolona.
- U odgovarajuću ćeliju upisujete **broj sati** koji ste uložili u rad na određenoj aktivnosti.
- Ako niste radili na nekoj aktivnosti, ostavite ćeliju praznom.
- Tablicu redovito ažurirajte i dodajte nove aktivnosti po potrebi.
- Nakon što popunite tablicu, spremite promjene i pushajte ih na GitHub wiki.

_**Kontinuirano osvježavanje**_

| Aktivnost                        | Fran Galić | Jakov Biloglav | Karlo Brzak | Ivan Dujmić | Ivan Džanija | Vilim Hrupelj | Matija Kukić |
| -------------------------------- | :--------: | :------------: | :---------: | :---------: | :----------: | :-----------: | :----------: |
| Upravljanje projektom            |     20     |                |             |      4      |              |               |              |
| Opis projektnog zadatka          |     4      |                |             |             |              |               |      5       |
| Funkcionalni zahtjevi            |     2      |                |             |             |              |               |      8       |
| Opis pojedinih obrazaca          |            |                |     0.5     |             |              |               |      10      |
| Dijagram obrazaca                |            |                |      3      |             |              |               |      3       |
| Sekvencijski dijagrami           |            |                |      5      |             |              |               |      2       |
| Opis ostalih zahtjeva            |            |                |             |             |              |               |              |
| Arhitektura i dizajn sustava     |     8      |       6        |      1      |     28      |              |               |              |
| Baza podataka                    |            |                |             |     20      |              |      11       |      3       |
| Dijagram razreda                 |            |                |      5      |             |              |       3       |              |
| Dijagram stanja                  |            |                |             |             |      5       |               |              |
| Dijagram aktivnosti              |            |                |      2      |             |              |               |              |
| Dijagram komponenti              |            |                |             |      3      |              |       3       |              |
| Korištene tehnologije i alati    |     1      |       5        |      4      |      6      |      5       |               |      3       |
| Ispitivanje programskog rješenja |            |       3        |      5      |     20      |      25      |               |      10      |
| Dijagram razmještaja             |            |                |             |      1      |              |               |              |
| Upute za puštanje u pogon        |            |                |             |      2      |              |               |      1       |
| Dnevnik sastajanja               |     2      |                |             |      2      |              |               |              |
| Zaključak i budući rad           |     2      |                |             |             |              |               |              |
| Popis literature                 |            |                |             |      1      |              |               |              |
| Izrada početne stranice          |     6      |       3        |             |             |              |               |              |
| Izrada baze podataka             |            |                |             |      2      |              |       8       |      3       |
| Spajanje s bazom podataka        |            |                |      5      |      2      |      10      |       5       |              |
| Backend                          |            |                |     70      |     90      |     100      |               |      70      |
| Frontend                         |    120     |       10       |             |      2      |              |      35       |              |

# Dijagrami pregleda promjena

U nastavku su prikazani dijagrami preuzeti iz GitHub Contributors stranice.

## Commits Over Time

![Commits Over Time](docs/images/Commits%20over%20time.png)

## Ivan-Dujmic's Commits

![Ivan-Dujmic's Commits](docs/images/Ivan-Dujmic's%20Commits.png)

## IvanDzanija's Commits

![IvanDzanija's Commits](docs/images/IvanDzanija's%20Commits.png)

## fran-galic's Commits

![fran-galic's Commits](docs/images/fran-galic's%20Commits.png)

## jakov-bilo's Commits

![jakov-bilo's Commits](docs/images/jakov-bilo's%20Commits.png)

## karlo-brzak-fer's Commits

![karlo-brzak-fer's Commits](docs/images/karlo-brzak-fer's%20Commits.png)

## Matija-Kukic's Commits

![Matija-Kukic's Commits](docs/images/Matija-Kukic's%20Commits.png)

## vilim-hrupelj's Commits

![vilim-hrupelj's Commits](docs/images/vilim-hrupelj's%20Commits.png)

# Ključni izazovi i rješenja

## Zaključno

Tijekom izrade projekta, tim se suočio s nizom izazova koji su utjecali na dinamiku razvoja i organizaciju rada. Unatoč poteškoćama, kroz zajednički trud i prilagodbu strategija, projekt je uspješno doveden do završne faze.

### Opis izazova

Glavni izazovi koji su prepoznati tijekom rada na projektu uključuju:

- **Kašnjenje u razvoju** – Nedostatak iskustva u radu s novim tehnologijama poput **Reacta, Next.jsa** i **Djangoa** rezultirao je sporijim napretkom. Paralelno izvođenje drugih akademskih obaveza također je otežalo usredotočenost isključivo na ovaj projekt. Broj svojstava koji smo si odredili je bio prevelik za količinu vremena i veličinu tima.
- **Tehnički problemi** – Tim se susreo s poteškoćama prilikom povezivanja frontenda i backenda, konfiguracije cloud deploymenta te integracije vanjskih servisa kao što su **Google Maps API** i **Stripe** sustav plaćanja.
- **Timska organizacija** – Koordinacija rada i jasno definiranje zadataka predstavljali su izazov, pri čemu je bilo potrebno uskladiti rad svih članova kako bi se izbjegli konflikti u radu na različitim dijelovima sustava.
- **Dokumentacija** – Osiguravanje kvalitetne i jasne dokumentacije bilo je ključno za razumijevanje projekta, kako unutar tima, tako i za buduće sudionike projekta.
- **Motivacija tima** – Održavanje radne discipline i timskog duha bilo je ključno, ali zahtjevno u periodima kada su se pojavili problemi ili nepredviđene poteškoće.

### Rješenja i naučene lekcije

Kako bi se prevladali ovi izazovi, primijenjena su sljedeća rješenja:

- **Jasno definiranje plana rada** – Kao voditelj tima, preuzeo sam odgovornost za postavljanje jasne vizije i smjera razvoja kako bi svaki član imao jasan uvid u konačni cilj projekta.
- **Redovita komunikacija i nadzor** – Uspostavljeni su redoviti sastanci i praćenje napretka kroz česte provjere statusa zadataka, što je omogućilo pravovremeno prepoznavanje problema i njihovo rješavanje.
- **Tehnička rješenja** – Problemi s deploymentom riješeni su korištenjem **Vercela** za frontend i **Rendera** za backend. Izazovi vezani uz integraciju vanjskih servisa riješeni su proučavanjem službene dokumentacije i testiranjem.
- **Bolja raspodjela zadataka** – Iako je bilo prostora za poboljšanja u upravljanju zadacima, zadaci su s vremenom bolje usklađeni prema znanjima i vještinama pojedinih članova.
- **Timski duh i motivacija** – Kao voditelj projekta, shvatio sam da je jedan od ključnih zadataka motivirati tim i stvoriti radnu atmosferu u kojoj će se svi osjećati uključeno i imati jasnu sliku o svojoj ulozi u projektu.
- **Kvalitetniji kod** – Iako nije bilo dovoljno vremena za optimizaciju u potpunosti, nastojalo se održati modularnost i čitljivost koda kako bi bio što jednostavniji za buduće nadogradnje.
- **Određivanje zadatka** - Bolje odrediti očekivana svojstva projekta prema predviđenom vremenu i prethodnim znanjima tima.

### Zaključak

Projekt je omogućio stjecanje novih znanja i iskustava, kako tehničkih tako i organizacijskih. Tim je kroz rad usvojio važnost dobre komunikacije, jasnog definiranja ciljeva i pravovremenog rješavanja problema.

Ako bi se projekt razvijao za stvarnu industrijsku upotrebu, bilo bi potrebno:

- Optimizirati performanse i sigurnost aplikacije,
- Poboljšati modularnost i fleksibilnost koda,
- Razraditi naprednije funkcionalnosti koje bi aplikaciju učinile konkurentnijom na tržištu.

Funkcionalnost koja nije implementirana u aplikaciji je **sustav komunikacije između korisnika i kompanija (chat)**, koji zbog vremenskih ograničenja nije bio moguće realizirati.

Kao voditelj projekta, smatram da smo ostvarili zadane ciljeve u skladu s fakultetskim zahtjevima te da je tim pokazao iznimnu sposobnost u prilagodbi i učenju. Iako bi daljnji razvoj projekta zahtijevao dodatne resurse i angažman, trenutačni rezultat predstavlja solidnu osnovu za buduće nadogradnje. Timski rad i međusobna podrška pokazali su se ključnima za uspješan završetak projekta.
