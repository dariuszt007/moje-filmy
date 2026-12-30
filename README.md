# Moje filmy

Prywatna biblioteka filmów z YouTube. Wklejasz link, tytuł wpisuje się sam
z YouTube (możesz go zmienić), wybierasz kategorię, folder i playlistę.
Film odtwarza się na tej samej stronie, a następny z kolejki włącza się
automatycznie. Biblioteka jest ta sama na każdym urządzeniu po zalogowaniu
kontem Google.

Adres docelowy: **https://dariuszt007.github.io/moje-filmy/**

## Co potrafi strona

- Zakładki **Filmy / Foldery / Playlisty**, duży biały tekst na czarnym tle,
  duże przyciski (dobrze czytelne na telefonie).
- Dodawanie filmu z linku YouTube: tytuł i autor pobierane automatycznie,
  tytuł można zmienić; wybór kategorii, folderu i playlisty.
- Sortowanie A–Z / Z–A według tytułu, autora, kategorii, folderu i daty
  dodania; filtry po kategorii, autorze, folderze i obejrzeniu;
  wyszukiwarka po tytule.
- Oznaczanie „obejrzany”, edycja tytułu/kategorii/folderu, usuwanie filmu.
- Foldery i playlisty: tworzenie, zmiana nazwy, usuwanie; kolejność
  w playliście strzałkami w górę/w dół; dodawanie i usuwanie filmu
  z playlisty.
- **Wspólne playlisty**: na zakładce Playlisty, w sekcji „Wspólne
  playlisty”, możesz utworzyć playlistę i wybrać z listy zaakceptowanych
  osób, kto może ją współedytować. Współedytorzy widzą ją u siebie,
  mogą odtwarzać (w kolejności albo losowo 🔀), dodawać filmy
  wklejając link z YouTube, usuwać pozycje, zmieniać kolejność
  i nazwę oraz opuścić playlistę. Skład współedytorów zmienia
  tylko właściciel playlisty (tylko spośród kont zatwierdzonych przez
  administratora). Właściciel może usunąć playlistę dla wszystkich. Zmiany
  pojawiają się u innych na żywo. Przy playliście widać właściciela
  i współedytorów.
- Odtwarzacz na tej samej stronie (bez otwierania youtube.com):
  przyciski Poprzedni / Następny / Zamknij, kolejka pod filmem,
  następny film z kolejki startuje sam, pełny ekran utrzymuje się
  przy przejściu do następnego filmu. Odtwarzanie w kolejności albo
  losowo (🔀). W poziomie film wypełnia cały widok.
- Interfejs po polsku, japońsku albo angielsku — automatycznie według
  języka przeglądarki.

## Logowanie i zatwierdzanie

- Logowanie kontem **Google** (Firebase Authentication).
- Dostęp ma tylko Dariusz i wybrane przez niego osoby. Nowa osoba po
  pierwszym zalogowaniu ma status **oczekujący** i widzi tylko ekran
  oczekiwania — nie widzi żadnej biblioteki.
- Administrator (**dariusz.warsaw@gmail.com**) widzi dzwonek z liczbą
  oczekujących i w panelu użytkowników zatwierdza, odrzuca albo cofa
  dostęp.
- Każda zatwierdzona osoba ma **własną, osobną bibliotekę**. Nikt nie
  widzi cudzej biblioteki — administrator też nie; administrator tylko
  zatwierdza konta. Wyjątkiem są wspólne playlisty, które właściciel
  sam udostępnia wybranym zaakceptowanym osobom do współedycji.

## Tryb testowy (bez Firebase)

Dopóki w `index.html` jest `const FIREBASE_CONFIG = null;`, strona działa
w **trybie testowym**: bez logowania, filmy zapisują się tylko w pamięci
tej przeglądarki na tym urządzeniu (localStorage), a na górze widać
wyraźny baner o trybie testowym. Dzięki temu można od razu przetestować
odtwarzanie, np. w Safari na iPhonie. Po wpisaniu prawdziwego configu
tryb testowy znika i działa pełne logowanie z bazą Firestore. Wspólne
playlisty w trybie testowym nie działają — sekcja pokazuje tylko
informację, że są dostępne po zalogowaniu kontem Google.

## Konfiguracja Firebase (krok po kroku)

1. Wejdź na https://console.firebase.google.com i utwórz nowy projekt
   (np. o nazwie `moje-filmy`). Google Analytics nie jest potrzebne.
2. W projekcie dodaj **aplikację internetową** (ikona `</>`), nazwij ją
   np. `Moje filmy`. Firebase pokaże obiekt `firebaseConfig` — skopiuj go.
3. W `index.html` znajdź wyraźnie oznaczone miejsce
   `const FIREBASE_CONFIG = null;` i zastąp `null` skopiowanym obiektem,
   np. `const FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", ... };`
4. W konsoli Firebase: **Authentication → Get started → Sign-in method**
   włącz dostawcę **Google**.
5. W **Authentication → Settings → Authorized domains** dodaj domenę
   `dariuszt007.github.io`.
6. Utwórz bazę **Firestore Database** (tryb produkcyjny, region np.
   `asia-northeast2` — Osaka).
7. W **Firestore Database → Rules** wklej całą zawartość pliku
   `firestore.rules` z tego repozytorium i kliknij **Publish**.
8. Wgraj pliki na GitHub (repozytorium `moje-filmy`, GitHub Pages
   z gałęzi `main`, katalog główny) i otwórz
   https://dariuszt007.github.io/moje-filmy/
9. Zaloguj się kontem **dariusz.warsaw@gmail.com** — jako administrator
   masz od razu dostęp i panel użytkowników pod dzwonkiem.

## Model danych (Firestore)

- `users/{uid}` — `email`, `displayName`, `status`
  (`pending` / `approved` / `rejected`), `createdAt`, `lastSeen`.
- `users/{uid}/videos/{id}` — `videoId`, `url`, `title`, `youtubeTitle`,
  `author`, `category`, `folderId`, `watched`, `createdAt`.
- `users/{uid}/folders/{id}` — `name`.
- `users/{uid}/playlists/{id}` — `name`, `items` (tablica id filmów
  w kolejności odtwarzania).
- `sharedPlaylists/{id}` — wspólna playlista: `name`, `ownerUid`,
  `ownerEmail`, `memberUids` (uid współedytorów, bez właściciela),
  `items` (tablica samodzielnych pozycji `{videoId, title, author}` —
  nie id dokumentów z cudzej biblioteki, bo współedytor nie ma do niej
  dostępu), `createdAt`, `updatedAt`.

Reguły dostępu są w pliku `firestore.rules`: użytkownik tworzy własny
dokument tylko jako `pending` (administrator jako `approved`), nie może
sam zmienić statusu, administrator listuje użytkowników i zmienia
statusy, a podkolekcje biblioteki widzi i zmienia tylko ich zatwierdzony
właściciel. Zatwierdzone osoby mogą czytać dokumenty `users`
(nazwa/e-mail/status), bo lista zaakceptowanych osób służy do wyboru
współedytorów. Wspólną playlistę czyta tylko jej zatwierdzony
właściciel albo współedytor; tworzy ją zatwierdzona osoba jako
właściciel samego siebie; skład (`memberUids`) zmienia tylko
właściciel, nazwę i pozycje właściciel i każdy współedytor
(współedytor może też opuścić playlistę), ale pola
`ownerUid`/`ownerEmail` są niezmienne, a właściciel nigdy nie
trafia do `memberUids`. Konto nowej osoby nadal zatwierdza tylko
administrator. Usuwa playlistę tylko właściciel.
Wszystko poza kolekcjami `users` i `sharedPlaylists` jest zamknięte.

## Pliki

- `index.html` — cała strona w jednym pliku (HTML + CSS + JavaScript).
- `firestore.rules` — reguły bezpieczeństwa Firestore.
- `README.md` — ten opis.
