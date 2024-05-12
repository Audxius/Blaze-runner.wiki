### Svieki atvykę į žaidimo **Blaze runner** wiki!


## Komandos DEA nariai

Žaidimo autoriai Kauno technologijos universiteto, Informatikos inžinerijos, IFIN-2/1 grupės studentai: Donatas Andruška, Audrius Barauskis, Erikas Bijeikis ir Evelina Sakalauskaitė.

## Projekto aprašymas


Blaze runner - tai 2D kovinis veiksmo žaidimas, skirtas vienam žaidėjui. Žaidimo tikslas yra pereiti lygius, siekiant surinkti kuo daugiau taškų ir pagerinti asmeninius rekordus. Šis žaidimas skirtas Windows operacinėms sistemoms.


## Techninis aprašymas


Žaidimas kurtas naudojant atvirojo kodo žaidimų kūrimo variklį „Godot“. Projekto valdymui bei komandos darbui naudota „Jira“, bedravimui „Discord“ platforma.

Pagrindinis projekto techninis reikalavimas - sukurti pilnai veikiantį 2D žaidimą, kuriame žaidėjas galėtų rinkti taškus eliminuodamas skirtingų tipų priešus. Pagrindinės įgyvendintos užduotys:

* Užprogramuota žaidėjo šaudymo sistema
* Užprogramuotas priešų elgėsys 
* Sukurti pagrindinio veikėjo ir priešų dizainai
* Sukurti lygio dizainai bei išplanavimai
* Padaryta sistema, kad išsaugotų ir rodytų surinktus taškus
* Sukurta laiko sistema
* t.t..

Pilnas ir išsamus techninių užduočių sąrašas (backlog) [čia](https://github.com/Audxius/Blaze-runner/wiki/Backlog).

## Architektūra

Paleidus žaidimą, yra sukuriami du objektai: pagrindinio meniu klasės ir globalių kintamųjų klasės. Kadangi įvairūs objektai yra sukuriami ir ištrinami programos vykdymo eigoje, globalių kintamujų klasė yra žaidimo informacijos saugykla, kurią galimą pasiekti iš bet kurio objekto. Globalių kintamųjų klasėje saugoma informacija apie žaidėjo surinktus taškus, turimus ginklus ir jų amuniciją. Šioje klasėje taip pat yra metodai, skirti žaidėjo taškų saugojimui į diską ir užkrovimui iš disko. Pagrindinio meniu klasė atvaizduoja mygtukus, skirtus uždaryti programą arba pradėti žaidimą. 
Paspaudus mygtuką pradėti žaidimą, yra inicializuojama lygio pasirinkimo klasė, kuri atvaizduoja lygių pasirinkimo meniu. Jame paspaudus ant atitinkamo lygio mygtuko, globalių kintamųjų klasėje yra išsaugoma, kurį lygį reikės užkrauti. Taip pat yra vykdoma ginklo pasirinkimo klasė. Ši klasė atvaizduoja meniu, kuriame rodoma, kokius ginklus galima pasirinkti ir kokie jau pasirinkti. Pasirinkus atitinkamą ginklo mygtuką, globalių kintamųjų klasėje pasirinkimas išsaugomas. Paspaudus mygtuką pradėti lygi, yra vykdoma atitinkamo lygio klasė.
Lygyje yra žaidėjo, priešų ir kiti objektai. Žaidėjo klasėje aprašyta jo judėjimo, ginklo pasirinkimo, gyvybės taškų praradimo logika. Šaudimo logika aprašyta konkretaus ginklo klasėje, kadangi kiekvienas ginklas daro skirtingą kiekį žalos ir šaudo kitaip. Priešo klasėje aprašyta žaidėjo sekimo, šaudimo logika. Žaidėjui pasiekus lygio galą yra kviečiamas globalių kintamųjų klasės metodas, skirtas išsaugoti žaidėjo taškus. Taip pat inicializuojama “lygio pabaigos” klasė. Ji, nuskaitydama duomenis iš žaidėjo taškų masyvo, jais užpildo taškų lentelę. Šioje klasėje taip pat aprašyta trijų mygtukų logika: perėjimo į kitą lygį paspaudus ant “eiti į sekantį lygį” mygtuko, pagrindinio meniu užkrovimo ir to pačio lygio perkrovimo.


## Testavimas

![testavimo lentelė](https://github.com/Audxius/Blaze-runner/blob/main/wiki/testavimas2.png)


## Vartotojo dokumentacija

Atsidarius žaidimą, matomas pradinis ekranas.
<img src="https://github.com/Audxius/Blaze-runner/blob/main/wiki/tittlescreen.png" width="700">

Pradiniame ekrane reikia paspausti **Enter** klavišą.


Atlikus prieš tai aprašytus veiksmus atidaromas pagrindinis meniu.
<img src="https://github.com/Audxius/Blaze-runner/blob/main/wiki/menu.png" width="700">

Pagrindiniame meniu galima atlikti šiuos veiksmus:
* Paspauti PLAY mygtuką
* Paspausti EXIT mygtuką, kad išeiti iš žaidimo


Meniu mygtukas PLAY, atidaro žaidimo lygio pasirinkimo langą.
<img src="https://github.com/Audxius/Blaze-runner/blob/main/wiki/selectlevel.png" width="700">

Šiame lange galima pasirinkti žaidimo lygį.


Pasirinkus norimą žaidimo lygį, atidaromas ginklų pasirinkimo meniu.
<img src="https://github.com/Audxius/Blaze-runner/blob/main/wiki/selectedGuns.png" width="700">

Šiame lange, be ginklų pasirinkimo, galima atlikti šiuos veiksmus:
* Grįžti į lygio pasirinkimą 
* Eiti į kitą langą


Paspaudus eiti į kitą langą, atidaromas žaidimo arenos langas
<img src="https://github.com/Audxius/Blaze-runner/blob/main/wiki/start.png" width="700">

Visuose lygiuose galima:
* Paspaudus Esc klavišą sustabdyti žaidimą

Žaidėjo veikėjas:
* juda naudojant WASD klavišus,
* gali pašokti su SPACE klavišu.
* gali iš perkrauti kulkas su R klavišu
* Pasirinkti norimą naudoti ginklą galima skaičių eilėje esančiais klavišais.
(Atkreipkite dėmesį, jog norint pasirinkti ginklą ir jų eiliškumą reikia tai padaryti ginklų pasirinkimo lange.)


# Pagrindinės žaidimo taisyklės

* Veikėjas arenoje gali judėti pirmyn, atgal bei pašokti
* Veikėjas turi nustytą gyvybių skaičių (HP), jei išnaudojamos visas gyvybės veikėjas numiršta ir lygis pradedamas iš naujo
* Skirtingo tipo priešai daro skirtingo dydžio žalą veikėjui
* Veikėjas nužudęs skirtingo tipo priešus gauna tam tikrą skaičių taškų
* Veikėjas žaidime gali naikinti dėžės tipo objektus <img src="https://github.com/Audxius/Blaze-runner/blob/main/wiki/deze.png"  height="72"> ir iš jų gauti: 
* kulkų papildymą <img src="https://github.com/Audxius/Blaze-runner/blob/main/wiki/papildymas.png" height="80">

* gyvybių papildymą <img src="https://github.com/Audxius/Blaze-runner/blob/main/wiki/gyvybiu.png" height="80">


Perėjus lygį rodomas Level Finished langas, kuriame rodoma lentelė, kurioje aprašoma anksčiau surinktų taškų rekordai, lygio perėjimo laikas ir data. Šie rezultatai yra lokalūs, matomi tik jūsų naudojamame įrenginyje ir nėra galimybės juos perkelti į kitą įrenginį.

<img src="https://github.com/Audxius/Blaze-runner/blob/main/wiki/levelFinished.png" width="700">
