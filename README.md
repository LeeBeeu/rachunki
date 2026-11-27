# Rachunki – wspólne płatności domowe

Aplikacja na telefon (PWA) i stronę w przeglądarce do wspólnego planowania i odhaczania
stałych płatności: woda, prąd, czynsz, przedszkole, ubezpieczenia.

- Płatność dodajesz raz (kwota, dzień, co ile miesięcy), a pojawia się w każdym miesiącu, w którym trzeba ją zapłacić.
- Lista miesiąca jest pogrupowana: **Po terminie**, **Termin w ciągu 3 dni**, **Do zapłaty**, **Zapłacone**.
- Niezapłacone płatności z poprzednich miesięcy są w czerwonej ramce na górze, dopóki ktoś ich nie odhaczy.
- Kliknięcie kółka oznacza płatność jako zapłaconą. Widać, kto zapłacił i kiedy. Można cofnąć.
- Stuknięcie kwoty pozwala wpisać, ile faktycznie zapłacono i kiedy (np. prąd wyszedł drożej niż zwykle).
  Płatność bez kwoty (np. prąd, gaz) ma kwotę zmienną: przy odhaczaniu aplikacja pyta, ile zapłacono.
- **Jednorazowe wydatki** (naprawa, prezent, większe zakupy): przycisk **+ Dodaj → Jednorazowy wydatek**, z datą.
- **Odbiorca**: komu płacisz – firma albo osoba (np. Wodociągi Miejskie, pani Kasia). Pole podpowiada wpisanych już odbiorców.
- **Załączniki** (np. faktura, potwierdzenie przelewu): w oknie płatności (stuknij kwotę) → **+ Dodaj plik**.
  Zdjęcie z aparatu lub galerii (zmniejszane automatycznie) albo PDF do 5 MB, do 10 plików na płatność w miesiącu.
  Pliki są w Firestore (w częściach), więc działa to w darmowym planie Spark. Na liście widać znaczek 📎.
- **Kto płaci**: płatność można przypisać do konkretnej osoby (albo „Ktokolwiek”). Przy zapłacie zapisuje się,
  kto faktycznie zapłacił. Filtr **Moje do zapłaty** pokazuje tylko Twoje pozycje.
- **Dotyczy**: konkretne dziecko albo cała rodzina (lista dzieci w ☰ → Dzieci).
- **Forma płatności**: przelew albo gotówka – domyślna przy płatności, faktyczna przy zapłacie.
- **Kalendarz**: miesiąc w kratkach. Kolorowe kropki to terminy (zielona – zapłacone, czerwona – po terminie,
  żółta – termin w ciągu 3 dni, pusta – do zapłaty), ✓ to dzień, w którym coś zapłacono.
  Stuknięcie dnia pokazuje jego płatności; stuknięcie płatności pozwala ją zapłacić.
- **Historia**: wykres zapłat z 12 miesięcy, podział na kategorie, kto ile zapłacił, na kogo
  (dzieci / cała rodzina) i historia każdej płatności (np. jak zmieniał się prąd).
- Wszyscy domownicy widzą te same dane na żywo. Lista działa też bez internetu, a zmiany wysyłają się po odzyskaniu sieci.

## Publikacja

Projekt jest samodzielny i nie zależy od ClimbPhone. Najprościej trzymać go w osobnym repozytorium:

1. Na GitHubie utwórz puste repozytorium, np. `rachunki`.
2. Wgraj do niego zawartość tej gałęzi jako `main`.
3. **Settings → Pages → Source: GitHub Actions**. Workflow `.github/workflows/pages.yml` publikuje folder `app/`.

Adres będzie wtedy taki: **https://leebeeu.github.io/rachunki/**

**Usuwanie danych testowych:** ☰ → **Usuwanie danych**. Do wyboru: tylko historia zapłat (odhaczenia)
albo wszystko (płatności i zapłaty). Rodzina, dzieci i konto zostają. Trzeba wpisać słowo USUŃ – operacji nie da się cofnąć.

## Tryby działania

| Tryb | Kiedy | Dane |
|------|-------|------|
| lokalny | `app/js/firebase-config.js` zawiera `null` (tak jest teraz) | tylko w tej przeglądarce, do wypróbowania |
| wspólny | uzupełniony `app/js/firebase-config.js` | w Firebase, logowanie kontem Google, wspólne dla rodziny |

## Podłączenie Firebase (jednorazowo, ok. 10 minut)

Firebase to usługa Google z bazą danych i logowaniem. Plan darmowy (Spark) w zupełności
wystarcza dla rodziny i nie wymaga podawania karty.

1. Wejdź na https://console.firebase.google.com i kliknij **Utwórz projekt**, np. `nasze-rachunki`.
   Google Analytics możesz wyłączyć.
2. **Logowanie**: menu **Build → Authentication → Get started → Sign-in method**:
   - **Google** → włącz, wybierz swój e-mail pomocy i zapisz,
   - **Email/Password** → włącz (tylko pierwszy przełącznik, „Email link” niepotrzebny) i zapisz.
     To dla domowników bez konta Google.
3. **Dozwolona domena**: **Authentication → Settings → Authorized domains → Add domain** i wpisz
   `leebeeu.github.io`. (`localhost` jest już na liście, więc działa też podgląd na komputerze.)
4. **Baza danych**: **Build → Firestore Database → Create database**. Lokalizacja `europe-central2`
   (Warszawa) albo `eur3`, tryb **production**.
5. **Reguły dostępu**: w Firestore otwórz zakładkę **Rules**, zastąp całą treść zawartością pliku
   [`firestore.rules`](firestore.rules) i kliknij **Publish**. Bez tego nikt nie będzie miał dostępu.
6. **Klucze aplikacji**: ikona koła zębatego → **Project settings → Your apps → ikona `</>` (Web)**,
   nadaj nazwę, np. `rachunki` (Firebase Hosting nie jest potrzebny). Skopiuj obiekt `firebaseConfig`
   i wklej go do [`app/js/firebase-config.js`](app/js/firebase-config.js) w miejsce `null`:

   ```js
   export const firebaseConfig = {
     apiKey: 'AIza...',
     authDomain: 'nasze-rachunki.firebaseapp.com',
     projectId: 'nasze-rachunki',
     storageBucket: '...',
     messagingSenderId: '...',
     appId: '1:...:web:...',
   };
   ```

   Te wartości nie są tajne i mogą być w repozytorium. Dane chronią reguły z kroku 5.
7. Podbij `VERSION` w `app/sw.js` i wypchnij zmiany na gałąź `main`. GitHub Pages opublikuje aplikację.

### Aktualizacja reguł (załączniki)

Jeśli reguły były wklejone przed dodaniem załączników, wklej ponownie całą treść
[`firestore.rules`](firestore.rules) w Firestore → Rules i kliknij **Publish**.
Bez tego aplikacja działa, ale przycisk „Dodaj plik” jest ukryty, a w oknie płatności pojawia się podpowiedź.

## Pierwsze uruchomienie

1. Otwórz adres aplikacji (np. https://leebeeu.github.io/rachunki/) i zaloguj się kontem Google.
2. Kliknij **Utwórz wspólną listę** (np. „Nasz dom”).
3. **☰ → Rodzina**: dopisz adres Gmail żony i innych domowników.
4. Oni otwierają ten sam adres i logują się tym adresem: **przez Google** albo **e-mailem i hasłem**
   (zakładka „Załóż konto”, potem kliknięcie linku potwierdzającego w mailu). Od razu widzą wspólną listę.
   Potwierdzenie adresu jest wymagane, żeby nikt obcy nie założył konta na cudzy e-mail.

## Instalacja na telefonie

**Android (Chrome / Samsung Internet)**: otwórz adres aplikacji → menu ⋮ → **Zainstaluj aplikację**
(albo **Dodaj do ekranu głównego**). Ikona „Rachunki” pojawi się obok innych aplikacji.

**iPhone (Safari)**: przycisk Udostępnij → **Do ekranu początkowego**.

Na komputerze ten sam adres działa jak zwykła strona. W Chrome można ją też zainstalować
(ikona instalacji w pasku adresu).

## Podgląd na komputerze

```bash
npm start    # http://localhost:5174 (bez instalowania pakietów)
npm test     # testy obliczeń (tests/calc.test.mjs)
```

## Pliki

```
firestore.rules          ← reguły dostępu do wklejenia w konsoli Firebase
server.cjs               ← lokalny serwer do podglądu
tests/calc.test.mjs      ← testy obliczeń
app/                     ← cała aplikacja (to publikujesz)
  index.html, css/styles.css
  manifest.webmanifest   ← nazwa, ikony, tryb pełnoekranowy
  sw.js                  ← praca offline (podbij VERSION przy każdej publikacji)
  js/app.js              ← ekrany i obsługa zdarzeń
  js/calc.js             ← terminy, powtarzanie, statusy, podsumowanie, walidacja
  js/store.js            ← zapis: Firebase (wspólny) albo localStorage (lokalny)
  js/firebase-config.js  ← klucze projektu Firebase
```

## Czego jeszcze nie ma

- **Powiadomień push** (np. „jutro termin za wodę”). Wymagają Firebase Cloud Functions,
  a te działają tylko w płatnym planie Blaze (przy tej skali praktycznie 0 zł, ale trzeba podpiąć kartę).
  Na razie aplikacja pokazuje zaległości i bliskie terminy po otwarciu.

## Uwaga przy kilku aplikacjach na tej samej domenie

Wszystkie strony `leebeeu.github.io/...` mają wspólną pamięć podręczną (Cache Storage).
Service worker tej aplikacji usuwa tylko własne pamięci (`rachunki-*`). Jeśli inna aplikacja na tej samej
domenie przy aktualizacji kasuje wszystkie pamięci, Rachunki stracą pliki offline do następnego
uruchomienia z internetem. Dane i działanie online nie są zagrożone.
