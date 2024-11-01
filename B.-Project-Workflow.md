### Project Workflow za EasyRent

0. **Inicijalno kloniranje repozitorija**:

   - Ako još nemate klonirani repozitorij, klonirajte ga na svoju lokalnu mašinu.
   - Koristite HTTP ili SSH, ovisno o preferencijama:
     ```bash
     git clone https://github.com/fran-galic/EasyRent.git
     ```
     ili
     ```bash
     git clone git@github.com:fran-galic/EasyRent.git
     ```

1. **Ažuriranje lokalne kopije s glavnom (Main) granom**:

   - Prije nego što započnete novi zadatak, potrebno je povući najnovije promjene iz glavne grane (Main) kako biste osigurali da radite na najaktualnijoj verziji projekta:
     ```bash
     git pull origin main
     ```

2. **Kreiranje nove lokalne grane za specifičan zadatak ili feature**:

   - Nakon ažuriranja lokalne kopije, kreirajte novu lokalnu granu za specifičan zadatak (npr. dodavanje featurea ili ispravak bugova):
     ```bash
     git checkout -b naziv_grane
     ```
   - Ova naredba također automatski prebacuje na novu granu. Ako grana već postoji, možete se prebaciti na nju pomoću:
     ```bash
     git checkout naziv_grane
     ```

3. **Rad na svojoj grani**:

   - Radite na svojoj grani i pravite redovite commitove kada god završite dio rada koji funkcionira i s kojim ste zadovoljni. Svaka commit poruka treba jasno opisivati promjene:
     ```bash
     git add .
     git commit -m "Detaljan opis izmjene"
     ```

4. **Periodično ažuriranje s glavnom granom (Main)**:

   - Povremeno povucite promjene iz glavne grane u svoju granu kako biste osigurali da vaša grana ostane sinkronizirana s najnovijim izmjenama. Ovo je posebno korisno u dužem radu, jer smanjuje šanse za konflikte:
     ```bash
     git pull origin main
     ```

5. **Pushing promjena na remote repozitorij**:

   - Kada ste zadovoljni promjenama na svojoj grani, pushajte **samo tu granu** na remote repozitorij na GitHubu:
     ```bash
     git push origin naziv_grane
     ```

6. **Otvaranje Pull Requesta (PR) za spajanje u Main granu**:

   - Na GitHubu otvorite Pull Request između svoje grane i glavne (Main) grane. U opisu PR-a navedite sve bitne informacije o promjenama koje ste napravili.
   - **Dodjela za pregled (Review)**: Postavite Matiju Kukića kao recenzenta (reviewer), ili dodajte kolegu koji radi na tom dijelu projekta. Primjerice:
     - Fran može označiti Jakova za frontend review.
     - Backend tim (Ivan Dujmić, Karlo Brzak, Ivan Džanija) može dodijeliti PR kolegi iz backend tima ili Matiji za završni pregled.

7. **Pregled i odobrenje PR-a**:

   - Nakon pregleda i odobrenja PR-a, promjene se spajaju u glavnu granu (Main). Osoba koja je odobrila PR također može riješiti eventualne konflikte tijekom spajanja.

8. **Brisanje stare grane (ako više nije potrebna)**:

   - Kada je PR spojen, GitHub nudi opciju brisanja spojenih grana. Preporučuje se brisanje grane koja više nije potrebna kako bi se održao red u repozitoriju.

9. **Ponovno kreiranje grana po potrebi**:
   - Za svaku novu funkcionalnost ili ispravak kreirajte novu granu prema gore navedenim koracima, osiguravajući da uvijek radite na ažuriranoj verziji glavne grane (Main).

---

### Dodatne Napomene

- **Radite commitove često**: Svaki značajniji napredak treba biti zabilježen u commitu s jasnom i opisnom porukom.
- **Ažuriranje s Main grane**: Nije potrebno povlačiti promjene s drugih grana koje nisu spojene u Main, osim ako imate specifične upute da ih koristite.
- **Sinkronizacija grane s Main-om**: Redovito pullajte promjene iz glavne grane dok radite na svojoj grani kako biste izbjegli konflikte pri spajanju.

---

Ovaj workflow strukturiran je tako da osigura glatku suradnju i jasan pregled promjena u projektu **EasyRent**, dok istovremeno održava urednost u glavnoj grani (Main).
