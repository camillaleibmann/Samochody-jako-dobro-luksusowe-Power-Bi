# Miary DAX

Plik zawiera formuły miar używanych w raporcie. Najpierw te, które najlepiej pokazują sposób liczenia, z krótkim wyjaśnieniem. Niżej pozostałe, pogrupowane jak w modelu.

## Najważniejsze miary

### Dochód realny i elastyczność

Inflacja z GUS jest wskaźnikiem cen (rok poprzedni = 100). Zmiana dochodu jest korygowana o inflację, a elastyczność to iloraz zmiany rejestracji i zmiany dochodu realnego.

```dax
Inflacja YoY% =
CALCULATE(
    
MAX('FACT dane GUS R WOJ'[inflacja]) / 100 - 1,
    
'FACT dane GUS R WOJ'[Kod] = 101
)
```

```dax
Dochód realny nowy YoY% =
DIVIDE(
    
1 + [Dochód rozporządzalny YoY%],
    
1 + [Inflacja YoY%]
) - 1
```

```dax
Elastyczność dochodowa =
DIVIDE(
    
[Rejestracje nowych aut YoY%],
    
[Dochód realny nowy YoY%]
)
```

### Indeks cen

Iloczyn rocznych wskaźników od 2018 roku. Dochód podzielony przez ten indeks jest wyrażony w cenach z 2017 roku.

```dax
Inflacja (mnożnik) =
CALCULATE(
    
MAX('FACT dane GUS R WOJ'[inflacja]) / 100,
    
'FACT dane GUS R WOJ'[Kod] = 101
)
```

```dax
Indeks inflacji (kumulowany) =
VAR RokBazowy = 2018
VAR RokMax = MAX('DIM_KALENDARZ'[Rok])
RETURN
CALCULATE(
    
PRODUCTX(
        
FILTER(
            
ALL('DIM_KALENDARZ'[Rok]),
            
'DIM_KALENDARZ'[Rok] >= RokBazowy &&
            
'DIM_KALENDARZ'[Rok] <= RokMax
        
),
        
[Inflacja (mnożnik)])
    
)
```

```dax
Dochód realny PL =
CALCULATE(
DIVIDE(
    
AVERAGE('FACT dane GUS R WOJ'[dochod_rozporzadzalny w zł na 1 osobę]),
    
[Indeks inflacji (kumulowany)]),'FACT dane GUS R WOJ'[Kod] = 101)
```

### Zmiana rok do roku

Wzór użyty w kilku miarach: wartość poprzedniego roku, różnica, a potem procent.

```dax
Rejestracje nowych aut PY GUS =
CALCULATE(SUM('FACT_NOWE SAMOCHODY GUS'[Nowe samochody [szt.]]]),
DATEADD(DIM_KALENDARZ[Data],-1,YEAR))
```

```dax
Rejestracje nowych aut YoY GUS =
VAR __RejestracjeBiezace = SUM('FACT_NOWE SAMOCHODY GUS'[Nowe samochody [szt.]]])
VAR __RejestracjePoprzednie = [Rejestracje nowych aut PY GUS]
VAR __Result =
IF (
NOT ISBLANK (__RejestracjeBiezace) && NOT ISBLANK (
__RejestracjePoprzednie ),
__RejestracjeBiezace - __RejestracjePoprzednie
)
RETURN
__Result
```

```dax
Rejestracje nowych aut YoY% GUS =
DIVIDE([Rejestracje nowych aut YoY GUS],[Rejestracje nowych aut PY GUS])
```

### Porównanie województwa z Polską

Pierwsza miara reaguje na wybrane województwo, druga zawsze pokazuje cały kraj.

```dax
Nowe auta WOJ na 100 osób =
CALCULATE(
    
DIVIDE(SUM('FACT_NOWE SAMOCHODY GUS'[Nowe samochody [szt.]]]),
    
[Ludność]), DIM_WOJEWODZTWA[Kod] <> 101) * 100
```

```dax
Nowe auta PL na 100 osób =
CALCULATE(
    
DIVIDE(SUM('FACT_NOWE SAMOCHODY GUS'[Nowe samochody [szt.]]]),
    
[Ludność PL]),  REMOVEFILTERS(DIM_WOJEWODZTWA),DIM_WOJEWODZTWA[Kod] = 101) * 100
```

### Przełącznik autobus/kolej

Tabela `Przełącznik` nie ma relacji z modelem. Miara sprawdza wybór użytkownika i zwraca odpowiednią gęstość, dzięki czemu jedna mapa i jeden wykres obsługują oba rodzaje transportu.

```dax
Gęstość wybrana =
SWITCH(
    
SELECTEDVALUE('Przełącznik'[Transport], "Autobus"),
    
"Autobus", [gęstość linii autobusowych na 100 km2],
    
"Kolej", [gęstość linii kolejowych na 100 km2]
)
```

### Indeks 2014 = 100

Sprowadza autobusy i kolej do wspólnej skali, choć długość obu sieci bardzo się różni.

```dax
Autobusy 2014 =
VAR Baza =
    
CALCULATE([gęstość linii autobusowych na 100 km2], ALL(DIM_KALENDARZ), DIM_KALENDARZ[Rok] = 2014)
RETURN
    
DIVIDE([gęstość linii autobusowych na 100 km2], Baza) * 100
```

### Województwo z najwyższym wynikiem

Znajduje najwyższą wartość wśród województw i zwraca nazwę regionu na kartę.

```dax
Najwięcej rejestracji (per capita) =
VAR MaxValue =
    
MAXX(
        
FILTER(
            
ALL(DIM_WOJEWODZTWA[Województwo], DIM_WOJEWODZTWA[Kod]),
            
DIM_WOJEWODZTWA[Kod] <> 101
        
),
        
[Nowe auta WOJ na 100 osób]
    
)
RETURN
    
CALCULATE(
        
SELECTEDVALUE(DIM_WOJEWODZTWA[Województwo]),
        
FILTER(
            
ALL(DIM_WOJEWODZTWA[Województwo], DIM_WOJEWODZTWA[Kod]),
            
DIM_WOJEWODZTWA[Kod] <> 101
                
&& [Nowe auta WOJ na 100 osób] = MaxValue
        
)
    
)
```

## Pozostałe miary

### Ekonomiczne

```dax
Dochód realny poprzedni rok =
CALCULATE(
    
[Dochód realny nowy YoY%],
    
PREVIOUSYEAR(DIM_KALENDARZ[Data])
)
```

```dax
Dochód rozporzadzalny PL =
CALCULATE(SUM('FACT dane GUS R WOJ'[dochod_rozporzadzalny w zł na 1 osobę]),'DIM_WOJEWODZTWA'[Kod] = 101)
```

```dax
Dochód rozporzadzalny m YOY =
VAR __DochodBiezacy = [Dochód rozporzadzalny PL]
VAR __DochodPoprzedni = [Dochód rozporządzalny m PY]
VAR __Result =
IF (
NOT ISBLANK (__DochodBiezacy) && NOT ISBLANK (
__DochodPoprzedni ),
__DochodBiezacy - __DochodPoprzedni
)
RETURN
__Result
```

```dax
Dochód rozporządzalny PL =
CALCULATE(SUM('FACT dane GUS R WOJ'[dochod_rozporzadzalny w zł na 1 osobę]), REMOVEFILTERS(DIM_WOJEWODZTWA),DIM_WOJEWODZTWA[Kod] = 101)
```

```dax
Dochód rozporządzalny WOJ =
CALCULATE(SUM('FACT dane GUS R WOJ'[dochod_rozporzadzalny w zł na 1 osobę]), DIM_WOJEWODZTWA[Kod] <> 101)
```

```dax
Dochód rozporządzalny YoY% =
DIVIDE([Dochód rozporzadzalny m YOY],[Dochód rozporządzalny m PY])
```

```dax
Dochód rozporządzalny m PY =
CALCULATE([Dochód rozporzadzalny PL],
DATEADD(DIM_KALENDARZ[Data],-1,YEAR))
```

```dax
Elastyczność dochodowa PY =
CALCULATE([Elastyczność dochodowa], DATEADD(DIM_KALENDARZ[Data],-1,YEAR))
```

```dax
Kredyty kons. mld PLN =
DIVIDE(
    
SUM('FACT_kredyty konsumenckie % i wartość w mln NBP Q POL'[wartość nowych  mln]),
    
1000
)
```

```dax
L Najmniej gospodarstw z autami =
UPPER(LEFT([Najmniej gospodarstw z autami], 1)) &
LOWER(RIGHT([Najmniej gospodarstw z autami], LEN([Najmniej gospodarstw z autami]) - 1))
```

```dax
L Najwięcej gospodarstw z autami =
UPPER(LEFT([Najwięcej gospodarstw z autami], 1)) &
LOWER(RIGHT([Najwięcej gospodarstw z autami], LEN([Najwięcej gospodarstw z autami]) - 1))
```

```dax
Ludność =
SUM('FACT dane GUS R WOJ'[Ludność w tysiącach]) * 1000
```

```dax
Ludność PL =
CALCULATE(SUM(('FACT dane GUS R WOJ'[Ludność w tysiącach])) * 1000, DIM_WOJEWODZTWA[Kod] = 101)
```

```dax
MIN gospodarstwa z autami =
MIN('FACT dane GUS R WOJ'[% gospodarstw posiadających samochod])/100
```

```dax
Max gospodarstwa z autami =
MAX('FACT dane GUS R WOJ'[% gospodarstw posiadających samochod]) /100
```

```dax
Max per capita WOJ =
MAXX(
    
VALUES(DIM_WOJEWODZTWA[Województwo]),
    
[Nowe auta WOJ na 100 osób]
)
```

```dax
Min per capita WOJ =
MINX(
    
VALUES(DIM_WOJEWODZTWA[Województwo]),
    
[Nowe auta WOJ na 100 osób]
)
```

```dax
Najmniej gospodarstw z autami =
VAR MinValue =
    
MINX(
        
FILTER(
            
ALL(DIM_WOJEWODZTWA[Województwo], DIM_WOJEWODZTWA[Kod]),
            
DIM_WOJEWODZTWA[Kod] <> 101
        
),
        
[MIN gospodarstwa z autami]
    
)
RETURN
    
CALCULATE(
        
SELECTEDVALUE(DIM_WOJEWODZTWA[Województwo]),
        
FILTER(
            
ALL(DIM_WOJEWODZTWA[Województwo], DIM_WOJEWODZTWA[Kod]),
            
DIM_WOJEWODZTWA[Kod] <> 101
                
&& [MIN gospodarstwa z autami] = MinValue
        
)
    
)
```

```dax
Najwięcej gospodarstw z autami =
VAR MaxValue =
    
MAXX(
        
FILTER(
            
ALL(DIM_WOJEWODZTWA[Województwo], DIM_WOJEWODZTWA[Kod]),
            
DIM_WOJEWODZTWA[Kod] <> 101
        
),
        
[Max gospodarstwa z autami]
    
)
RETURN
    
CALCULATE(
        
SELECTEDVALUE(DIM_WOJEWODZTWA[Województwo]),
        
FILTER(
            
ALL(DIM_WOJEWODZTWA[Województwo], DIM_WOJEWODZTWA[Kod]),
            
DIM_WOJEWODZTWA[Kod] <> 101
                
&& [Max gospodarstwa z autami] = MaxValue
        
)
    
)
```

```dax
Procent gospodarstw z autami =
CALCULATE(AVERAGE('FACT dane GUS R WOJ'[% gospodarstw posiadających samochod]),DIM_WOJEWODZTWA[Kod] <> 101) / 100
```

```dax
Stopa bezrobocia PL =
CALCULATE(SUM('FACT dane GUS R WOJ'[Stopa bezrobocia %]), REMOVEFILTERS(DIM_WOJEWODZTWA), DIM_WOJEWODZTWA[Kod] = 101)
```

```dax
Stopa bezrobocia WOJ =
CALCULATE(SUM('FACT dane GUS R WOJ'[Stopa bezrobocia %]), DIM_WOJEWODZTWA[Kod] <> 101)
```

```dax
zaludnienie na 100 km2 =
CALCULATE((DIVIDE([Ludność], SUM(DIM_WOJEWODZTWA[powierzchnia woj w km2]))*100),DIM_WOJEWODZTWA[Kod] <> 101)
```

```dax
zmiana pp r/r =
VAR StopaBiezaca =
    
AVERAGE('FACT_kredyty konsumenckie % i wartość w mln NBP Q POL'[Stopa NBP (średnia ważona)])

VAR StopaRokPoprzedni =
    
CALCULATE(
        
AVERAGE('FACT_kredyty konsumenckie % i wartość w mln NBP Q POL'[Stopa NBP (średnia ważona)]),
        
DATEADD(DIM_KALENDARZ[Data], -1, YEAR)
    
)

RETURN
    
StopaBiezaca - StopaRokPoprzedni
```

### Samochody

```dax
L Lider rejestracji =
UPPER(LEFT([Najwięcej rejestracji (per capita)], 1)) &
LOWER(RIGHT([Najwięcej rejestracji (per capita)], LEN([Najwięcej rejestracji (per capita)]) - 1))
```

```dax
L Maruder rejestracji =
UPPER(LEFT([Maruder rejestracji], 1)) &
LOWER(RIGHT([Maruder rejestracji], LEN([Maruder rejestracji]) - 1))
```

```dax
Maruder rejestracji =
VAR MaxValue =
    
MINX(
        
FILTER(
            
ALL(DIM_WOJEWODZTWA[Województwo], DIM_WOJEWODZTWA[Kod]),
            
DIM_WOJEWODZTWA[Kod] <> 101
        
),
        
[Nowe auta WOJ na 100 osób]
    
)
RETURN
    
CALCULATE(
        
SELECTEDVALUE(DIM_WOJEWODZTWA[Województwo]),
        
FILTER(
            
ALL(DIM_WOJEWODZTWA[Województwo], DIM_WOJEWODZTWA[Kod]),
            
DIM_WOJEWODZTWA[Kod] <> 101
                
&& [Nowe auta WOJ na 100 osób] = MaxValue
        
)
    
)
```

```dax
Rejestracje nowe bieżący rok =
SUM('FACT_Rejestracje nowych i używanych aut 2018_2024 Q POL'[samochody_indywidualne_nowe])
```

```dax
Rejestracje nowych aut PY =
CALCULATE(SUM('FACT_Rejestracje nowych i używanych aut 2018_2024 Q POL'[samochody_indywidualne_nowe]),
DATEADD(DIM_KALENDARZ[Data],-1,YEAR))
```

```dax
Rejestracje nowych aut YoY% =
DIVIDE([Rejestracje nowych aut r/r],[Rejestracje nowych aut PY])
```

```dax
Rejestracje nowych aut r/r =
VAR __RejestracjeBiezace = SUM('FACT_Rejestracje nowych i używanych aut 2018_2024 Q POL'[samochody_indywidualne_nowe])
VAR __RejestracjePoprzednie = [Rejestracje nowych aut PY]
VAR __Result =
IF (
NOT ISBLANK (__RejestracjeBiezace) && NOT ISBLANK (
__RejestracjePoprzednie ),
__RejestracjeBiezace - __RejestracjePoprzednie
)
RETURN
__Result
```

```dax
Rejestracje poprzedni rok =
CALCULATE(
    
SUM('FACT_Rejestracje nowych i używanych aut 2018_2024 Q POL'[samochody_indywidualne_nowe]),
    
PREVIOUSYEAR(DIM_KALENDARZ[Data])
)
```

```dax
rejestracje nowych aut =
CALCULATE(SUM('FACT_NOWE SAMOCHODY GUS'[Nowe samochody [szt.]]]), DIM_WOJEWODZTWA[Kod] <> 101)
```

### Komunikacja

```dax
Kolej 2014 =
VAR Baza =
    
CALCULATE([gęstość linii kolejowych na 100 km2], ALL(DIM_KALENDARZ), DIM_KALENDARZ[Rok] = 2014)
RETURN
    
DIVIDE([gęstość linii kolejowych na 100 km2], Baza) * 100
```

```dax
Linie autobusowe w km =
SUM('FACT linie komunikacji autobusowej i kolej R WOJ'[linie autobusowe w km])
```

```dax
Zmiana autobusy 2014-2024 =
VAR Wartosc_2014 =
    
CALCULATE([gęstość linii autobusowych na 100 km2], ALL(DIM_KALENDARZ), DIM_KALENDARZ[Rok] = 2014)
VAR Wartosc_2024 =
    
CALCULATE([gęstość linii autobusowych na 100 km2], ALL(DIM_KALENDARZ), DIM_KALENDARZ[Rok] = 2024)
RETURN DIVIDE(Wartosc_2024 - Wartosc_2014, Wartosc_2014)
```

```dax
Zmiana kolej 2014-2024 =
VAR Wartosc_2014 =
    
CALCULATE([gęstość linii kolejowych na 100 km2], ALL(DIM_KALENDARZ), DIM_KALENDARZ[Rok] = 2014)
VAR Wartosc_2024 =
    
CALCULATE([gęstość linii kolejowych na 100 km2], ALL(DIM_KALENDARZ), DIM_KALENDARZ[Rok] = 2024)
RETURN DIVIDE(Wartosc_2024 - Wartosc_2014, Wartosc_2014)
```

```dax
gęstość linii autobusowych na 100 km2 =
CALCULATE((DIVIDE([Linie autobusowe w km], SUM(DIM_WOJEWODZTWA[powierzchnia woj w km2]))*100),DIM_RODZAJE_LINII_AUTOBUSOWYCH[ID_Rodzaj_linii_aut] = 2)
```

```dax
gęstość linii autobusowych na 100 km2 Polska =
var LinieAutobusPL = CALCULATE(SUM('FACT linie komunikacji autobusowej i kolej R WOJ'[linie autobusowe w km]), REMOVEFILTERS(DIM_WOJEWODZTWA), 'FACT linie komunikacji autobusowej i kolej R WOJ'[ID_Rodzaj_linii_aut] = 2)
var PowierzchniaPL = CALCULATE(SUM(DIM_WOJEWODZTWA[powierzchnia woj w km2]),REMOVEFILTERS(DIM_WOJEWODZTWA),DIM_WOJEWODZTWA[Kod] = 101)

RETURN
DIVIDE (LinieAutobusPL,PowierzchniaPL)*100
```

```dax
gęstość linii kolejowych na 100 km2 =
DIVIDE(SUM(FACT_KOLEJ[linie kolejowe w km]), SUM(DIM_WOJEWODZTWA[powierzchnia woj w km2]))*100
```

```dax
gęstość linii kolejowych na 100 km2 Polska =
var LinieKolejPL = CALCULATE(SUM(FACT_KOLEJ[linie kolejowe w km]), REMOVEFILTERS(DIM_WOJEWODZTWA))
var PowierzchniaPL = CALCULATE(SUM(DIM_WOJEWODZTWA[powierzchnia woj w km2]),REMOVEFILTERS(DIM_WOJEWODZTWA),DIM_WOJEWODZTWA[Kod] = 101)

RETURN
DIVIDE (LinieKolejPL,PowierzchniaPL)*100
```

### Pomocnicze

```dax
Maks osi X =
IF(SELECTEDVALUE('Przełącznik'[Transport], "Autobus") = "Kolej", 18, 220)
```

```dax
Min osi X =
IF(SELECTEDVALUE('Przełącznik'[Transport], "Autobus") = "Kolej", 2, 30)
```

