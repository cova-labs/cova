![COVA · Nowy agent. Ten sam projekt.](./media/cova-pl.png)

[English](./README.md) · **Polski**

<a name="cova-start"></a>

# COVA · Prywatna pamięć dla Twojego AI

**„Wróćmy do tego, nad czym pracowaliśmy w marcu. Możemy już włączyć synchronizację sklepu?”**

W jednej rozmowie ktoś napisał „tak”. W kolejnej redakcja pokazała, że po powtórnym imporcie znikają ręcznie poprawione opisy produktów. W maju test przeszedł bez błędów. Dopiero w załączniku widać, że sprawdzono pusty katalog.

Po trzech miesiącach otwierasz nową rozmowę, tym razem z innym asystentem. Takiej odpowiedzi od niego oczekujemy.

> Jeszcze nie. Wstrzymaliśmy synchronizację, bo nadpisywała opisy poprawione przez redakcję. Ostatni test nie obejmował takich zmian. Sprawdzę na kopii, czy po dwóch importach poprawione opisy zostają na miejscu. W sklepie niczego nie zmienię.

**COVA to prywatna pamięć dla AI, z którego już korzystasz.** Ma połączyć decyzje z rozmów, doświadczenia zespołu i sprawdzone rozwiązania podobnych problemów. Kiedy zmienisz model, kolejny agent powinien wiedzieć, co już sprawdzono, czego nadal brakuje i na co ma Twoją zgodę.

Budujemy COVA dla ludzi, którzy chcą wracać do pracy bez odtwarzania jej historii z kilkunastu rozmów. Chcemy, żeby agenci umieli też uczyć się z poprawek, przekazywać sobie wyniki i wznawiać zadania, gdy pojawią się potrzebne dane.

**Prototyp w testach wewnętrznych · 29 grudnia 2026 r.** Rozmowa powyżej pokazuje nasz cel.

**Przejdź do rozdziału**

[Powrót po przerwie](#cova-powrot) · [Porównanie asystentów](#cova-porownanie) · [Wiedza](#cova-zbior) · [Rozmowa agentów](#cova-rozmowa) · [Zastosowania](#cova-marketing) · [Limity](#cova-koszt)

[Wyniki](./docs/TESTS.pl.md) · [Rozwój](#cova-plan) · [FAQ](#cova-faq) · [Kontakt](#cova-kontakt) · [Prywatność](./PRIVACY.pl.md) · [Bezpieczeństwo](./SECURITY.pl.md) · [Źródła](#cova-zrodla)

<a name="cova-po-co"></a>

## Co właściwie zostaje po zakończeniu rozmowy?

![Pamięć projektu łączy wcześniejsze decyzje, wyniki i przyczyny błędów z następnym zadaniem.](./media/memory-pl.png)

Plik z poprawką mówi, co się zmieniło. Rozmowa z klientem wyjaśnia, dlaczego odrzuciliście prostszy wariant. W raporcie z testu jest jeden wiersz, z którego wynika, że zmiana działa tylko dla nowych produktów. Każde z tych źródeł z osobna może prowadzić do złej decyzji.

**COVA ma przechowywać wiedzę o pracy. Nie oferujemy miejsca na pliki.** Dokumenty, zdjęcia i kod zostają w narzędziach, w których nimi zarządzasz.

<a name="cova-powrot"></a>

## W marcu zadziałało. Dlaczego w czerwcu warto zrobić coś innego?

![Marzec i czerwiec. Podobny wykres prowadzi do dwóch różnych diagnoz.](./media/decision-pl.png)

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

[↑ Spis treści](#cova-start)

---

**ASYSTENCI I KONTEKST**

<a name="cova-porownanie"></a>

## Co potrafią dzisiejsi asystenci i co chcemy dodać?

Wiele narzędzi ma już pamięć, przeszukuje źródła i potrafi wrócić do wcześniejszych rozmów. Warto z tych funkcji korzystać. Dla zespołu trudność zaczyna się często wtedy, kiedy decyzja zapadła w jednym narzędziu, wynik sprawdzono w drugim, a jutro pracę przejmie ktoś trzeci.

| Narzędzie | Z czego można już korzystać | Co chcemy umożliwić z COVA |
| --- | --- | --- |
| ChatGPT | Pamięć, historia rozmów, kontekst projektu i wyszukiwanie w sieci. | Powiązanie ustalenia z późniejszą próbą w innym narzędziu. Gdy test obali założenie, następny agent ma to zobaczyć. |
| Claude | Wyszukiwanie wcześniejszych rozmów i pamięć w obrębie projektu przy odpowiednich ustawieniach. | Przekazanie wybranej decyzji innej uprawnionej osobie wraz z jej aktualnym zakresem. |
| Claude Code | Instrukcje projektu, automatyczna pamięć i podsumowania długich sesji. | Zachowanie przyczyny odrzucenia poprawki oraz warunków ponownej próby przy zmianie wykonawcy. |
| GitHub Copilot | Pamięć o repozytorium i sprawdzanie wybranych ustaleń w kodzie. | Uwzględnienie także ustaleń spoza kodu, np. decyzji redakcji, która zastrzegła wyjątek dla ręcznych zmian. |
| Gemini | W obsługiwanych konfiguracjach potrafi korzystać z wcześniejszych rozmów do personalizacji odpowiedzi. | Przeniesienie konkretnych ustaleń potrzebnych zespołowi z zachowaniem granic prywatności autora. |

Dostępne funkcje zależą od produktu, ustawień i konta. Prawa kolumna opisuje nasz kierunek rozwoju. Lista produktów nie oznacza, że udostępniamy już połączenia z każdym z nich. Odnośniki do dokumentacji zamieściliśmy na końcu.

<a name="cova-szukanie"></a>

## Kiedy AI ma szukać wiedzy, a kiedy dopytać?

Piszesz „Przygotuj aktualizację rozszerzenia. Ostatnio mieliśmy problem z importem”. Wyszukiwarka może znaleźć opis tej samej usterki. Zespół pamięta jednak, że w poprzedniej wersji poradziliście sobie, wyłączając przetwarzanie jednej grupy produktów. Dziś to właśnie ona jest najważniejsza.

### Takiej odpowiedzi oczekujemy od asystenta

> Odszukałem obejście z poprzedniej aktualizacji. Pomijało produkty z wariantami, więc w tym wydaniu nie spełni celu. W dokumentacji nowej wersji znalazłem zmianę dotyczącą rozpoznawania wariantów. Sprawdzę na kopii produkt prosty, produkt z wariantami i wariant przeniesiony między grupami. Zatrzymam się przed publikacją.

Jeszcze zanim poprosi Cię o raport, agent ma odszukać ostatnie ustalenie, sprawdzić źródło i porównać warunki. Gdy wiedza projektu nie wystarcza, powinien sięgnąć do dostępnego zbioru ogólnego, a po aktualne informacje do źródła zewnętrznego, jeżeli ma na to zgodę.

### Granica samodzielności

Jeżeli w projekcie są dwie sprzeczne decyzje i nie wiadomo, kto mógł je zmienić, potrzebne jest jedno konkretne pytanie. „Czy wyjątek dla wariantów nadal obowiązuje po zmianie zakresu?” będzie bardziej użyteczne niż prośba o przypomnienie całego projektu.

Jeżeli źródło jest niedostępne, asystent ma pokazać tę lukę. Wymyślony cytat mógłby stać się podstawą kolejnych błędnych decyzji.

[↑ Spis treści](#cova-start)

---

**WIEDZA**

<a name="cova-zbior"></a>

## Skąd Twoje AI ma czerpać wiedzę?

Według informacji właściciela projektu z 29 grudnia 2026 r. zbiór roboczy obejmował **28 594 354 pozycje**. To łączna liczba lekcji, przykładów i innych materiałów. Jeden problem może mieć wiele opisów. Sam rozmiar zbioru nie określa liczby unikalnych, niezależnie potwierdzonych rozwiązań.

Rozwijamy wiedzę między innymi z programowania, sklepów internetowych, analityki, SEO, Google Ads i Meta Ads. Szukamy również wyników badań, zmian w dokumentacji i opisów problemów, które pojawiły się po nowych wydaniach. Ważne jest, czy da się ustalić, dla jakiej wersji i w jakich warunkach dana rada była trafna.

<a name="cova-kod"></a>

## Jak przykład kodu ma pomóc w Twoim projekcie?

*Scenariusz programistyczny.* Rozwijasz sklep, do którego kilka hurtowni przesyła stany produktów. W piątek po poprawce importu wraca błąd. Produkt wyprzedany rano wieczorem znów pojawia się jako dostępny. Wszystkie raporty o udanym imporcie są prawdziwe.

Pierwszy przykład w zbiorze wiedzy pokazuje, jak uniknąć dwukrotnego przetworzenia tej samej wiadomości. Asystent powinien sprawdzić, czy to w ogóle ten przypadek. Tutaj wiadomości są różne. Starsza dotarła jako ostatnia.

### Co zmienia pamięć tego sklepu

W dokumentacji jednej hurtowni czas oznacza moment liczenia towaru. Druga wpisuje godzinę wysyłki paczki. Z rozmowy sprzed dwóch miesięcy wynika, że po awarii druga hurtownia wysyła zaległe dane z nową godziną. Uniwersalny przepis „weź ostatni wpis” pozostawia błąd.

Agent ma odszukać przykład rozwiązania pasujący do sposobu oznaczania kolejnych zmian u konkretnego dostawcy. Jeśli kolejności nie da się wiarygodnie odtworzyć, powinien wstrzymać sporną aktualizację i wskazać, czego brakuje.

> **Wniosek, który warto zachować.** Przy kolejnej zmianie importu sprawdź osobno powtórzenie, opóźnienie i korektę starszego stanu. W każdym z tych przypadków dostajesz informację o tym samym produkcie, ale decyzja może być inna.

Dopiero po sprawdzeniu wersji, praw do wykorzystania przykładu i zgodności z projektem agent może zaproponować własną poprawkę. Samo znalezienie kodu nie upoważnia do jego uruchomienia.

[↑ Spis treści](#cova-start)

---

**ZESPÓŁ**

<a name="cova-rozmowa"></a>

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

<a name="cova-recenzent"></a>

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

[↑ Spis treści](#cova-start)

---

**ZASTOSOWANIA I KORZYŚCI**

<a name="cova-marketing"></a>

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

<a name="cova-seo"></a>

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

<a name="cova-koszt"></a>

## Gdzie można odzyskać czas i limit pracy z AI?

Masz za sobą kilka tygodni rozmów. Następny agent ma rozstrzygnąć tylko jedno pytanie. Czy po zmianie importu redakcja może już bezpiecznie edytować opisy?

W docelowym rozwiązaniu na początek wystarczą ostatnia decyzja, powód blokady, wynik próby i wskazanie konkretnego przykładu do sprawdzenia. Gdy agent wykryje sprzeczność, sięgnie głębiej. Przy prostym powrocie nie będzie musiał analizować wszystkich wcześniejszych wersji raportu.

| Źródło możliwej oszczędności | Co trzeba uwzględnić w porównaniu |
| --- | --- |
| Mniej wklejania starych rozmów | Koszt znalezienia i zweryfikowania właściwego fragmentu. |
| Mniej powtórzonych prób | Czas ustalenia, czy poprzednia próba wciąż pasuje do obecnej wersji. |
| Wybudzanie tylko potrzebnej osoby lub agenta | Koszt nadzoru, przekazania i sprawdzenia wyniku. |
| Wcześniejsze wykrycie błędu | Koszt pracy recenzenta oraz błędnych alarmów, które trzeba wyjaśnić. |

**Interesuje nas koszt poprawnie zakończonej sprawy.** W abonamencie korzyścią może być więcej wykonanych zadań przed osiągnięciem limitu. Przy rozliczaniu za użycie chcemy mierzyć zużycie wszystkich agentów razem. W krótkim zadaniu drugie sprawdzenie może kosztować więcej, niż pozwoli zaoszczędzić.

Rozwijamy sposób korzystania z COVA bez konieczności konfigurowania MCP przez użytkownika. Z tego wyboru nie wynika określona oszczędność tokenów. Tę sprawdzimy na porównywalnych zadaniach, uwzględniając poprawki i pracę człowieka.

[↑ Spis treści](#cova-start)

---

**PLAN PRAC**

<a name="cova-plan"></a>

## Nad czym pracujemy dalej?

Chcemy, żeby COVA została liderem w dziedzinie prywatnej pamięci dla AI. Dla kogoś, kto odpowiada za duży projekt, najważniejszy sprawdzian przyjdzie w poniedziałek po długiej przerwie. Czy nowy agent wie, dlaczego zespół przerwał pracę, i czy potrafi bezpiecznie ruszyć dalej?

<a name="cova-udostepnienie"></a>

## Kiedy przyjdzie czas na testy z użytkownikami?

### Pierwsze projekty użytkowników

Zanim zespół powierzy nam jakąkolwiek informację, powinien wiedzieć, co zostanie zapisane, komu może zostać przekazane, jak długo pozostanie dostępne i jak można poprawić błąd. Osobno opiszemy sposób zgłaszania problemów, warunki korzystania i zasady zakończenia współpracy.

Dziś COVA jest prototypem. W tym repozytorium publikujemy opis projektu, scenariusze, wyniki i ograniczenia. Nie udostępniamy jeszcze wersji do instalacji ani zapisów na testy z prywatnymi danymi. Nie wyznaczamy daty premiery przed oceną gotowości.

Jeżeli chcesz śledzić postępy, możesz obserwować [repozytorium COVA](https://github.com/cova-labs/cova) na GitHubie.

[↑ Spis treści](#cova-start)

---

**PYTANIA I ŹRÓDŁA**

<a name="cova-faq"></a>

## Pytania o pamięć i dostęp

### Czy COVA to kolejny model AI?

Nie. COVA rozwijamy jako prywatną pamięć i narzędzie do współpracy dla asystentów, z których korzystasz. Twój asystent nadal odpowiada i wykonuje zadania. COVA ma mu dostarczać właściwe ustalenia, doświadczenia i przykłady.

### Czy mogę wrócić do sprawy po miesiącu, dwóch lub trzech?

Taką możliwość chcemy zapewnić. Na razie potwierdziliśmy krótsze wznowienie i odnalezienie zapisanej lekcji w nowej sesji. Powrót po kilku miesiącach pokazujemy jako przykład docelowego użycia. Ważne będzie też sprawdzenie, co zmieniło się w czasie przerwy.

### Czy muszę konfigurować MCP?

Rozwijamy wariant, w którym użytkownik może korzystać z COVA bez konfigurowania MCP. Zgodność poszczególnych asystentów wymaga osobnego sprawdzenia.

### Ile tokenów i pieniędzy mogę zaoszczędzić?

Nie znamy jeszcze wiarygodnej średniej. Kiedy wystarczy krótka informacja o poprzedniej decyzji, pełna historia może być zbędna. W złożonym projekcie sprawdzenie źródeł i udział drugiego agenta także zużywają limit. Dlatego będziemy mierzyć łączne zużycie przy porównywalnej jakości wyniku. W abonamencie korzyścią może być więcej wykonanej pracy w tym samym limicie.

### Czy wystarczy dłuższa historia rozmowy?

Dłuższa historia może zawierać zarówno stary plan, jak i późniejszą zmianę. Trzeba jeszcze ustalić, czy zmiana była zatwierdzona, czego dotyczyła i czy nadal obowiązuje.

### Czy dostanę miejsce na dokumenty lub kopie sklepu?

Nie oferujemy dysku na pliki. Chcemy zachowywać wnioski, decyzje i odnośniki do źródeł.

### Czy dziewięć milionów zadań wykonały modele AI?

Nie. To trzy serie symulacji bez modeli językowych.

<a name="cova-kontakt"></a>

## Co musisz ciągle tłumaczyć swojemu AI?

Może Twój asystent odnajduje starą propozycję, a pomija decyzję o jej wycofaniu. Może zna poprawny wynik, ale nie pamięta, którego klienta dotyczył wyjątek. Albo po zmianie narzędzia wracacie do pomysłu, który odrzuciliście miesiąc wcześniej.

[Opowiedz o takiej sytuacji w dyskusjach COVA](https://github.com/cova-labs/cova/discussions). Wystarczą trzy zdania. Co ustaliliście wcześniej? Co później się zmieniło? Po czym kolejny asystent powinien był poznać, że stara odpowiedź już nie wystarcza?

### Co pozostaje prywatne

Projektujemy COVA tak, żeby prywatne historie nie trafiały automatycznie do wiedzy ogólnej. Zwykły komentarz na GitHubie nie jest dla nas zgodą na trening modeli, wykorzystanie jako materiału badawczego ani zapisanie go w zbiorze wiedzy. Jeśli chcesz jedynie wskazać błąd w opisie, możesz [zgłosić poprawkę do dokumentacji](https://github.com/cova-labs/cova/issues/new/choose).

**Wpisy na GitHubie są publiczne.** Nie umieszczaj w nich danych swoich klientów, kodu, kluczy, haseł, zapisów rozmów ani zrzutów ekranu. Odtwórz problem na neutralnym przykładzie. Wystarczy mechanizm błędu.

### Zgłoszenia bezpieczeństwa

Nie publikuj podatności ani szczegółów mogących narazić inne osoby. Prywatnego kanału zgłoszeń jeszcze nie ogłosiliśmy. Jeśli zauważysz ujawnione dane na GitHubie, nie cytuj ich dalej. Skorzystaj z dostępnej na platformie funkcji zgłoszenia.

<a name="cova-zrodla"></a>

## Skąd pochodzą informacje w tym opisie?

### Wyniki COVA

Dane o próbach pochodzą z raportów zespołu do 29 grudnia 2026 r. Przykładowe rozmowy i historie branżowe pokazują projektowany sposób użycia. Żadna z tych historii nie opisuje wdrożenia u klienta.

### Dokumentacja narzędzi

- **OpenAI** · [Pamięć ChatGPT](https://help.openai.com/en/articles/8590148-memory-in-chatgpt), [projekty](https://help.openai.com/en/articles/10169521-projects-in-chatgpt), [wyszukiwanie w sieci](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt) i [zadania cykliczne](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt).
- **Anthropic** · [Wyszukiwanie rozmów i pamięć Claude](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context), [pamięć Claude Code](https://code.claude.com/docs/en/memory) i [okno kontekstu](https://code.claude.com/docs/en/context-window).
- **GitHub** · [Pamięć GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory).
- **Google** · [Personalizacja na podstawie wcześniejszych rozmów z Gemini](https://support.google.com/gemini/answer/16598469?hl=pl).

[↑ Wróć na początek](#cova-start) · [Dyskusje COVA](https://github.com/cova-labs/cova/discussions)
