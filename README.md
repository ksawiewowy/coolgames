# coolgames • Przełęcz

**[Pobierz coolgames-online.exe na Windows 64-bit](https://github.com/ksawiewowy/coolgames/releases/latest/download/coolgames-online.exe)**

Darmowa wersja testowa gry samochodowej. Launcher pobiera około 336 MB przy pierwszej instalacji. Do instalacji i aktualizacji nie potrzebujesz konta GitHub, Tailscale, programu playit ani edytora Unreal Engine.

1. Uruchom pobrany plik. Wybierz **Nowa instalacja** albo **Mam już grę** i wskaż plik Przelecz.exe.
2. Przy kolejnych uruchomieniach używaj **coolgames online**. Jeśli masz starą wersję launchera z Tailscale, pobierz nowy launcher jeden raz i wskaż tę samą grę.
3. **Tab → 7 → Enter** otwiera Zatokę. W garażu **O** przełącza między trybem online a solo. **F** podczas jazdy otwiera mapę graczy.

## Zatoka online

**Dołączasz bez kodu i bez Tailscale.** Gra sama pobiera adres serwera. Możecie grać z różnych sieci, gdy laptop gospodarza jest włączony, ma internet i działa na nim serwer z tunelem playit. Do publicznej Zatoki mogą dołączyć także osoby spoza Twojej grupy.

Zatoka ma 6 miejsc. Inni gracze widzą model i pozycję Twojego auta, ruch, światła i przydzielony pseudonim. Od wersji 10 auta graczy mogą się zderzać i ulegać uszkodzeniom. Po wspólnym starcie najpierw odjedźcie od siebie na kilka metrów. Ruch NPC jest lokalny. Oddzielny tryb wyścigów dla dwóch osób pod klawiszem B korzysta z sieci LAN lub Tailscale.

## Wersja 11

Przytrzymaj **Shift** razem z gazem. Nitro podnosi limit prędkości o 25 km/h, a pomarańczowy pasek pokazuje zapas. Puść Shift, żeby odnowić zapas. Po całkowitym wyczerpaniu ładowanie trwa 20 sekund.

Na Grani Sokoła pojawiły się nowe zakręty, osady i trzy dodatkowe drogi. Przed wspólną jazdą uruchomcie coolgames online na obu komputerach, aby mieć ten sam układ dróg.

## Tankowanie i naprawa w Zatoce

- **K** wyznacza kierunek do najbliższej z 50 stacji. Zatrzymaj się przy dystrybutorze. Gdy zabraknie paliwa, **P** holuje auto na stację.
- **L** wskazuje najbliższy z 50 warsztatów. Zaczekaj na otwarcie bramy, wjedź do środka i zatrzymaj auto. Po naprawie wycofaj.
- **R** przywraca samochód na drogę z dotychczasowymi uszkodzeniami.

## Pobieranie

W sekcji Releases pobierz tylko **coolgames-online.exe**. Launcher sam odczytuje podpisaną listę i pobiera potrzebne fragmenty. Plik launchera nie ma certyfikatu Authenticode. Pobieraj go wyłącznie z zaufanego źródła. Gdy brakuje bibliotek Microsoft Visual C++, w zainstalowanej grze znajdziesz instalator w folderze Engine/Extras/Redist/en-us.
