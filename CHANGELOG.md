# Changelog

Wszystkie znaczące zmiany w aplikacji są dokumentowane w tym pliku.
Format wersji: [Semantic Versioning](https://semver.org/).

## [Unreleased]

- docs: zapisz zatwierdzone wymagania FR-001–FR-014
- docs: Reformat REQUIREMENTS.md do formatu tabelarycznego — 43 FR + 8 LR bez zmian merytorycznych, zwiększona czytelność i zautomatyzowana walidacja
- FR-044: Konfiguracja endpointu Bielik przez BuildConfig placeholdery — dodano BuildConfig.BIELIK_API_URL i BuildConfig.BIELIK_API_KEY wstrzykiwane z gradle.properties (lokalnie) lub CI secrets (produkcja); wymuszenie używania wyłącznie tych stałych zamiast hardcoded stringów w kodzie aplikacji; zaktualizowano REQUIREMENTS.md, app/build.gradle.kts i gradle.properties zgodnie ze schematem bezpiecznej konfiguracji