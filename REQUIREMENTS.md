# Wymagania aplikacji

> Ten plik jest prowadzony automatycznie przez agenta Analityka Wymagań.
> Każde nowe zadanie od użytkownika jest sprawdzane pod kątem zgodności
> z tą listą; nowa funkcjonalność dopisuje kolejny punkt.

## Funkcjonalności (FR)

- [FR-001] Użytkownik może prowadzić rozmowę tekstową (czat) z asystentem AI
- [FR-001.1] Czat obsługuje emoji oraz specjalne znaki bez błędów renderowania
- [FR-001.2] Wiadomości są wyświetlane w chronologicznym porządku (od najstarszej do najnowszej)
- [FR-001.3] Ekran czatu automatycznie scrolluje do ostatniej wiadomości po jej nadejściu
- [FR-002] Asystent utrzymuje pozytywne nastawienie bez preferencji politycznych czy religijnych
- [FR-003] Asystent promuje stoicki spokój i stoickie podejście do życia
- [FR-004] Asystent pociesza i wspomaga użytkownika przyjaznym towarzyszeniem
- [FR-005] Dla każdego użytkownika tworzony jest plik preferencji użytkownika w Firestore
- [FR-006] Dla każdego użytkownika tworzony jest plik historii użytkownika w Firestore
- [FR-007] Dla każdego użytkownika tworzony jest plik okoliczności użytkownika w Firestore
- [FR-008] Dla każdego użytkownika tworzony jest plik marzeń użytkownika w Firestore
- [FR-009] Asystent uzupełnia pliki użytkownika gdy LLM zidentyfikuje ważny wątek w rozmowie
- [FR-010] Asystent zadaje łagodne pytania, aby poznać użytkownika
- [FR-011] Asystent personalizuje odpowiedzi poprzez dołączanie danych z 4 plików (preferencje, historia, okoliczności, marzenia) jako kontekst
- [FR-012] Co tydzień (gdy użytkownik nieaktywny >2 dni) push notification inicjuje wątek z prośbą o wspomnienie
- [FR-013] Co tydzień (gdy użytkownik nieaktywny >2 dni) push notification inicjuje rozmowę o marzeniu użytkownika
- [FR-014] Rozmowa głosowa: STT (Android) → LLM → TTS (Android)
- [FR-015] Architektura multi-LLM: język aplikacji → dedykowany model (wzorzec Strategy/Provider)
- [FR-016] MVP: język polski + model Bielik przez OpenAI-compatible endpoint; infrastruktura pod rozszerzenie na kolejne języki
- [FR-017] Planowane języki: PL (Bielik), EN, JP, KR — każdy z dedykowanym modelem
- [FR-018] Dane użytkownika przechowywane w Firebase Firestore; historia czatu max 30 dni (auto-usuwanie przez TTL)
- [FR-019] Powiadomienia push przez Firebase Cloud Messaging; treść personalizowana przez LLM (Cloud Function)
- [FR-020] Rejestracja: email+hasło lub Google Sign-In; bez konta anonimowego
- [FR-021] Wybór języka na ekranie rejestracji (dropdown) + zmiana w ustawieniach
- [FR-022] Onboarding: ekran wyboru imienia asystenta (pole tekstu + podpowiedzi kulturowe) → swobodna rozmowa
- [FR-023] Ekran główny: dwa przyciski — czat i rozmowa głosowa
- [FR-024] Jeden wątek czatu (bez rozróżnienia wątków); historia 30 dni widoczna od razu
- [FR-025] Streaming odpowiedzi LLM (token po tokenie); odpowiedzi krótkie (2-4 zdania)
- [FR-026] Wskaźnik pisania (animowane "...") podczas oczekiwania na odpowiedź
- [FR-027] Rozmowa głosowa: VAD (auto-koniec wypowiedzi) + timeout sesji; minimalistyczny UI z falą dźwiękową + licznik MM:SS
- [FR-028] Tryb dialogowy głosowy: po TTS aplikacja automatycznie wraca do nasłuchiwania
- [FR-029] Zakończenie sesji głosowej: przycisk LUB timeout ciszy (VAD ~1,5s, sesja ~3 min)
- [FR-030] STT nie rozpoznaje mowy → asystent głosowo pyta "Nie dosłyszałem, czy możesz powtórzyć?"
- [FR-031] Ustawienia: zmiana języka, hasła, imienia użytkownika, imienia asystenta, dark mode, powiadomienia (wł/wył), eksport danych, usunięcie danych, usunięcie konta
- [FR-032] Zmiana języka → automatyczna zmiana providera LLM + potwierdzenie użytkownika
- [FR-033] Zmiana imienia asystenta → natychmiastowa zmiana system promptu + asystent nawiązuje w kolejnej rozmowie
- [FR-034] Dark mode: ręczne ustawienie w aplikacji (ignoruje ustawienie systemowe Android)
- [FR-035] Ekran "O aplikacji": wersja, licencje open-source, polityka prywatności, regulamin
- [FR-036] Tryb offline: ekran informujący o niedostępności funkcji
- [FR-037] Reset hasła przez Firebase Auth (link na email)
- [FR-038] Sesja logowania trwa bezterminowo (do ręcznego wylogowania)
- [FR-039] Eksport danych na żądanie: automatyczny email z danymi (Cloud Function)
- [FR-040] Usunięcie danych: czyści 4 pliki profilu + historię czatu; konto pozostaje
- [FR-041] Usunięcie konta: usuwa wszystko (Firestore + Firebase Auth) z potwierdzeniem
- [FR-042] Anonimizacja danych do LLM: pseudonimizacja (imię → token) + minimalizacja (bez emaila)
- [FR-043] Aktualizacja profilu podczas rozmowy głosowej: co minutę

## Wymagania prawne i zgodność (LR)

- [LR-001] RODO: osobne checkboxy dla każdej zgody na ekranie rejestracji
- [LR-002] Zgody: (1) personalizacja — obowiązkowa, (2) API LLM — obowiązkowa, (3) push — opcjonalna, (4) Firebase/chmura — obowiązkowa
- [LR-003] RODO Art. 20: eksport danych na żądanie (email automatyczny)
- [LR-004] RODO Art. 8: checkbox "mam ukończone 16 lat" przy rejestracji
- [LR-005] Polityka prywatności: link przy rejestracji + dostęp z ustawień
- [LR-006] AI Act: disclaimer że aplikacja nie jest narzędziem medycznym/terapeutycznym
- [LR-007] AI Act Art. 50: komunikat "rozmawiasz z AI" przy onboardingu + stałe oznaczenie "AI" w UI
- [LR-008] DPA z operatorem endpointu Bielik: dane anonimizowane przed wysłaniem (TODO: umowa przed publikacją)

## Historia zmian wymagań

- 2025-01-XX: Dodano FR-001 do FR-013 — inicjalne zdefiniowanie asystenta dla osób samotnych z personalizacją, proaktywnymi wątkami i zarządzaniem profilem użytkownika
- 2025-01-XX: Rozszerzone wymagania FR-014 do FR-043 — rozmowa głosowa, multi-LLM, onboarding, ustawienia, GDPR, eksport/usunięcie danych
- 2025-01-XX: Dodano wymagania prawne LR-001 do LR-008 — RODO, AI Act, anonimizacja danych
- 2025-01-XX: Potwierdzenie i skonsolidowanie wymagań — brak nowych funkcjonalności, dokument zaktualizowany w formacie tabelarycznym dla przejrzystości
- 2025-01-XX: Dodano FR-001.1, FR-001.2, FR-001.3 — szczegółowe wymagania dla funkcjonalności czatu (obsługa emoji, chronologia, auto-scroll)

---

**Status:** ✅ REQUIREMENTS.md zaktualizowany

**Ocena nowego zadania:** Rozszerzenie wymagania FR-001 — **3 nowe podwymagania**:
- [FR-001.1] Obsługa emoji i znaków specjalnych
- [FR-001.2] Chronologiczny porządek wiadomości
- [FR-001.3] Auto-scroll do ostatniej wiadomości

**Nowa specyfikacja:**
- ✅ 43 wymagania główne (FR) + 3 podwymagania (FR-001.x)
- ✅ 8 wymagań prawnych (LR)
- ✅ Funkcjonalność czatu rozszerzona o szczegóły UX/UI