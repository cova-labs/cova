[English](./KNOWLEDGE.md) · **Polski**

[COVA](../README.pl.md) · [Dyskusje](https://github.com/cova-labs/cova/discussions)

# Wiedza ogólna i prywatna pamięć projektu

## Skąd Twoje AI ma czerpać wiedzę?

Według informacji właściciela projektu z 29 grudnia 2026 r. zbiór roboczy obejmował **28 594 354 pozycje**. To łączna liczba lekcji, przykładów i innych materiałów. Jeden problem może mieć wiele opisów. Sam rozmiar zbioru nie określa liczby unikalnych, niezależnie potwierdzonych rozwiązań.

Rozwijamy wiedzę między innymi z programowania, sklepów internetowych, analityki, SEO, Google Ads i Meta Ads. Szukamy również wyników badań, zmian w dokumentacji i opisów problemów, które pojawiły się po nowych wydaniach. Ważne jest, czy da się ustalić, dla jakiej wersji i w jakich warunkach dana rada była trafna.

## Jak przykład kodu ma pomóc w Twoim projekcie?

*Scenariusz programistyczny.* Rozwijasz sklep, do którego kilka hurtowni przesyła stany produktów. W piątek po poprawce importu wraca błąd. Produkt wyprzedany rano wieczorem znów pojawia się jako dostępny. Wszystkie raporty o udanym imporcie są prawdziwe.

Pierwszy przykład w zbiorze wiedzy pokazuje, jak uniknąć dwukrotnego przetworzenia tej samej wiadomości. Asystent powinien sprawdzić, czy to w ogóle ten przypadek. Tutaj wiadomości są różne. Starsza dotarła jako ostatnia.

### Co zmienia pamięć tego sklepu

W dokumentacji jednej hurtowni czas oznacza moment liczenia towaru. Druga wpisuje godzinę wysyłki paczki. Z rozmowy sprzed dwóch miesięcy wynika, że po awarii druga hurtownia wysyła zaległe dane z nową godziną. Uniwersalny przepis „weź ostatni wpis” pozostawia błąd.

Agent ma odszukać przykład rozwiązania pasujący do sposobu oznaczania kolejnych zmian u konkretnego dostawcy. Jeśli kolejności nie da się wiarygodnie odtworzyć, powinien wstrzymać sporną aktualizację i wskazać, czego brakuje.

> **Wniosek, który warto zachować.** Przy kolejnej zmianie importu sprawdź osobno powtórzenie, opóźnienie i korektę starszego stanu. W każdym z tych przypadków dostajesz informację o tym samym produkcie, ale decyzja może być inna.

Dopiero po sprawdzeniu wersji, praw do wykorzystania przykładu i zgodności z projektem agent może zaproponować własną poprawkę. Samo znalezienie kodu nie upoważnia do jego uruchomienia.

[Wszystkie rozdziały](../README.pl.md)
