# Co się dzieje?

Włączyłem obsługę nowego formatu do opisu testów na `satori`.
Format nazywa się [`kolejka-judge`](https://github.com/kolejka/kolejka-judge/) i ma zastąpić stare skrypty `judge.py`.

# Czy trzeba coś zrobić?

Tak. Stare testy opisane w skryptach `judge.py` wciąż działają, ale przestaną. Trzeba je przepisać na nowy format i nie potrafię zrobić tego automatycznie. W wielu przypadkach będzie to stosunkowo łatwe. W niektórych będzie to trudne, a czasem niemożliwe.

# Kiedy?

Chciałbym żeby wszystkie kursy w przyszłym roku używały już tylko nowego formatu do opisu testów.

# Kto to zrobił?

Chciałbym podziękować panu Tomaszowi Zielińskiemu, który przeczytał wszystkie nasze stare skrypty, zaprojektował nowy format opisu testów i zaimplementował bibliotekę `kolejka-judge`.

# Dlaczego?

Stary format testów się zużył. Jest niewygodny i nie da się go naprawić. Nowy format testów pozwala na:
* Łatwiejsze przygotowywanie testów - mniej kodu w skrypcie, więcej w towarzyszącej bibliotece pomocniczej (która będzie wspólna dla wszystkich skryptów).
* Łatwiejsze debugowanie testów - znacznie lepsze logi do analizy wykonania testów.
* Możliwość uruchamiania i debugowania testów lokalnie - skrypt judge można po prostu odpalić na swoim komputerze i przeprowadzić testowanie (ze słabszymi zabezpieczeniami, ale jednak).
* Możliwość wykorzystania różnych obrazków systemu - testowanie można przeprowadzić w dowolnym obrazku `docker`a.
* Możliwość wykorzystania różnych czekerek - test definiuje na jakiej fizycznej maszynie ma się wykonać i będziemy mogli przez to używać różnych.

# Jak przełączyć się na nowy format w 10 minut?

Jeżeli testowanie jest oparte o skrypt podobny do generic_judge'a, to:
1. Upewnij się, że korzystasz z najnowszego [`satori-problems`](https://satori.tcs.uj.edu.pl/satori-problems). Starsze wersje nie będą potrafiły obsłużyć testów w nowym formacie.
1. Ściągnij nowy skrypt judge. Na przykład [generic_judge.py](https://raw.githubusercontent.com/kolejka/kolejka-judge/master/judges/generic/judge.py) i zastąp nim stary skrypty `judge.py`.
1. Ściągnij bibliotekę [kolejka-judge](https://kolejka.matinf.uj.edu.pl/kolejka-judge) i umieść ją w tym samym folderze co skrypt `judge.py`.
1. W opisie testu (najlepiej w pliku `test.yaml`, który ustala wspólne parametry dla wszystkich testów) dodaj wpis `kolejka`. Na przykład taki jak w tym pliku [test.yaml](https://github.com/kolejka/kolejka-judge/blob/master/judges/generic/tests/1/tests/test.yaml).
1. Sprawdź działanie skryptu na `satori` wykonując tak jak do tej pory
`satori-problems test -v tests.yaml sol.cpp`
1. Dobierz nowe limity czasowe. Testowanie odbywa się na nowych czekerkach, które mają szybsze procesory.
1. Wgraj nowe testy wykonujące tak jak do tej pory `satori-problems sync mapping.yaml`

# Czy wszystkie skrypty da się przetłumaczyć na nowy format?

Jeszcze nie. Biblioteka `kolejka-judge` wspiera w tej chwili tylko najprostsze scenariusze testowania (C, C++, Pascal, make, CMake, generatory, weryfikatory, hintery, czekery, zipy, envy). Brakuje obsługi wielu języków programowania, bibliotek, platformy CUDA i innych. Będziemy ją rozwijać tak, żeby mogła obsłużyć wszystko to co w starym formacie.

# Co zrobić z nietypowymi skryptami judge?

Skontaktuj się. Ustalimy, które fragmenty powinny wylądować we wspólnej bibliotece, a które w Twoim skrypcie i jak je najlepiej wyrazić.

# Jak dodać wsparcie dla innych języków programowania?

Skontaktuj się. Ustalimy jakie oprogramowanie jest potrzebne, jak powinna wyglądać kompilacja i jak potem wygląda uruchamianie skompilowanego programu, a potem wzbogacimy bibliotekę `kolejka-judge`. 

# Jak to działa?

Skrypty w nowym formacie to nadal skrypty w Pythonie, które wykorzystują bibliotekę [`kolejka-judge`](https://github.com/kolejka/kolejka-judge/). Projektując skrypt testujący piszemy funkcję `judge(args)`, która ma dostęp do obiektu `args` zawierającego informacje o teście i submicie i dodajemy kolejne klocki (`Task`i dostarczone przez bibliotekę) poprzez `args.add_steps` i w końcu wywołujemy `args.run`. Poszczególne klocki realizują kolejne fragmenty procesu testowania (jak przygotowanie źródeł, kompilacja, wykonanie programów pomocniczych, etc.)

Oprócz napisania skryptu testującego, powinniśmy zadbać o pola w słowniku `kolejka` w specyfikacji testu:
* `image`: nazwa obrazka w systemie `docker` wewnątrz którego będzie się odbywać testowanie. Przygotowałem obrazki `kolejka/satori:judge` i `kolejka/satori:extended`, które przypominają środowiska, które były dostępne w starych skryptach testujących.
* `exclusive`: czy testowanie ma zajmować całą fizyczną czekerkę. Domyślnie, pojedyncza fizyczna czekerka może jednocześnie sprawdzać kilka zakolejkowanych zadań (pod warunkiem, że się mieszczą w dostępnych zasobach pamięciowych). Zadania które wymagają dokładnego pomiaru czasu powinny ustawić tę flagę na `true`.
* `requires`: lista tagów, które musi mieć czekerka, żeby mogła się zająć zadaniem. Wpisanie `'cpu:xeon e3-1270 v5'` gwarantuje nam, że testowanie odbędzie się na nowej farmie czekerek. Proponuję wpisywać ten tag domyślnie. Kiedy pojawią się inne czekerki (np. z kartami graficznymi), pojawią się też inne sensowne tagi do wykorzystania.
* `limits`: limity czasowe, pamięciowe dla procesu testowania. Uwaga, to nie są limity dla testowanych programów, tylko dla całego testowania. Powinny być trochę większe niż maksymalne limity w testowanych zadaniach.
Ustalenie niskich limitów pozwoli uruchomić kilka testowań jednocześnie na tej samej czekerce i przyspieszy ewentualne retesty.
* `satori/result`: to jest słownik, który definiuje które pola z wyniku mają być opublikowane jako wyniki testowania na `satori`. Proces testowania produkuje znacznie obszerniejszy wynik, a tu możemy wybrać pola widoczne na `satori`.

Satori, kiedy zauważy, że test ma ustawiony parametr `kolejka`, to zamiast używać starych czekerek, przekazuje zadanie testowania do systemu [`kolejka`](https://github.com/kolejka/kolejka/), który uruchamia testy na nowych czekerkach. Kiedy `kolejka` obliczy wyniki testowania, są one z powrotem przekazywane do `satori`

### Jak `satori` rozpoznaje nowy format?

Jeżeli w opisie testu znajduje się klucz `kolejka`, to `satori` użyje nowego systemu testowania. W związku z tym, testy ze starymi skryptami judge nie mogą mieć ustawionego tego klucza.

### Czy można mieszać testy w starym i nowym formacie?

Tak. To nie jest dobry pomysł, ale w jednym `TestSuite` różne testy mogą być w różnych formatach i uruchamiać się na różnych systemach testowania.

### Jakie oprogramowanie jest zainstalowane na czekerkach?

To teraz nieistotne. Istotne jest jakie oprogramowanie jest zainstalowane w obrazkach `docker`a, które zostały wpisane w `kolejka/image`. Można to teraz łatwo samemu sprawdzić instalując `docker`a i wykonując `docker run -it kolejka/satori:judge`. W ten sposób uruchamia się sesja w obrazku identycznym do tego, z którego korzystają czekerki.

### Jak dodać oprogramowanie do obrazków systemu?

Skrypty tworzące obrazki przygotowane przeze mnie są dostępne w projekcie [`kolejka-images`](http://github.com/kolejka/kolejka-images/). Jeżeli chcesz dodać oprogramowanie do obrazków, to pomóż mi zmodyfikować `Dockerfile` tworzący obrazki.
Jeżeli chcesz korzystać z zupełnie innego obrazka, to wystarczy, że jest on dostępny w repozytoriach `docker`a. Możesz też przygotować swój `Dockerfile`, który dodamy do `kolejka-images`.

### Skąd się bierze biblioteka `kolejka-judge`?

Nowe skrypty judge są programami, które można normalnie uruchamiać. Wymagają one biblioteki `kolejka-judge`, którą można:
* Zainstalować używając `pip` (można zainstalować globalnie, lokalnie, albo w `venv` - nie ma to znaczenia):
```
pip3 install KolejkaJudge
```
* Zainstalować w systemie `Ubuntu` korzystając z repozytorium `ppa`:
```
sudo add-apt-repository --update ppa:kolejka/kolejka
sudo apt-get install python3-kolejkajudge
```
* Lub po prostu wgrać plik [`kolejka-judge`](https://kolejka.matinf.uj.edu.pl/kolejka-judge) do katalogu ze skryptem judge. Skrypt judge szuka tam tego pliku i automatycznie używa go do załadowania biblioteki.

### Czy moje skrypty będą działać z nowszymi wersjami biblioteki?

Będę się starał, żeby bilioteka była kompatybilna wstecznie.

### Czy można zamrozić wersję biblioteki `kolejka-judge`?

Tak, jeżeli do opisu testu oprócz skryptu judge dołączymy plik `kolejka-judge`, to testowanie użyje biblioteki z załączonego pliku. 

### Jakich obrazków systemowych używać?

Wykorzystuj


# Jak debugować nowe skrypty judge?

Nowe skrypty judge można uruchomić:
1. lokalnie - na swoim komputerze. Uruchomienie jest gorzej zabezpieczone, ale mamy fizyczny dostęp do wszystkich plików wygenerowanych w procesie testowania.
1. na `satori` - tak jak do tej pory, można wykorzystać `satori-problems` i mechanizm `TemporarySubmit`.
1. na `kolejka` - można pominąć `satori` i wysłać testy bezpośrednio do systemu `kolejka`. Testowanie odbywa się z pełnymi zabezpieczeniami i na tych samych czekerkach co w `satori`, a dostaniemy w ten sposób więcej informacji o przebiegu testów

### Jak uruchomić testy lokalnie?

Uruchom skrypt judge. Na przykład tak:
```
./judge.py execute tests.yaml solution.cpp RESULT
```
W katalogu `RESULT` znajdziesz wszystkie informacje o przebiegu testowania.

### Jak uruchomić testy na `satori`?

```
satori-problems test --verbose tests.yaml solution.cpp
```

### Jak uruchomić testy na `kolejka`?

```
./judge.py --debug client tests.yaml solution.cpp RESULT
```
W katalogu `RESULT` możesz zobaczyć wynik testowania dostarczony przez system `kolejka`.