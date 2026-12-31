# Samochód w Polsce: dobro luksusowe czy podstawowe?
Raport Power BI o rynku nowych samochodów osobowych w Polsce w latach 2010–2024. Łączy publiczne dane o rejestracjach, dochodach, stopach procentowych, kredytach i transporcie publicznym, na poziomie kraju i 16 województw.

**Narzędzia:** Power BI Desktop, Power Query (M), DAX, Excel 
**Dane:** GUS, NBP, Centralna Ewidencja Pojazdów

## Strona „Czynniki zakupu”

**1. Pytania**
- Czy popyt na nowe auta reaguje na dochód tak, jak popyt na dobro luksusowe?
- Jak rejestracje zmieniały się na tle stóp procentowych, inflacji i kredytów konsumenckich?
- Czym różnią się województwa pod względem nowych rejestracji i posiadania samochodu?
- Czy tam, gdzie sieć transportu publicznego jest gęstsza, mniej gospodarstw ma samochód?
  
**2. Najważniejsze wnioski**
- Nowe auto ma cechy dobra luksusowego, ale zależność nie jest stała. W 2024 roku elastyczność dochodowa dla osób fizycznych wyniosła 2,41, a powyżej progu 1 była też w 2019 (2,09) i 2023 roku (1,08). W latach 2020–2022 była ujemna.
- Same stopy procentowe nie tłumaczą rejestracji. W 2022 roku, przy rosnących stopach i inflacji, rejestracje spadły o 6,5%, ale w 2023 roku wzrosły o 13% mimo jeszcze wyższych stóp.
- Najbardziej zbieżne z rejestracjami są kredyty konsumenckie. W latach 2016–2024 obie wielkości rosły i spadały w tych samych latach. To współwystępowanie, a nie dowód, że kredyty napędzają sprzedaż.
- Dużo aut nie oznacza dużo nowych aut. W 2024 roku Lubelskie miało najwyższy odsetek gospodarstw z samochodem (83,7%) i najmniej nowych rejestracji na 100 osób (0,63). W Mazowieckiem było ich najwięcej (3,09).
- W 2024 roku nie widać wyraźnego związku między gęstością sieci transportu a odsetkiem gospodarstw z autem. W latach 2014–2024 gęstość linii autobusowych spadła o 47%, a kolejowych wzrosła o 2%.


**3. Strony raportu**
- **Strona główna:**	Cel raportu, nawigacja i krótka instrukcja.
- **Dobro ekonomiczne:**	Elastyczność dochodowa, dochód realny, auta nowe i używane, bezrobocie.
- **Czynniki zakupu:**	Stopa referencyjna NBP, inflacja i kredyty konsumenckie na tle rejestracji.
- **Zróżnicowanie regionalne:**	Mapa i ranking województw, wiek samochodów, dochód a rejestracje.
- **Transport publiczny:**	Gęstość sieci autobusowej i kolejowej a posiadanie samochodu.
- **Województwo:**	Szczegóły regionu, otwierane przez drążenie wskroś (drill-through) Transport publiczny.

**4. Jak powstawał raport**
- Dane: 
Pliki CSV i Excel z lat 2010–2024, o różnej częstotliwości: miesięcznej, kwartalnej i rocznej. Szczegóły: źródła danych.

- Power Query:
Zamiana układu szerokiego (rok w nagłówku kolumny) na długi, wydzielenie roku i jednostki z nagłówków, łączenie zapytań, ujednolicenie typów i kodów województw.

- Model:
Tabele faktów połączone z kalendarzem i słownikiem województw. Szczegóły: model danych.

- DAX:
Około 60 miar: zmiany rok do roku, dochód realny, elastyczność, wskaźniki na 100 osób i na 100 km². Formuły: miary DAX.

- Raport:
Przełącznik autobus/kolej, mapy, drążenie wskroś do województwa, dymki z opisami.

**Ograniczenia:**
- Elastyczność to uproszczenie. Porównuje zmiany z roku na rok i nie uwzględnia cen aut, podatków ani podaży. Przy małej zmianie dochodu wynik mocno się waha, np. −13,77 w 2020 roku.
- Wynik zależy od grupy. Elastyczność liczona jest dla osób fizycznych. W 2024 roku około 68% nowych aut zarejestrowały firmy, a dla wszystkich rejestracji wskaźnik wyniósłby 1,14.
- Zbieżność nie jest przyczyną. Raport porównuje trendy, nie jest modelem przyczynowym.
- Liczba aut w 2024 roku nie jest porównywalna z wcześniejszymi latami. W czerwcu 2024 z ewidencji usunięto miliony nieużywanych pojazdów.
- Różne zakresy lat. Rejestracje osób fizycznych obejmują lata 2018–2024, auta używane 2019–2024, kredyty 2015–2024, a transport 2014–2024.

**Jak obejrzeć raport**
[Zobacz raport](https://app.powerbi.com/view?r=eyJrIjoiZmY5OWI0OGUtOGI1OS00OTk5LWExNWUtNDJlNGEzNDIwNTNjIiwidCI6IjNkZmU5YWI2LTgxYmYtNDkxYy1iNjcwLTAxYzgyNGEwOWUxOSJ9&pageName=0e678403ab3d8bc45fe1)
Strony raportu są pokazane na zrzutach powyżej, a formuły miar w pliku miary DAX.

**Autorka**
Camilla Leibmann. Projekt powstał w ramach nauki Power BI.
