[English](./FEATURES.md) · **Polski**

[COVA](../README.pl.md) · [Dyskusje](https://github.com/cova-labs/cova/discussions)

# Pamięć, wyszukiwanie i praca z różnymi modelami

## Co właściwie zostaje po zakończeniu rozmowy?

![Pamięć projektu łączy wcześniejsze decyzje, wyniki i przyczyny błędów z następnym zadaniem.](../media/memory-pl.png)

Plik z poprawką mówi, co się zmieniło. Rozmowa z klientem wyjaśnia, dlaczego odrzuciliście prostszy wariant. W raporcie z testu jest jeden wiersz, z którego wynika, że zmiana działa tylko dla nowych produktów. Każde z tych źródeł z osobna może prowadzić do złej decyzji.

**COVA ma przechowywać wiedzę o pracy. Nie oferujemy miejsca na pliki.** Dokumenty, zdjęcia i kod zostają w narzędziach, w których nimi zarządzasz.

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

## Kiedy AI ma szukać wiedzy, a kiedy dopytać?

Piszesz „Przygotuj aktualizację rozszerzenia. Ostatnio mieliśmy problem z importem”. Wyszukiwarka może znaleźć opis tej samej usterki. Zespół pamięta jednak, że w poprzedniej wersji poradziliście sobie, wyłączając przetwarzanie jednej grupy produktów. Dziś to właśnie ona jest najważniejsza.

### Takiej odpowiedzi oczekujemy od asystenta

> Odszukałem obejście z poprzedniej aktualizacji. Pomijało produkty z wariantami, więc w tym wydaniu nie spełni celu. W dokumentacji nowej wersji znalazłem zmianę dotyczącą rozpoznawania wariantów. Sprawdzę na kopii produkt prosty, produkt z wariantami i wariant przeniesiony między grupami. Zatrzymam się przed publikacją.

Jeszcze zanim poprosi Cię o raport, agent ma odszukać ostatnie ustalenie, sprawdzić źródło i porównać warunki. Gdy wiedza projektu nie wystarcza, powinien sięgnąć do dostępnego zbioru ogólnego, a po aktualne informacje do źródła zewnętrznego, jeżeli ma na to zgodę.

### Granica samodzielności

Jeżeli w projekcie są dwie sprzeczne decyzje i nie wiadomo, kto mógł je zmienić, potrzebne jest jedno konkretne pytanie. „Czy wyjątek dla wariantów nadal obowiązuje po zmianie zakresu?” będzie bardziej użyteczne niż prośba o przypomnienie całego projektu.

Jeżeli źródło jest niedostępne, asystent ma pokazać tę lukę. Wymyślony cytat mógłby stać się podstawą kolejnych błędnych decyzji.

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

## Skąd pochodzą informacje w tym opisie?

### Wyniki COVA

Dane o próbach pochodzą z raportów zespołu do 29 grudnia 2026 r. Przykładowe rozmowy i historie branżowe pokazują projektowany sposób użycia. Żadna z tych historii nie opisuje wdrożenia u klienta.

### Dokumentacja narzędzi

- **OpenAI** · [Pamięć ChatGPT](https://help.openai.com/en/articles/8590148-memory-in-chatgpt), [projekty](https://help.openai.com/en/articles/10169521-projects-in-chatgpt), [wyszukiwanie w sieci](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt) i [zadania cykliczne](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt).
- **Anthropic** · [Wyszukiwanie rozmów i pamięć Claude](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context), [pamięć Claude Code](https://code.claude.com/docs/en/memory) i [okno kontekstu](https://code.claude.com/docs/en/context-window).
- **GitHub** · [Pamięć GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory).
- **Google** · [Personalizacja na podstawie wcześniejszych rozmów z Gemini](https://support.google.com/gemini/answer/16598469?hl=pl).

[Wszystkie rozdziały](../README.pl.md)
