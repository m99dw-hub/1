# REQUIREMENTS.md — Specyfikacja Wymagań Aplikacji MI

> Ten plik jest prowadzony automatycznie przez agenta Analityka Wymagań.
> Każde nowe zadanie od użytkownika jest sprawdzane pod kątem zgodności
> z tą listą; nowa funkcjonalność dopisuje kolejny punkt.

---

## Meta / Informacje o dokumencie

| Pole | Wartość |
|---|---|
| Wersja dokumentu | 1.1.0 |
| Data ostatniej aktualizacji | 2025-01-31 |
| Standard | IEEE 830 / IREB |
| Właściciel | Agent Analityka Wymagań |
| Status dokumentu | Draft |

### Historia zmian dokumentu

| Wersja | Data | Autor | Opis zmian |
|---|---|---|---|
| 1.0.0 | 2025-01-30 | Agent Analityka | Utworzenie dokumentu; dodanie FR-001, FR-002, FR-003 |
| 1.0.1 | 2025-01-30 | Agent Analityka | Dodanie FR-004 — synchronizacja identyfikatorów XLSX/MD |
| 1.1.0 | 2025-01-31 | Agent Analityka | Dodanie FR-005 — dodawanie nowych elementów; rozbudowa struktury IEEE 830 / IREB |

---

## Spis treści

1. [BR — Wymagania biznesowe](#1-br--wymagania-biznesowe)
2. [UR — Wymagania użytkownika](#2-ur--wymagania-użytkownika)
3. [FR — Wymagania funkcjonalne](#3-fr--wymagania-funkcjonalne)
4. [NFR — Wymagania niefunkcjonalne](#4-nfr--wymagania-niefunkcjonalne)
5. [UIR — Wymagania interfejsu użytkownika](#5-uir--wymagania-interfejsu-użytkownika)
6. [ACR — Wymagania dostępności](#6-acr--wymagania-dostępności)
7. [DR — Wymagania danych](#7-dr--wymagania-danych)
8. [IR — Wymagania integracji](#8-ir--wymagania-integracji)
9. [CR — Wymagania zgodności i regulacji](#9-cr--wymagania-zgodności-i-regulacji)
10. [OPR — Wymagania operacyjne i wdrożeniowe](#10-opr--wymagania-operacyjne-i-wdrożeniowe)

---

## 1. BR — Wymagania biznesowe

**Opis kategorii:** Wymagania biznesowe definiują cele i korzyści, które organizacja lub interesariusze chcą osiągnąć dzięki systemowi. Odpowiadają na pytanie "dlaczego" system jest budowany. Stanowią podstawę do oceny, czy projekt przynosi oczekiwaną wartość.

| ID | Wymaganie | Priorytet | Status | Uwagi |
|---|---|---|---|---|
| BR-001 | Aplikacja umożliwia zarządzanie danymi w sposób spójny między formatem XLSX a MD, eliminując rozbieżności i błędy ręcznej edycji | Must Have | Draft | Powiązane z FR-004 |
| BR-002 | Aplikacja zapewnia użytkownikowi komfortowe środowisko pracy dostosowane do preferencji wyświetlania (tryb jasny/ciemny) | Should Have | Draft | Powiązane z FR-001, FR-002 |
| BR-003 | System umożliwia rozbudowę zbioru danych przez dodawanie nowych elementów bez konieczności ręcznej edycji plików | Must Have | Draft | Powiązane z FR-005 |
| BR-004 | [Przykładowy placeholder — opis wymagania biznesowego] | Could Have | Draft | - |

---

## 2. UR — Wymagania użytkownika

**Opis kategorii:** Wymagania użytkownika opisują zadania i cele, które użytkownik końcowy chce realizować przy pomocy systemu. Formułowane są z perspektywy użytkownika, często w postaci user stories lub scenariuszy użycia. Odpowiadają na pytanie "co użytkownik chce robić".

| ID | Wymaganie | Priorytet | Status | Uwagi |
|---|---|---|---|---|
| UR-001 | Jako użytkownik chcę móc przełączać się między trybem jasnym a ciemnym, aby dostosować wygląd aplikacji do warunków otoczenia | Must Have | Draft | Powiązane z FR-001 |
| UR-002 | Jako użytkownik chcę, aby moje preferencje dotyczące trybu wyświetlania były zapamiętywane, abym nie musiał ich ustawiać przy każdym uruchomieniu | Must Have | Draft | Powiązane z FR-002 |
| UR-003 | Jako użytkownik chcę móc dodawać nowe elementy do aplikacji i mieć pewność, że zostaną one zapisane zarówno w pliku XLSX, jak i MD | Must Have | Draft | Powiązane z FR-005, FR-004 |
| UR-004 | Jako użytkownik chcę mieć dostęp do danych zainicjalizowanych z plików startowych repozytorium | Should Have | Draft | Powiązane z FR-003 |
| UR-005 | [Przykładowy placeholder — opis wymagania użytkownika] | Could Have | Draft | - |

---

## 3. FR — Wymagania funkcjonalne

**Opis kategorii:** Wymagania funkcjonalne określają konkretne zachowania, funkcje i operacje, które system musi realizować. Opisują "co system robi" — jakie dane przetwarza, jakie akcje wykonuje i jakie wyniki zwraca. Każde wymaganie funkcjonalne powinno być jednoznaczne, mierzalne i weryfikowalne.

| ID | Wymaganie | Priorytet | Status | Uwagi |
|---|---|---|---|---|
| FR-001 | Użytkownik może ręcznie zmieniać tryb wyświetlania (jasny/ciemny) poprzez dedykowany przełącznik w interfejsie aplikacji | Must Have | Draft | Powiązane z UR-001, UIR-001 |
| FR-002 | Preferencja trybu wyświetlania użytkownika jest zapisywana lokalnie (DataStore/SharedPreferences) i przywracana automatycznie przy kolejnym uruchomieniu aplikacji | Must Have | Draft | Powiązane z UR-002, DR-001 |
| FR-003 | Aplikacja korzysta z plików startowych dostępnych w repozytorium (REQUIREMENTS.md, REQUIREMENTS.xlsx) jako źródła danych inicjalnych | Must Have | Draft | Powiązane z IR-001 |
| FR-004 | Aplikacja odczytuje dane z pliku XLSX i synchronizuje je z zawartością pliku MD, utrzymując identyczne identyfikatory rekordów w obu formatach | Must Have | Draft | Powiązane z DR-002, IR-002 |
| FR-005 | Użytkownik może dodawać nowe elementy do aplikacji; każdy nowy element jest persystowany jednocześnie w pliku XLSX i w pliku MD z zachowaniem spójnych identyfikatorów | Must Have | Draft | Powiązane z UR-003, DR-003 |
| FR-006 | [Przykładowy placeholder — opis wymagania funkcjonalnego] | Could Have | Draft | - |

---

## 4. NFR — Wymagania niefunkcjonalne

**Opis kategorii:** Wymagania niefunkcjonalne określają właściwości jakościowe systemu — jak system działa, a nie co robi. Obejmują wydajność, niezawodność, skalowalność, utrzymywalność, bezpieczeństwo i inne atrybuty jakościowe. Są równie ważne jak wymagania funkcjonalne i często decydują o sukcesie produktu.

| ID | Wymaganie | Priorytet | Status | Uwagi |
|---|---|---|---|---|
| NFR-001 | Aplikacja powinna uruchamiać się w czasie nieprzekraczającym 2 sekund na urządzeniu z minimum Android 8.0 (API 26) | Should Have | Draft | Mierzalne kryterium akceptacji |
| NFR-002 | Zmiana trybu jasny/ciemny powinna być natychmiastowa (poniżej 300 ms) bez widocznego migotania ekranu | Must Have | Draft | Powiązane z FR-001 |
| NFR-003 | Zapis preferencji użytkownika (tryb wyświetlania) powinien zakończyć się w czasie poniżej 100 ms | Should Have | Draft | Powiązane z FR-002 |
| NFR-004 | Synchronizacja danych XLSX ↔ MD powinna zachować spójność transakcyjną — albo oba pliki są zaktualizowane, albo żaden | Must Have | Draft | Powiązane z FR-004, FR-005 |
| NFR-005 | Kod źródłowy aplikacji powinien osiągać pokrycie testami jednostkowymi na poziomie minimum 70% | Could Have | Draft | - |
| NFR-006 | [Przykładowy placeholder — opis wymagania niefunkcjonalnego] | Could Have | Draft | - |

---

## 5. UIR — Wymagania interfejsu użytkownika

**Opis kategorii:** Wymagania interfejsu użytkownika definiują wygląd, układ, nawigację i interakcje w warstwie prezentacji aplikacji. Obejmują wymagania dotyczące ekranów, komponentów UI, stylu wizualnego, animacji oraz spójności doświadczenia użytkownika (UX). Są podstawą do projektowania makiet i implementacji warstwy Compose.

| ID | Wymaganie | Priorytet | Status | Uwagi |
|---|---|---|---|---|
| UIR-001 | Interfejs powinien zawierać widoczny przełącznik (toggle/switch) umożliwiający zmianę trybu jasny/ciemny, dostępny z poziomu głównego ekranu | Must Have | Draft | Powiązane z FR-001 |
| UIR-002 | Kolory, typografia i odstępy powinny być zgodne z Material Design 3 (Material You) | Should Have | Draft | Wykorzystuje istniejący Theme.kt |
| UIR-003 | Interfejs powinien zawierać formularz lub przycisk FAB umożliwiający dodanie nowego elementu | Must Have | Draft | Powiązane z FR-005 |
| UIR-004 | Lista elementów powinna być przewijalna i wyświetlać identyfikator oraz opis każdego rekordu | Should Have | Draft | Powiązane z FR-004 |
| UIR-005 | Aplikacja powinna wspierać dynamiczne kolory (Dynamic Color) na urządzeniach z Android 12+ | Could Have | Draft | Już zaimplementowane w Theme.kt |
| UIR-006 | [Przykładowy placeholder — opis wymagania UI] | Could Have | Draft | - |

---

## 6. ACR — Wymagania dostępności

**Opis kategorii:** Wymagania dostępności (accessibility) zapewniają, że aplikacja jest użyteczna dla osób z różnymi niepełnosprawnościami — wzrokowymi, słuchowymi, motorycznymi i poznawczymi. Obejmują zgodność z WCAG, obsługę TalkBack, odpowiednie kontrasty kolorów i rozmiary elementów dotyku. Są wymagane przez regulacje prawne w wielu krajach.

| ID | Wymaganie | Priorytet | Status | Uwagi |
|---|---|---|---|---|
| ACR-001 | Wszystkie interaktywne elementy UI powinny posiadać semantyczny opis (contentDescription) dla czytników ekranu TalkBack | Must Have | Draft | Wymóg Android Accessibility |
| ACR-002 | Kontrast kolorów tekstu względem tła powinien wynosić minimum 4.5:1 (WCAG 2.1 AA) w obu trybach — jasnym i ciemnym | Must Have | Draft | Powiązane z UIR-002 |
| ACR-003 | Minimalna powierzchnia dotyku elementów interaktywnych powinna wynosić 48x48 dp zgodnie z wytycznymi Material Design | Should Have | Draft | - |
| ACR-004 | Przełącznik trybu jasny/ciemny powinien być obsługiwalny za pomocą klawiatury zewnętrznej lub przełącznika dostępności | Should Have | Draft | Powiązane z UIR-001 |
| ACR-005 | [Przykładowy placeholder — opis wymagania dostępności] | Could Have | Draft | - |

---

## 7. DR — Wymagania danych

**Opis kategorii:** Wymagania danych opisują struktury danych, modele encji, zasady walidacji, persystencji, migracji i integralności danych używanych przez system. Definiują, jakie dane są przetwarzane, jak są przechowywane, jak długo i jakim regułom podlegają. Są podstawą do projektowania warstwy danych (Repository, DataStore, bazy danych).

| ID | Wymaganie | Priorytet | Status | Uwagi |
|---|---|---|---|---|
| DR-001 | Preferencja trybu wyświetlania użytkownika (jasny/ciemny) powinna być przechowywana w DataStore Preferences jako wartość boolean | Must Have | Draft | Powiązane z FR-002 |
| DR-002 | Każdy rekord danych powinien posiadać unikalny identyfikator w formacie KOD-NNN (np. FR-001), identyczny w pliku XLSX i MD | Must Have | Draft | Powiązane z FR-004 |
| DR-003 | Nowo dodane elementy powinny otrzymywać kolejny wolny identyfikator w ramach swojej kategorii, generowany automatycznie | Must Have | Draft | Powiązane z FR-005 |
| DR-004 | Pliki XLSX i MD powinny być traktowane jako jedyne źródło prawdy (single source of truth); dane w pamięci aplikacji są pochodną tych plików | Should Have | Draft | Powiązane z IR-001, IR-002 |
| DR-005 | Dane w plikach XLSX i MD nie powinny zawierać danych osobowych użytkownika (PII) | Must Have | Draft | Powiązane z CR-001 |
| DR-006 | [Przykładowy placeholder — opis wymagania danych] | Could Have | Draft | - |

---

## 8. IR — Wymagania integracji

**Opis kategorii:** Wymagania integracji definiują sposób, w jaki system komunikuje się z zewnętrznymi komponentami, usługami, plikami lub systemami. Obejmują formaty wymiany danych, protokoły, API, parsowanie plików oraz synchronizację między różnymi magazynami danych. Są kluczowe dla aplikacji operujących na wielu źródłach danych.

| ID | Wymaganie | Priorytet | Status | Uwagi |
|---|---|---|---|---|
| IR-001 | Aplikacja powinna wczytywać plik REQUIREMENTS.md z zasobów repozytorium (assets lub storage) jako źródło danych startowych | Must Have | Draft | Powiązane z FR-003 |
| IR-002 | Aplikacja powinna parsować plik REQUIREMENTS.xlsx z zachowaniem struktury kolumn: ID, Wymaganie, Priorytet, Status, Uwagi | Must Have | Draft | Powiązane z FR-004; wymaga biblioteki Apache POI lub podobnej |
| IR-003 | Zapis nowego elementu powinien aktualizować jednocześnie plik XLSX (nowy wiersz w arkuszu) i plik MD (nowy wiersz w tabeli odpowiedniej sekcji) | Must Have | Draft | Powiązane z FR-005; wymaga atomowej operacji zapisu |
| IR-004 | Mechanizm synchronizacji powinien wykrywać konflikty (różne wartości dla tego samego ID w XLSX i MD) i raportować je użytkownikowi | Should Have | Draft | Powiązane z DR-002 |
| IR-005 | [Przykładowy placeholder — opis wymagania integracji] | Could Have | Draft | - |

---

## 9. CR — Wymagania zgodności i regulacji

**Opis kategorii:** Wymagania zgodności i regulacji określają, jakim normom prawnym, branżowym standardom i wewnętrznym politykom musi odpowiadać system. Obejmują przepisy o ochronie danych (RODO/GDPR), polityki prywatności, licencje oprogramowania open-source, standardy bezpieczeństwa oraz wymagania platform dystrybucji (Google Play).

| ID | Wymaganie | Priorytet | Status | Uwagi |
|---|---|---|---|---|
| CR-001 | Aplikacja nie może zbierać, przechowywać ani przesyłać danych osobowych użytkownika bez jego wyraźnej zgody (RODO/GDPR) | Must Have | Draft | Aktualnie aplikacja nie zbiera PII |
| CR-002 | Wszystkie biblioteki zewnętrzne użyte w projekcie muszą posiadać licencje kompatybilne z dystrybucją komercyjną (Apache 2.0, MIT, BSD) | Must Have | Draft | Dotyczy bibliotek do obsługi XLSX |
| CR-003 | Aplikacja powinna być zgodna z polityką Google Play Store — w szczególności z zasadami dotyczącymi uprawnień i dostępu do plików | Must Have | Draft | Dotyczy uprawnień READ/WRITE_EXTERNAL_STORAGE |
| CR-004 | Plik AndroidManifest.xml powinien deklarować wyłącznie uprawnienia faktycznie używane przez aplikację | Should Have | Draft | Zasada minimalnych uprawnień |
| CR-005 | [Przykładowy placeholder — opis wymagania zgodności] | Could Have | Draft | - |

---

## 10. OPR — Wymagania operacyjne i wdrożeniowe

**Opis kategorii:** Wymagania operacyjne i wdrożeniowe definiują warunki, w jakich system będzie działał i utrzymywany. Obejmują wymagania dotyczące środowiska uruchomieniowego, procesu budowania, wdrażania, monitorowania, aktualizacji oraz wsparcia technicznego. Są kluczowe dla DevOps i inżynierów odpowiedzialnych za cykl życia aplikacji.

| ID | Wymaganie | Priorytet | Status | Uwagi |
|---|---|---|---|---|
| OPR-001 | Aplikacja powinna wspierać urządzenia z systemem Android 8.0 (API 26) lub nowszym | Must Have | Draft | minSdk zdefiniowane w build.gradle.kts |
| OPR-002 | Projekt powinien być budowany przy użyciu Gradle z Kotlin DSL (build.gradle.kts) bez dodatkowych skryptów zewnętrznych | Must Have | Draft | Zgodne z istniejącą strukturą projektu |
| OPR-003 | Plik CHANGELOG.md powinien być aktualizowany przy każdym wydaniu zgodnie z formatem Keep a Changelog | Should Have | Draft | Plik już istnieje w repozytorium |
| OPR-004 | Aplikacja powinna obsługiwać mechanizm automatycznego backup danych zgodnie z konfiguracją w backup_rules.xml | Should Have | Draft | Plik backup_rules.xml już istnieje |
| OPR-005 | Proces CI/CD powinien uruchamiać testy jednostkowe i instrumentalne przed każdym merge do gałęzi głównej | Could Have | Draft | Do konfiguracji w przyszłości |
| OPR-006 | [Przykładowy placeholder — opis wymagania operacyjnego] | Could Have | Draft | - |

---

## Funkcjonalności (skrót dla agenta)

<!-- Agent bedzie dopisywal tutaj punkty w formacie:
- [FR-001] Uzytkownik moze sie zalogowac przy uzyciu adresu email i hasla
-->

- [FR-001] Użytkownik może ręcznie zmieniać tryb wyświetlania (jasny/ciemny)
- [FR-002] Preferencja trybu użytkownika jest zapisywana i przywracana przy kolejnym uruchomieniu aplikacji
- [FR-003] Aplikacja korzysta z plików startowych dostępnych w repozytorium
- [FR-004] Aplikacja odczytuje dane z pliku XLSX i synchronizuje je z zawartością pliku MD, utrzymując identyczne identyfikatory rekordów w obu formatach
- [FR-005] Użytkownik może dodawać nowe elementy do aplikacji

---

## Historia zmian wymagań

<!-- Agent bedzie dopisywal tutaj daty i skrot zmian w pliku -->

- **2025-01-31** Rozbudowa dokumentu do pełnej struktury IEEE 830 / IREB (10 sekcji: BR, UR, FR, NFR, UIR, ACR, DR, IR, CR, OPR); dodanie sekcji meta z wersją i historią dokumentu
- **2025-01-31** Dodane wymaganie: możliwość dodawania nowych elementów (FR-005)
- **2025-01-31** Zaakceptowana struktura wymagań — plik pozostaje bez zmian funkcjonalnych
- **2025-01-31** Dodane wymaganie: synchronizacja identyfikatorów między plikami XLSX i MD (FR-004)
- **2025-01-30** Dodane wymagania: ręczna zmiana trybu, persystencja preferencji, integracja z plikami startowymi (FR-001, FR-002, FR-003)

---

## Status dokumentu

ℹ️ **Struktura IEEE 830 / IREB wdrożona** — dokument zawiera 10 kategorii wymagań z przykładowymi wierszami placeholder. Wymagania FR-001–FR-005 są odzwierciedlone w odpowiednich sekcjach (BR, UR, FR, DR, IR). Kolejne wymagania należy dopisywać do właściwych tabel z zachowaniem systemu identyfikatorów KOD-NNN i priorytetów MoSCoW.
