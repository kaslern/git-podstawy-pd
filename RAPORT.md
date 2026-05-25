# Zadanie 1
1 - Komenda "git init" zainicjowała nowe repozytorium Git w utworzonym katalogu, pojawił się ukryty folder .git w którym znajdują się historię commitów, konfiguracje repo, informacje o branchach i inne dane potrzebne do działania.
2 - Stan untracked to stan w którym plik juz istnieje lokalnie ale Git jeszczę go nie śledzi, a modified to plik który był już śledzony ale zostały wprowadzone w nim jakieś zmiany po ostatnim commicie.
3 - Staging area jest etapem przejsciowym zeby przygotować commit, wrzucamy wybrane pliki poprzez komende "git add" (może być ich wiele) i następnie zapisujemy komendą "git commit". Dzięki temu możemy uporządkować zmiany i tworzyć logiczne commity.
4 - Komenda "git log" pokazuje pełną historie commitów z pełnym hashem, autorem, datą i opisem. Komenda "git log --oneline" pokazuje skróconą wersje z krótkim hashem i tytułem commita w jednej linii.

# Zadanie 2 https://github.com/kaslern/git-zad2-github-intellij
1 - Remote to zdalne repozytorium które tworzymy na Githubie i możemy je synchronizować z naszym lokalnym komendami "push/pull"
2 - Flaga -u przy pierwszym git push ustawia śledzenie miedzy naszym lokalnym branchem main a zdalnym origin po jej ustawieniu można potem używać juz skróconej komendy "git push/pull" 
3 - Git remote -v pokazuje z jakim zdalnym repozytorium jest połączony nasz projekt i adres tego projektu. Fetch to adres używany do pobierania zmian a push do wysyłania.
4 - Github nie pozwala juz logować sie hasłem ze względów bezpieczeństwa, aktualnie uzywa się tokenów PAT, które działają jak hasło ale pozwalają określić zakres uprawnień i łatwo je uniewaznić.

# Zadanie 3 https://github.com/kaslern/git-zad3-branch
1 - Branch czyli gałąź to osobna wersja projektu na której pracujemy niezależnie od main, tworzymy branche zeby nie psuć głownej gałzi main, móc testować nowe rzeczy i łatwo wrócić, jeśli coś nie działa.
2 - Komenda git switch -c <nazwa> tworzy nową gałaź i od razu sie na nią przełącza a komenda git switch <nazwa> służy do przełączania się między gałęziami.
3 - W zespole można przyjąć taką konwencję:
main – stabilna wersja projektu
feature/nazwa-funkcji – nowe funkcje
bugfix/nazwa-błędu – poprawki błędów
hotfix/nazwa – szybkie pilne poprawki
Dobra konwencja jest ważna ponieważ od razu wiadomo do czego służy dana gałąź oraz jest porządek w projekcie co ulatwia współprace.
4 - Przy przełączaniu miedzy branchami możemy otrzymać pare kominikatów, Branch is up to date oznacza ze wszystko jest synchronizowane.
Branch is ahead oznacza lokalne commity które nie dostały push'a na Githuba
Branch is behind - oznacz ze na githubie są zmiany których nie mamy lokalnie.

# Zadanie 4
1 - Pull Request to prośba o włączenie zmian z jednej gałęzi do drugiej. PR używamy po to aby sprawdzić kod(Code review) przed dodaniem i uniknąć ewentualnych błedów w main, daje też możliwosć dyskusji i poprawek przed połączeniem
2 - Base to gałaź do której chcemy włączyć nasze zmiany, a Compare to gałaź z której bierzemy zmiany.
3 - Fast forward oznacza ze Github miał commity których nie było lokalnie na komputerze wiec Git je pobrał i zaktualizował gałąź main.
4 - Gałęzie feature usuwamy po merge aby nie robić bałąganu w repozytorium, mieć tylko aktualne gałęzie bo przy bardzo dużej ilości istnieje szansa pomyłki i pracy na złej gałęzi.

# Zadanie 5 https://github.com/kaslern/git-zad5-fetch-pull
1 - Git fetch pobiera zmienione pliki z repozytorium ale nie modyfikuje lokalnych plików, a git pull robi fetch i łączy pobrane zmiany z lokalnym repozytorium.
2 - Kiedy zacommitowałem zmiane w edytorze na Githubie, ale lokalnie miałem nadal poprzednią wersje pliku. Oznacza ze w pliku nastąpiły jakiess zmiany.
3 - Git zablokował pull i napisał ze mam lokalne zmiany które zostaną nadpisane jesli ich niezacommituje.
4 - Git fetch używamy gdy chcemy tylko sprawdzić jakie zmiany zaszły w repozytorium zdalnym ale nie chce mieszać tego z moją pracą, a git pull gdy chcemy od razu pobrać i zaktualizować wszystko do najnowszej wersji.

# Zadanie 6 https://github.com/kaslern/git-zad6-konflikt
1 - Konflikt powstaje gdy dwie gałęzie próują zmienić ten sam fragment tego samego pliku i Git nie wie którą ma wybrac. Powstaje kiedy np. ja zmieniam linie kodu w main, a ktoś zmienił dokładnie tą samą linię kodu w innej gałęzi więc przy merge git nie może tego połączyć.
2 - Wszystko pomiędzy <<<<<<HEAD a ====== to wersja z bieżącej gałęzi a wszystko pomiędzy ====== a >>>>>>> to wersja z mergowanej gałęzi.
3 - Wybrałem obie wersje jezyka z Niemieckim i angielskim ponieważ obie zawierały przydatne informacje a ich połączenie nie powodowało problemów w czytelności.
4 - 3-Panel w intelliJ pozwala łątwiej zobaczyć róznice miedzy wersjami, jest czytelniejszy niż terminal, mniejsze ryzyko pomyłki i jednym kliknieciem mozna wybrać która wersja.
5 - Git merge --abort przerywa trwający merge i cofa repozytorium do stanu sprzed rozpoczęcia łączenia. Użyje gdy coś poszło źle i chce zacząć od nowa.

# Zadanie 7 https://github.com/kaslern/git-zad7-gitignore
1 - .gitignore mówi Gitowi, które pliki ma ignorować i nie dodawać ich do repozytorium, jeśli dodam secrets.yml do .gitignore przed pierwszym commitem to git nie doda tego pliku do repozytorium
2 - Do repozytorium nigdy nie dodajemy plików z IDE, logów i raportów, plików systemowych, sekretów. Pliki te mogą zawierać pofune dane, zajmują niepotrzebnie miejsce i robią bałagan.
3 - Jesli był dodany przed uwzględnieniem go w .gitignore to musimy go usunać z repo komendą git rm --cached nazwa_pliku lub ręcznie.
4 - Sekret nadal istnieje w historii commitów i ktoś niepożądany może go odzyskać, dlatego trzeba zmienić hasło lub token który wyciekł.
