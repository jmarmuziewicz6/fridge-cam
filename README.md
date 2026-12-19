# FRIDGE-CAM

**Inteligentny system zarządzania żywnością w gospodarstwach domowych**

Projekt zaliczeniowy z przedmiotu *Przedsiębiorczość i współpraca w zespole*.

Autorzy: [imiona i nazwiska członków zespołu]

## O aplikacji

FRIDGE-CAM pomaga ograniczyć marnowanie jedzenia, oszczędzać pieniądze i planować posiłki. Aplikacja prowadzi cyfrową listę produktów w domu, pilnuje terminów ważności i podpowiada przepisy z tego, co jest w lodówce.

## Funkcje

- **Moja lodówka** – lista produktów z kolorowymi terminami ważności (czerwony, pomarańczowy, zielony), wyszukiwarka, filtry i sortowanie.
- **Zjedzone / Wyrzucone** – z możliwością odjęcia części produktu, np. 1 z 5 bananów albo 50 g z 200 g sera.
- **Dodawanie produktów** – ręcznie z automatyczną podpowiedzią terminu ważności albo przez skan paragonu lub zdjęcie zakupów (w prototypie w trybie demonstracyjnym).
- **Przepisy** – 23 przepisy z ilościami i krokami, dobierane do zawartości lodówki, najpierw te, które ratują kończące się produkty. Przycisk „Ugotowane” odejmuje zużyte składniki.
- **Lista zakupów** – ostrzega przed kupnem produktu, który już jest w lodówce, i przenosi kupione rzeczy do lodówki.
- **Statystyki** – zjedzone i wyrzucone produkty, procent marnowania, szacowane oszczędności i wykres z ostatnich 4 tygodni.
- **Powiadomienie** o produktach, którym kończy się termin, przy każdym otwarciu aplikacji.

## Jak uruchomić

Otwórz adres strony na telefonie i dodaj aplikację do ekranu głównego:

- **iPhone (Safari):** Udostępnij → „Do ekranu początkowego”
- **Android (Chrome):** menu ⋮ → „Zainstaluj aplikację”

Aplikacja działa na pełnym ekranie, także bez internetu. Dane zapisują się tylko na danym urządzeniu.

## Technologia

HTML, CSS i JavaScript w jednym pliku, bez serwera. Dane w pamięci przeglądarki (localStorage). Instalacja na telefonie jako PWA (manifest i service worker).

## Dalszy rozwój

Prawdziwe rozpoznawanie paragonów przez AI, kamera w lodówce, integracja ze sklepami internetowymi i wspólna lista dla domowników.
