[English](./USE_CASES.md) · **Polski**

[COVA](../README.pl.md) · [Dyskusje](https://github.com/cova-labs/cova/discussions)

# COVA w praktyce. Przykłady użycia

## W marcu zadziałało. Dlaczego w czerwcu warto zrobić coś innego?

![Marzec i czerwiec. Podobny wykres prowadzi do dwóch różnych diagnoz.](../media/decision-pl.png)

*Scenariusz pokazujący, jak chcemy korzystać z COVA.*

Prowadzisz serwis w kilku językach. W marcu, po zmianie adresów, część wejść z wyszukiwarki prowadziła do niewłaściwych wersji artykułów. Zespół poprawił przekierowania i zapisał, które adresy sprawdził. W czerwcu widzisz podobny spadek ruchu. Osoba, która prowadziła analizę, pracuje już przy innym projekcie.

> **Ty**
>
> Znowu tracimy wejścia z Niemiec. Przypomnij, co wtedy pomogło. Możemy zrobić to samo?

> **Twój asystent z COVA**
>
> W marcu spadły zarówno kliknięcia z wyszukiwarki, jak i wizyty w analityce. Po poprawce oba pomiary wróciły do wcześniejszego poziomu. Tym razem liczba kliknięć pozostaje stabilna. Mniej wizyt widzimy tylko w niemieckiej wersji raportu. Zostawiłbym przekierowania w spokoju. Zacznijmy od sprawdzenia, co zmieniło się w pomiarze wizyt.

Agent zajmujący się analityką odnajduje datę zmiany formularza zgód. Drugi sprawdza na kopii serwisu wejścia z wyrażoną zgodą w dwóch językach. W niemieckiej wersji po zaakceptowaniu ustawień brakuje pierwszego zarejestrowanego wyświetlenia. Po poprawce recenzent sprawdza również odmowę zgody, żeby naprawa pomiaru nie naruszyła wyboru użytkownika.

**Czego zespół powinien się nauczyć?** Przy następnym spadku warto najpierw ustalić, które niezależne źródła go potwierdzają. Marcowa poprawka nadal ma wartość. Teraz wiadomo też, kiedy jej nie stosować.

## Jak przykład kodu ma pomóc w Twoim projekcie?

*Scenariusz programistyczny.* Rozwijasz sklep, do którego kilka hurtowni przesyła stany produktów. W piątek po poprawce importu wraca błąd. Produkt wyprzedany rano wieczorem znów pojawia się jako dostępny. Wszystkie raporty o udanym imporcie są prawdziwe.

Pierwszy przykład w zbiorze wiedzy pokazuje, jak uniknąć dwukrotnego przetworzenia tej samej wiadomości. Asystent powinien sprawdzić, czy to w ogóle ten przypadek. Tutaj wiadomości są różne. Starsza dotarła jako ostatnia.

### Co zmienia pamięć tego sklepu

W dokumentacji jednej hurtowni czas oznacza moment liczenia towaru. Druga wpisuje godzinę wysyłki paczki. Z rozmowy sprzed dwóch miesięcy wynika, że po awarii druga hurtownia wysyła zaległe dane z nową godziną. Uniwersalny przepis „weź ostatni wpis” pozostawia błąd.

Agent ma odszukać przykład rozwiązania pasujący do sposobu oznaczania kolejnych zmian u konkretnego dostawcy. Jeśli kolejności nie da się wiarygodnie odtworzyć, powinien wstrzymać sporną aktualizację i wskazać, czego brakuje.

> **Wniosek, który warto zachować.** Przy kolejnej zmianie importu sprawdź osobno powtórzenie, opóźnienie i korektę starszego stanu. W każdym z tych przypadków dostajesz informację o tym samym produkcie, ale decyzja może być inna.

Dopiero po sprawdzeniu wersji, praw do wykorzystania przykładu i zgodności z projektem agent może zaproponować własną poprawkę. Samo znalezienie kodu nie upoważnia do jego uruchomienia.

## Google Ads i Meta Ads przypisują sobie tę samą sprzedaż

*Przykład pracy zespołu marketingowego.* Po rozbudowie kampanii oba systemy reklamowe pokazują wzrost sprzedaży. Sklep wysłał podobną liczbę paczek jak tydzień wcześniej. Właściciel pyta, który kanał warto rozwijać.

Najłatwiej porównać dwa wykresy. Asystent zagląda jednak do pamięci projektu i znajduje trzy zapisy z różnych rozmów.

- W poniedziałek zmieniliście sposób przypisywania zakupów do kontaktu z reklamą.
- Od środy jedna z integracji wysyła również informacje o zakupach dokonanych po dłuższej przerwie.
- Raport magazynowy pokazuje dzień wysłania przesyłki. Raport sklepu grupuje zamówienia według dnia ich złożenia.

### Co przekazują sobie agenci

Analityk porównuje te same dni i statusy zamówień. Specjalista od pomiaru sprawdza, czy ten sam zakup mógł zostać zgłoszony dwa razy w obrębie jednej platformy. Osobno kontroluje, czy obie platformy przypisują sobie wpływ na jedną transakcję. Trzeci agent sprawdza, czy wnioski utrzymują się po uwzględnieniu anulowań i opóźnień.

> **Odpowiedź dla właściciela.** W obecnych raportach część zakupów pojawia się po obu stronach. Po ujednoliceniu dat wzrost jest mniejszy. Nadal nie wiemy, ile zakupów doszło dzięki reklamie. Przed zmianą strategii proponuję osobno zbadać ten wpływ.

Pamięć zachowuje daty zmian i zakres porównywalnych danych. Gdy kolejny agent będzie raportować wyniki całego kwartału, będzie wiedział, przez którą granicę czasową nie można przejść bez wyjaśnienia.

## Dwie strony walczą o tę samą frazę. Czy połączyć je w jedną?

*Przykład z SEO.* Dwa adresy pojawiają się w wynikach na podobne zapytania. W zeszłym roku po połączeniu kilku takich par ruch się poprawił. Tym razem specjalista proponuje powtórkę w całym serwisie.

W pamięci została ważna uwaga. Poprzednie strony były kopiami powstałymi po imporcie. Dziś jeden adres prowadzi do poradnika doboru części, a drugi do katalogu. Oba dotyczą tego samego urządzenia, lecz odpowiadają na inne pytania.

### Czego szuka każdy z agentów

| Agent | Jak sprawdzi hipotezę |
| --- | --- |
| Analityk wyszukiwania | Porówna zapytania, kraj, urządzenia i adresy docelowe. Oddzieli okres sezonowego skoku od trwałej zmiany. |
| Redaktor | Sprawdzi, na których stronach odwiedzający dowiadują się, jak rozpoznać właściwy wariant, a gdzie szukają części. |
| Recenzent | Poszuka grup zapytań, dla których połączenie stron odebrałoby użytkownikowi najkrótszą drogę do odpowiedzi. |

W tym scenariuszu zespół postanawia zachować oba adresy. Na kopii porządkuje odnośniki z poradnika do odpowiednich kategorii. Weryfikacja obejmie ruch do obu stron i przejścia między nimi. Efekt pozostaje do zmierzenia.

**Co warto zapamiętać?** Dawna poprawka dotyczyła powielonej treści. Przy następnym podobnym wykresie trzeba ustalić, czy strony służą temu samemu celowi. Jeśli agent z góry wie, że ma je scalić, pamięć właśnie zaszkodziła.

[Wszystkie rozdziały](../README.pl.md)
