# Hot 'N Cold (Ciepło-zimno)

## Motyw (theme)

3D stylizowane na pixel-art

## Gatunek (genre)

Hidden-object, party game, local multiplayer

## Pitch

Dwóch graczy ukrywa swoje ulubione przedmioty na terenie domu.
Znajdź ulubiony przedmiot swojego przeciwnika, omijaj zastawione
przez niego pułapki i wróć na miejsce startu przed nim!

## Specyfikacja techniczna

* Viewport 3D,
* projekcja ortagonalna (brak perspektywy),
* kamera przypominająca izometrię,
* otoczenie, mapa, postacie: modelowane w Blenderze.

Eksperymantalnie:
* sprawdzić postacie jako "billboardy 3D",
* sprawdzić jak będą wyglądała ortagonalna kamera, która się obraca.

## Gameplay loop (pętla gry)

**Etap przygotowania**

0. Menu gry. Gracz może wybrać: Nowa gra (idź do punktu 1), Wyjście (idź do punktu 10).

1. Gra rozpoczyna się od wyboru ulubionego przedmiotu oraz nadania imienia swojej postaci.
2. Gra czeka, aż każdy z gracz wybierze wygląd, nazwie postać oraz wybierze przedmioty dodatkowe.
3. Mapa wczytuje się.

**Etap konfiguracji**

4. Pierwszy gracz rozkłada przedmioty dodatkowe po mapie.
5. Drugi gracz rozkłada przedmioty dodatkowe po mapie.

**Etap rozgrywki**

6. Rozpoczyna się gra. Obu graczy chodzi wspólnie po domu, szukając ulubionych przedmiotów
	swoich przeciwników.
7. Wygrywa gracz, który jako pierwszy dobiegnie z ulubionym przedmiotem przeciwnika do punktu
	startowego.

**Etap zakończenia**

8. Gra kończy się pokazując zwyciężcę oraz czas spędzony w rozgrywce na ekranie.
9. Gra ładuje menu gry (idź do punktu 0).

10. Wyjście z gry. Aplikacja zamyka się.

## Systemy

### System podzielonego ekranu

Ekran gry podzielony jest na dwie części. Po jednej dla każdego gracza. Podczas rozgrywki
gracze będą wykonywac działania o których nie powinni wiedzieć ich przeciwnicy. W takich
sytuacjach gra poinformuje o tym na ekranie.

### System sterowania

1. Gra powinna obsługiwać dwa kontrolery gracza (*inputy*) w różnych konfiguracjach:

	- 2 graczy na 1 klawiaturze,
	- 1 gracz na klawiaturze, 1 gracz na padzie,
	- 2 graczy, każdy na swoim padzie.

2. Gra powinna obsługiwać możliwość zmiany sterowania podczas gry.

3. Dla prostoty, niestandardowe przypisywanie klawiszy __nie będzie__ wspierane.

### System wyboru ulubionego przedmiotu

[TODO]

### System wyboru przedmiotu dodatkowego

Przed rozgrywką, gracz może wybrać **przedmioty dodatkowe** pomagające mu w rozgrywce.
Każdy przedmiot należy do określonej **grupy** przedmiotów. Przed grą, każdy z graczy może
wybrać do **3** przedmiotów dodatkowych z dowolnej grupy przedmiotów. Przedmioty z jednej
grupy *mogą być* wybierane kilkukrotnie. Gracz może wybrać mniejszą ilość przedmiotów jeśli
tylko zechce.

#### Grupy przedmiotów dodatkowych

##### Klucze
	
Za pomocą kluczy można zamknąć dowolny *kontener*, po czym należy ukryć klucz w
dowolnym innym kontenerze.

##### Pułapki

Pułapkę można postawić na polu gry w trakcie rozgrywki. Pułapka staje się niewidoczna
po jej postawieniu. Gdy przeciwnik znajdzie się wystarczająco blisko pułapki, pułapka
uruchamia się, łapiąc i unieruchamiając przeciwnika na stały okres czasu. Pułapka nie
uruchamia się w przypadku, gdy zbliżającym się graczem jest jej właściciel.

Pułapek można używać również podczas samej rozgrywki (po etapie chowania przedmiotów i
i rozkładania pułapek).

### System ciepło-zimno

Podczas właściwej rozgrywki każdy z graczy będzie mógł okresowo sprawdzić jak daleko znajduje
się od ukrytego przedmiotu swojego przeciwnika. Dokładna lokalizacja nie będzie podawana.
Zamiast tego na ekranie będzie wyświetlała się krótka informacja: "zimno", "ciepło", "gorąco"
bądź "parzy" w zależności od odległości gracza od ukrytego przedmiotu.

System ten będzie musiał być zaimplementowany używając dynamicznego wyszukiwania ścieżek
(pathfinding), żeby uniknąć sytuacji w których przedmioty znajdujące się w niewielkiej odległości,
lecz niedostępne (np. za ścianą w innym pokoju) będą postrzegane te znajdujące się blisko.

### System poszukiwań

1. Gracz może schować przedmiot do jednego ze schowków (containers) na mapie gry.
   Kiedy gracz schowa swój przedmiot, nie będzie mógł go już wyciągnąć.
2. Gracz może znaleźć ulubiony przedmiot przeciwnika w jednym ze schowków na mapie gry.

   **Do przemyślenia:**
   * Czy przedmiot przeciwnika będzie jedynym przedmiotem na mapie gry?
   * Czy też będą tam losowe przedmioty?

3. Schowki powinny posiadać miejsce do którego można schować przedmiot (coś na kształt ekwipunku).
4. Gracz powinien posiadać możliwość podniesienia kilku przedmiotów (kilku kluczy oraz ulubionego
   przedmiotu przeciwnika).

### System pułapek

1. Gracz może zastawić pułapkę na swojego przeciwnika.
2. Gracz może wpaść w pułapkę swojego przeciwnika.
3. Zastawianie pułapki jest natychmiastowe.
4. Pułapke można zastawić już podczas samej rozgrywki (niekoniecznie na etapie przygotowania).
