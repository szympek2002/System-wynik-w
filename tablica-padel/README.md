# Tablica wyników InterPadel

Tablica wyników padla z panelem sędziego i statystykami. Działa jako aplikacja (ikonka na telefonie/komputerze), bez logowania. Wynik przechodzi na żywo między telefonem sędziego, telewizorem i OBS.

## Co jest w paczce

- `index.html` – cała aplikacja (ekran startowy, tablica, statystyki, panel sędziego)
- `manifest.webmanifest`, `sw.js`, `icons/` – pliki, dzięki którym da się ją zainstalować jako aplikację
- `.nojekyll` – pusty plik dla GitHub Pages

## Wrzucenie na GitHub Pages (jednorazowo, ok. 10 minut)

1. Zaloguj się na https://github.com (albo załóż darmowe konto).
2. Kliknij **+** w prawym górnym rogu → **New repository**.
   - Nazwa, np. `tablica-padel`
   - Zaznacz **Public** (darmowe GitHub Pages działa dla publicznych repozytoriów)
   - Kliknij **Create repository**.
3. Na stronie nowego repozytorium kliknij link **uploading an existing file**.
4. Rozpakuj paczkę i przeciągnij do okna **całą zawartość** folderu: `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md` i folder `icons`. Kliknij **Commit changes**.
   - Jeśli folder `icons` się nie przeciągnie, wejdź w **Add file → Upload files** jeszcze raz i przeciągnij sam folder.
5. Wejdź w **Settings → Pages**. W **Source** wybierz **Deploy from a branch**, branch **main**, folder **/ (root)** i kliknij **Save**.
6. Po 1–2 minutach na górze tej strony pojawi się adres, np. `https://twoj-login.github.io/tablica-padel/`. To adres twojej aplikacji.

## Pierwsze uruchomienie

1. Otwórz adres aplikacji i kliknij **Utwórz nową tablicę** – od razu otworzy się panel sędziego.
2. W **Ustawieniach meczu** wpisz turniej, rundę i pary, kliknij **Zapisz ustawienia**.
3. Na dole panelu, w **Linki do tej tablicy**, kopiujesz linki:
   - **Tablica wyników / Statystyki** – „Kopiuj” do telewizora, „Kopiuj dla OBS” do transmisji (przezroczyste tło)
   - **Panel sędziego** – prywatny link, tylko dla sędziego. Kto go ma, może zmieniać wynik.
4. Najlepiej jedna tablica na kort. Kolejny mecz zaczynasz przyciskiem **Nowy mecz** – linki się nie zmieniają, więc w OBS i na telewizorze ustawiasz je tylko raz.

## Instalacja jako aplikacja

- **Android (Chrome):** otwórz link sędziego → menu ⋮ → **Zainstaluj aplikację** / **Dodaj do ekranu głównego**.
- **iPhone (Safari):** otwórz adres aplikacji → **Udostępnij** → **Do ekranu początkowego**. Uruchom aplikację z ikonki i wklej link sędziego w polu **Masz link?** (zainstalowana aplikacja na iPhonie nie widzi tablic otwartych w Safari). Od tej chwili tablica jest na liście **Twoje tablice**.
- **Komputer (Chrome/Edge):** ikonka instalacji na końcu paska adresu.

## OBS

- Dodaj **Przeglądarkę** (źródło) z linkiem „Kopiuj dla OBS”.
- Nie trzeba żadnych filtrów ani logowania. Tło wokół tablicy jest przezroczyste, a karta statystyk półprzezroczysta.
- W polu „Własny CSS” zostaw domyślną zawartość OBS.

## Dobrze wiedzieć

- Wynik przechodzi przez darmowe, publiczne serwery wiadomości (HiveMQ, EMQX, Mosquitto). Aplikacja łączy się z trzema naraz, więc awaria jednego nie przeszkadza. Nie mają one jednak gwarancji działania.
- Każdy wpis sędziego jest podpisany kluczem z jego prywatnego linku – bez tego linku nikt nie zmieni wyniku, nawet jeśli zna link do oglądania.
- Panel sędziego zapisuje wynik także w telefonie. Gdy na chwilę zniknie internet, punkty dalej się liczą i zostaną wysłane po odzyskaniu połączenia.
- Zgubiony link sędziego: na urządzeniu, na którym tablica była otwarta, znajdziesz ją na ekranie startowym w **Twoje tablice**. Jeśli nigdzie jej nie ma, utwórz nową tablicę (dostaniesz nowe linki).
- Aktualizacja aplikacji: wgraj nowy `index.html` do repozytorium (**Add file → Upload files**). Linki do tablic się nie zmieniają.
