[English](./TEAMWORK.md) · **Polski**

[COVA](../README.pl.md) · [Dyskusje](https://github.com/cova-labs/cova/discussions)

# Współpraca agentów

## Jak rozmawiają agenci, kiedy pierwszy trop zawodzi?

**„Po zmianie sklepu raport reklamowy pokazuje więcej zakupów, a magazyn wysyła tyle samo paczek. Ustalcie, skąd ta różnica. Niczego nie zmieniajcie w działającym sklepie”.**

Poniższa rozmowa to scenariusz użycia. Pokazuje, jak chcemy połączyć pamięć projektu, podział zadań, wybudzanie agentów i wzajemną kontrolę.

### Pierwsza odpowiedź okazuje się za prosta

> **Koordynator**
>
> Analityku, porównaj zakupy z zamówieniami. Programisto, sprawdź, co zmieniono przy przenosinach. Zacznijcie równolegle. Recenzent dołączy, gdy pojawi się poprawka.

> **Analityk**
>
> Znalazłem powtórzone numery zamówień. Jestem prawie pewien, że część zakupów liczymy dwukrotnie.

> **Programista**
>
> Chwila. Czy w raporcie są razem oba sklepy? W rozmowie z migracji znalazłem decyzję, żeby każdy zachował własną numerację.

> **Analityk**
>
> Rzeczywiście. Po rozdzieleniu sklepów część powtórzeń znika. Pozostałe dotyczą klientów, którzy po płatności wrócili do potwierdzenia zakupu. Tu są przykłady.

> **Programista**
>
> Odtworzyłem to na kopii. Ponowne wejście zgłaszało zakup drugi raz. Poprawiłem ten przypadek. Można sprawdzać.

W tym momencie zespół ma dwa różne wyjaśnienia. Część podobnych wpisów jest prawidłowa. Pozostałe rzeczywiście zawyżają raport. Gdyby analityk przekazał programiście tylko polecenie „usuń duplikaty”, łatwo byłoby uszkodzić poprawne dane.

## Kiedy do rozmowy dołącza kolejny model

Recenzent dostaje opis błędu, decyzję o osobnej numeracji i wynik próby. Nie trzeba mu kopiować całej rozmowy ani przypominać, po co czekał.

> **Recenzent**
>
> Powrót na potwierdzenie już nie zawyża wyniku, ale pojawił się inny problem. Złożyłem po jednym zamówieniu w dwóch sklepach. Miały ten sam numer. Raport pokazał tylko jedno. Odsyłam poprawkę.

> **Programista**
>
> Uwzględniłem też sklep, z którego pochodzi zamówienie. Dodałem oba przypadki do stałej kontroli.

> **Recenzent**
>
> Jedno zamówienie otwarte ponownie nadal liczy się raz. Dwa różne zamówienia z tym samym numerem dają dwa zakupy. Obie próby przeszły na kopii.

**Co widzi właściciel po powrocie?** Część pozornych duplikatów była prawidłowa. Rzeczywisty błąd udało się odtworzyć. Pierwsza poprawka zaniżała wynik. Druga przeszła obie kontrole. Sklep pozostaje bez zmian, a wdrożenie czeka na decyzję.

[Wszystkie rozdziały](../README.pl.md)
