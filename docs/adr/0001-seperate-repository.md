# ADR 0001 — Trzy osobne repozytoria zamiast monorepo

Data: 2026-04-30
Status: Zaakceptowane

## Kontekst

Praca porównuje dwie architektury (monolit modularny i mikroserwisy)
zaimplementowane w Javie. Pomiary mają być uczciwe — żadna ze stron nie może
mieć przewagi wynikającej z ukrytego współdzielenia kodu.

Rozważane opcje:
1. Monorepo z dwoma katalogami głównymi.
2. Trzy osobne repozytoria: `monolith`, `microservices`, `shared`.

## Decyzja

Wybrano opcję 2: trzy osobne repozytoria.

## Konsekwencje

Pozytywne:
- Każda architektura jest niezależnym artefaktem także na poziomie SCM.
- Brak pokusy współdzielenia klas modeli między implementacjami.
- Łatwiej osobno wersjonować i tagować każdą stronę.
- Repo `shared` egzekwuje, że jedyny kontrakt to OpenAPI — kod nie przecieka.

Negatywne:
- Specyfikacja OpenAPI musi być pobierana z `shared` w buildzie obu stron
  (np. przez submoduł Git lub artefakt Mavenowy).
- Synchronizacja tagów między repami staje się dyscypliną — zaniedbana, podważa
  reprodukowalność pomiarów. Mitygacja: skrypt `release.sh` taguje wszystkie
  trzy repa naraz.

## Threats to validity

Brak wpływu na metodologię — decyzja organizacyjna, nie pomiarowa.
