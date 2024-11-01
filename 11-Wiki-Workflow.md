## Wiki Workflow za EasyRent

0. **Inicijalno kloniranje** (za one koji još nisu klonirali EasyRent wiki repozitorij):

   - Pozicionirati se u mapu u kojoj će se klonirati repozitorij.
   - Klonirati wiki repozitorij naredbom:
     ```bash
     git clone https://github.com/fran-galic/EasyRent.wiki.git
     cd EasyRent.wiki
     ```

1. **Ažuriranje lokalne kopije**:

   - Ako je repozitorij već kloniran, prvo povući sve promjene koje su drugi članovi dodali:
     ```bash
     git pull origin master
     ```

2. **Uređivanje sadržaja**:

   - Potrebno je unijeti izmjene u sadržaj wiki stranice. Nakon što su izmjene završene ili je postignut značajan napredak, napraviti commit s opisom promjene:
     ```bash
     git add .
     git commit -m "Opis promjene"
     ```
   - **Napomena**: Preporučuje se redovito raditi commitove tijekom rada, posebno nakon svake značajnije izmjene ili dovršenog dijela, kako bi se osigurao kontinuitet rada i lakše praćenje promjena.

3. **Slanje promjena na remote wiki repozitorij na GitHubu**:
   - Kada su sve izmjene spremne, potrebno je gurnuti ih na remote wiki repozitorij:
     ```bash
     git push origin master
     ```

#### Napomene

- Redovito korištenje `git pull` pomaže da svi članovi imaju najnoviju verziju wiki sadržaja, što olakšava rad u timu.
- Preporučuje se praćenje ovog workflowa i česti commitovi kako bi dokumentacija bila ažurirana i kako bi bilo moguće vratiti se na prethodne verzije u slučaju pogreške.
