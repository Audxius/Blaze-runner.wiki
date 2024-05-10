### Svieki atvykę į žaidimo **Blaze runner** wiki!


## Komandos DEA nariai

Žaidimo autoriai Kauno technologijos universiteto, Informatikos inžinerijos, IFIN-2/1 grupės studentai: Donatas Andruška, Audrius Barauskis, Erikas Bijeikis ir Evelina Sakalauskaitė.

## Projekto aprašymas


Blaze runner - tai 2D kovinis veiksmo žaidimas, skirtas vienam žaidėjui. Žaidimo tikslas yra pereiti lygius, siekiant surinkti kuo daugiau taškų ir pagerinti asmeninius rekordus. Šis žaidimas skirtas 


## Techninis aprašymas


Žaidimas kurtas naudojant atvirojo kodo žaidimų kūrimo variklį „Godot“. Projekto valdymui bei komandos darbui naudota „Jira“, bedravimui „Discord“ platforma.

Pagrindinis projekto techninis reikalavimas - sukurti pilnai veikiantį 2D žaidimą, kuriame žaidėjas galėtų rinkti taškus eliminuodamas skirtingų tipų priešus. Pagrindinės įgyvendintos užduotys:

Meniu su atitinkamais mygtukais: Play, Exit
Lygio pasirinkimo meniu
Ginklų pasirinkimo meniu

Pilnas ir išsamus techninių užduočių sąrašas (backlog) čia.

## Architektūra






## Testavimas




## Vartotojo dokumentacija

Atsidarius žaidimą, matomas pradinis ekranas.

Pradiniame ekrane reikia paspausti Enter klavišą.


Atlikus prieš tai aprašytus veiksmus atidaromas pagrindinis meniu.

Pagrindiniame meniu galima atlikti šiuos veiksmus:
* Paspauti PLAY mygtuką
* Paspausti EXIT mygtuką, kad išeiti iš žaidimo

Meniu mygtukas PLAY, atidaro žaidimo lygio pasirinkimo langą.

Šiame lange galima pasirinkti žaidimo lygį.

Pasirinkus norimą žaidimo lygį, atidaromas ginklų pasirinkimo meniu.


Šiame lange, be ginklų pasirinkimo, galima atlikti šiuos veiksmus:
* Grįžti į lygio pasirinkimą
* Eiti į kitą langą

Paspaudus eiti į kitą langą, atidaromas žaidimo arenos langas

Visuose lygiuose galima:
Paspaudus P klavišą sustabdyti žaidimą

Žaidėjo veikėjas:
* juda naudojant WASD klavišus,
* gali pašokti su SPACE klavišu.

Pasirinkti norimą naudoti ginklą galima skaičių eilėje esančiais klavišais.
(Atkreipkite dėmesį, jog norint pasirinkti ginklą ir jų eiliškumą reikia tai padaryti ginklų pasirinkimo lange.)

# Pagrindinės žaidimo taisyklės

Numirus arba perėjus lygį rodoma Leaderboard, kuriame rodoma anksčiau surinktų taškų kiekis. Šie rezultatai yra lokalūs, matomi tik jūsų naudojamame įrenginyje ir nėra galimybės juos perkelti į kitą įrenginį.
