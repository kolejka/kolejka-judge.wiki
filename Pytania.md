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
1. [Zainstaluj](#skąd-się-bierze-biblioteka-kolejka-judge) bibliotekę `kolejka-judge`.
1. W opisie testu (najlepiej w pliku `test.yaml`, który ustala wspólne parametry dla wszystkich testów) dodaj wpis `kolejka`. Na przykład taki jak w tym pliku [test.yaml](https://raw.githubusercontent.com/kolejka/kolejka-judge/master/judges/generic/test.yaml).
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

Oprócz napisania skryptu testującego, trzeba zadbać o plik `tests.yaml`, który pozostaje w tym samym formacie co do tej pory, ale trzeba koniecznie w słowniku opisującym każdy z testów dodać polę `kolejka` zawierające słownik z następującymi wpisami:
* `image`: nazwa obrazka w systemie `docker` wewnątrz którego będzie się odbywać testowanie. Przygotowałem obrazki `kolejka/satori:judge` i `kolejka/satori:extended`, które przypominają środowiska, które były dostępne w starych skryptach testujących.
* `exclusive`: czy testowanie ma zajmować całą fizyczną czekerkę. Domyślnie, pojedyncza fizyczna czekerka może jednocześnie sprawdzać kilka zakolejkowanych zadań (pod warunkiem, że się mieszczą w dostępnych zasobach pamięciowych). Zadania które wymagają dokładnego pomiaru czasu powinny ustawić tę flagę na `true`.
* `requires`: lista tagów, które musi mieć czekerka, żeby mogła się zająć zadaniem. Wpisanie `'cpu:xeon e3-1270 v5'` gwarantuje nam, że testowanie odbędzie się na nowej farmie czekerek. Proponuję wpisywać ten tag domyślnie. Kiedy pojawią się inne czekerki (np. z kartami graficznymi), pojawią się też inne sensowne tagi do wykorzystania.
* `limits`: limity czasowe, pamięciowe dla procesu testowania. Uwaga, to nie są limity dla testowanych programów, tylko dla całego testowania. Powinny być trochę większe niż maksymalne limity w testowanych zadaniach.
Ustalenie niskich limitów pozwoli uruchomić kilka testowań jednocześnie na tej samej czekerce i przyspieszy ewentualne retesty.
* `satori/result`: to jest słownik, który definiuje które pola z wyniku mają być opublikowane jako wyniki testowania na `satori`. Proces testowania produkuje znacznie obszerniejszy wynik, a tu możemy wybrać pola widoczne na `satori`.

Przykładowy wpis `kolejka`, który można umieścić w pliku `test.yaml`:
```yaml
kolejka:
    image       : 'kolejka/satori:judge'
    exclusive   : false
    requires    : [ 'cpu:xeon e3-1270 v5' ]
    limits: 
        time        : '20s'
        memory      : '4G'
        swap        : 0
        cpus        : 4
        network     : false
        pids        : 256
        storage     : '2G'
        workspace   : '2G'
    satori:
        result:
            execute_time_real : '/io/executor/run/real_time'
            execute_time_cpu  : '/io/executor/run/cpu_time'
            execute_memory    : '/io/executor/run/memory'
            compile_log       : 'str:/builder/**/stdout,/builder/**/stderr'
            tool_log          : 'str:/io/generator/**/stdout,/io/generator/**/stderr,/io/verifier/**/stdout,/io/verifier/**/stderr,/io/hinter/**/stdout,/io/hinter/**/stderr'
            checker_log       : 'str:/io/checker/**/stdout,/io/checker/**/stderr'
            logs              : '/logs/logs'
```

Satori, kiedy zauważy, że test ma ustawiony parametr `kolejka`, to zamiast używać starych czekerek, przekazuje zadanie testowania do systemu [`kolejka`](https://github.com/kolejka/kolejka/), który uruchamia testy na nowych czekerkach. Kiedy `kolejka` obliczy wyniki testowania, są one z powrotem przekazywane do `satori`

### Jak wygląda skrypt judge?

W tej chwili skrypt generic_judge wygląda mniej więcej tak. Opatrzyłem go dodatkowymi komentarzami opisującymi kolejne etapy.
Warto zwrócić uwagę, jak dodawana są kolejne klocki z biblioteki. Ich działanie jest kontrolowane przez argumenty konstruktorów.
Zamierzam napisać dokumentację do poszczególnych klocków z dokładnym opisem parametrów, które można im przekazać.
```python
# # # Jest to uruchamialny skrypt w Pythonie 3
#!/usr/bin/env python3
# vim:ts=4:sts=4:sw=4:expandtab
# # # Następne kilka linijek zapewnia ładowanie biblioteki z pliku kolejka-judge
import os, sys
if __name__ == '__main__':
    sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), 'kolejka-judge'))
    from kolejka.judge import main
    main(__file__)
# # # Importowanie klas (klocków) z biblioteki
from kolejka.judge.commands import *
from kolejka.judge.parse import *
from kolejka.judge.tasks import *

# # # Główna funkcja testowania
def judge(args):
# # # Wyciąganie parametrów z opisu testu
    source_size_limit = parse_memory(args.test.get('source_size', '100K'))
    binary_size_limit = parse_memory(args.test.get('binary_size', '10M'))
    cpp_standard = args.test.get('cpp_standard', 'c++14')
    time_limit = parse_time(args.test.get('time', '10s'))
    memory_limit = parse_memory(args.test.get('memory', '1G'))
    one_second = parse_time('1s')
# # # Dodawanie kolejnych etapów 
    args.add_steps(
# # # Klocek przygotowujący system (dodaje potrzebnych użytkowników i katalogi w systemie)
        prepare=SystemPrepareTask(default_logs=False),
# # # Klocek przygotowujący rozwiązanie (umieszcza pliki w odpowiednim folderze, ustala prawa, ewentualnie rozpakowuje zip'a i dogrywa env)
        source=SolutionPrepareTask(source=args.solution, allow_extract=True, override=args.test.get('environment', None), limit_real_time='5s'),
        source_rules=SolutionSourceRulesTask(max_size=source_size_limit),
# # # Klocek kompilujący automatycznie (wybierze pierwszy z podklocków, który zadeklaruje że uda mu się skompilować rozwiązanie)
        builder=SolutionBuildAutoTask([
# # # Kompilacja CMake (jeśli jest plik CMakeLists.txt)
            [SolutionBuildCMakeTask, [], {}],
# # # Albo kompilacja make (jeśli jest plik Makefile)
            [SolutionBuildMakeTask, [], {}],
# # # Albo kompilacja g++ (jeśli jest plik *.cpp)
            [SolutionBuildGXXTask, [], {'standard': cpp_standard,}],
        ], limit_real_time='30s', limit_memory='512M'),
# # # Klocek sprawdzający, czy wynikowa binarka nie jest za duża
        build_rules=SolutionBuildRulesTask(max_size=binary_size_limit),
    )
    input_path = args.test.get('input', None)
    hint_path = args.test.get('hint', None)
    tool_override = args.test.get('tools',None)
# # # Opcjonalny klocek generatora
    if 'generator' in args.test:
        args.add_steps(
            generator=GeneratorTask(source=args.test['generator'], override=tool_override, input_path=input_path, limit_real_time='10s')
        )
        input_path = args.generator.output_path
# # # Opcjonalny klocek werydikatora wejścia
    if 'verifier' in args.test:
        args.add_steps(
            verifier=VerifierTask(source=args.test['verifier'], override=tool_override, input_path=input_path, limit_real_time='10s')
        )
# # # Klocek uruchamiający rozwiązanie
    args.add_steps(
        executor=SolutionExecutableTask(input_path=input_path, limit_cores=1, limit_cpu_time=time_limit, limit_real_time=time_limit+one_second, limit_memory=memory_limit)
    )
# # # Opcjonalny klocek generujący poprawne wyjście
    if 'hinter' in args.test:
        args.add_steps(
            hinter=HinterTask(source=args.test['hinter'], override=tool_override, input_path=input_path, limit_real_time=max(time_limit+one_second, parse_time('10s')))
        )
        hint_path = args.hinter.output_path
# # # Opcjonalny klocek czekera
    if 'checker' in args.test:
        args.add_steps(
            checker=CheckerTask(source=args.test['checker'], override=tool_override, input_path=input_path, hint_path=hint_path)
        )
    else:
        args.add_steps(
            checker=AnswerHintDiffTask(hint_path=hint_path)
        )
# # # Klocek zbierający logi do pliku logs.zip
    args.add_steps(logs=CollectLogsTask())
# # # Uruchomienie zdefiniowanego ciągu klocków
    result = args.run()
# # # Informacja na standardowe wyjście
    print('Result {} on test {}.'.format(result.status, args.id))
```

# Jak `satori` rozpoznaje nowy format?

Jeżeli w opisie testu znajduje się klucz `kolejka`, to `satori` użyje nowego systemu testowania. W związku z tym, testy ze starymi skryptami judge nie mogą mieć ustawionego tego klucza.

# Czy można mieszać testy w starym i nowym formacie?

Tak. To nie jest dobry pomysł, ale w jednym `TestSuite` różne testy mogą być w różnych formatach i uruchamiać się na różnych systemach testowania.

# Jakie oprogramowanie jest zainstalowane na czekerkach?

To teraz nieistotne. Istotne jest jakie oprogramowanie jest zainstalowane w obrazkach `docker`a, które zostały wpisane w `kolejka/image`. Można to teraz łatwo samemu sprawdzić instalując `docker`a i wykonując `docker run -it kolejka/satori:judge`. W ten sposób uruchamia się sesja w obrazku identycznym do tego, z którego korzystają czekerki.

# Jak dodać oprogramowanie do obrazków systemu?

Skrypty tworzące obrazki przygotowane przeze mnie są dostępne w projekcie [`kolejka-images`](http://github.com/kolejka/kolejka-images/). Jeżeli chcesz dodać oprogramowanie do obrazków, to pomóż mi zmodyfikować `Dockerfile` tworzący obrazki.
Jeżeli chcesz korzystać z zupełnie innego obrazka, to wystarczy, że jest on dostępny w repozytoriach `docker`a. Możesz też przygotować swój `Dockerfile`, który dodamy do `kolejka-images`.

# Skąd się bierze biblioteka `kolejka-judge`?

Nowe skrypty judge są programami, które można normalnie uruchamiać. Wymagają one biblioteki `kolejka-judge`, którą można:
* Zainstalować w systemie `Ubuntu` korzystając z repozytorium `ppa`:
```
sudo add-apt-repository --update ppa:kolejka/kolejka
sudo apt-get install python3-kolejkajudge
```
Tak zainstalowana biblioteka może być automatycznie aktualizowana przez system `apt`.
* Zainstalować używając `pip` (można zainstalować globalnie, lokalnie, albo w `venv` - nie ma to znaczenia):
```
pip3 install KolejkaJudge
```
Tak zainstalowana biblioteka nie będzie automatycznie aktualizowana. Aktualizację możesz wymusić poprzez:
```
pip3 install --upgrade KolejkaJudge
```
* Lub po prostu wgrać plik [`kolejka-judge`](https://kolejka.matinf.uj.edu.pl/kolejka-judge) do katalogu ze skryptem judge. Skrypt judge szuka tam tego pliku i automatycznie używa go do załadowania biblioteki.
Tak zainstalowaną bibliotekę możesz zaktualizować ściągając plik ponownie.

# Czy mogę zmienić kod biblioteki?

Chciałbym, żebyśmy utrzymywali wspólną wersję biblioteki. Kod źródłowy jest dostępny na [githubie](https://github.com/kolejka/kolejka-judge/). Będę dopisywał brakujące fragmenty, ale chętnie przyjmę każdą pomoc. Najlepiej w formie pull-request'ów.

Biblioteka ma istotne zależności względem systemu [`kolejka`](https://github.com/kolejka/kolejka/) z którym jest mocno związana.

# Czy moje skrypty będą działać z nowszymi wersjami biblioteki?

Będę się starał, żeby bilioteka była kompatybilna wstecznie.

# Czy można "zamrozić" wersję biblioteki `kolejka-judge`?

Tak, jeżeli do opisu testu oprócz skryptu judge dołączymy plik `kolejka-judge`, to testowanie użyje biblioteki z załączonego pliku. 

# Jak debugować nowe skrypty judge?

Nowe skrypty judge można uruchomić:
1. lokalnie - na swoim komputerze. Uruchomienie jest gorzej zabezpieczone, ale mamy fizyczny dostęp do wszystkich plików wygenerowanych w procesie testowania.
1. na `satori` - tak jak do tej pory, można wykorzystać `satori-problems` i mechanizm `TemporarySubmit`.
1. na `kolejka` - można pominąć `satori` i wysłać testy bezpośrednio do systemu `kolejka`. Testowanie odbywa się z pełnymi zabezpieczeniami i na tych samych czekerkach co w `satori`, a dostaniemy w ten sposób więcej informacji o przebiegu testów
1. na lokalnej czekerce.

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

### Jak uruchomić lokalną czekerkę?

Wymaga to trochę więcej pracy, ale jest możliwe. Po pierwsze trzeba zainstalować:
`docker`'a, `kolejka-observer` i `kolejka-worker`. Potem
```
./judge.py task tests.yaml solution.cp TASK
```
Stworzy zadanie systemu `kolejka` w katalogu TASK. Wykonanie:
```
kolejka-worker execute TASK RESULT
```
uruchomi sprawdzanie w kontenerze docker'a - dokładnie tak samo jak na prawdziwych czekerkach systemu `kolejka`.
