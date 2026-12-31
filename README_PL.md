# SWPA Kit

**Proces produkcji aplikacji budowanych z agentami AI, od pierwszego pomysłu do odebranego wydania.**

[English](README.md)

Agenci AI piszą kod szybko. Równie szybko pomijają testy, zapominają o ustaleniach i ogłaszają „gotowe” za wcześnie. SWPA (Standardowe Wytyczne Produkcji Aplikacji) daje im proces, według którego pracują, i sprawdza, czy się go trzymają.

> To repozytorium jest stroną produktu. Sam kit jest płatny i leży w prywatnym repozytorium, więc nie ma tu kodu do zainstalowania.

## Dla kogo

- Dla samodzielnych programistów i małych zespołów, które pracują z Claude Code, Codexem albo innym agentem czytającym `AGENTS.md`.
- Dla osób, które prowadzą projekt rękami agentów AI i chcą dowodów jakości, a nie tylko zapewnień agenta.
- Dla twórców aplikacji, gier, backendów i projektów VR/AR, którzy chcą je wydać.

## Co jest w środku

1. **Proces podzielony na etapy**: od pomysłu i zakresu, przez plan i budowę kamieniami milowymi, po odbiór i publikację. W kluczowych miejscach decydujesz Ty.
2. **Katalog reguł**: ponad 200 reguł, m.in. o testach, bezpieczeństwie, prywatności, wydaniach i licencjach. Każda mówi, jak się ją sprawdza.
3. **Zabezpieczenia**: automatyczne kontrole na Twoim komputerze i w CI, które zatrzymują typowe błędy agentów, zanim trafią do głównej wersji.
4. **Audytorzy**: osobne role agentów, które sprawdzają pracę i zgłaszają problemy, zamiast po cichu je poprawiać.
5. **Szablony dokumentów**: zakres, plan, testy, dane, odtwarzanie po awarii i wydanie, gotowe do wypełnienia.
6. **Testy ręczne**: arkusze dla testerów, z których wyniki wracają do agenta.
7. **Moduły do wyboru**: interfejs, gry i silniki gier, sklepy z aplikacjami, backend, VR/AR, portfolio oraz tryb oszczędny, który pilnuje limitu użycia AI.

Kit jest po polsku i po angielsku.

## Jak to działa

```text
pomysł  →  zakres  →  plan  →  budowa kamieniami  →  audyt  →  Twój odbiór  →  wydanie
```

Kit instalujesz w folderze projektu małym kreatorem albo jednym poleceniem. Od tej chwili agent pracuje w ramach procesu, a Ty zatwierdzasz to, co ważne.

![Kreator instalacji SWPA: wybór projektu, agenta, poziomu i modułów](images/wizard-pl.png)

*Kreator instalacji. Projekty są przykładowe; numer wersji i część podpowiedzi uproszczono.*

## Układ kitu

Widok uproszczony, a nie prawdziwa lista plików:

```text
SWPA Kit
├── Proces             etapy i poziomy projektu
├── Reguły             katalog podstawowy i moduły
├── Wskazówki agenta   jak agent pracuje w projekcie
├── Audytorzy          zgodność, kod, interfejs, wygoda użycia
├── Zabezpieczenia     kontrole lokalne i CI
├── Szablony           dokumenty projektu
├── Testy ręczne       arkusze dla testerów
└── Instalator         kreator, wiersz poleceń, aktualizacje
```

## Zbudowane z SWPA

[Somnus](https://github.com/Maqjack/somnus), darmowa aplikacja open source tego samego autora.

## Czego SWPA nie robi

SWPA zmniejsza ryzyko błędów. Nie gwarantuje programu bez błędów, nie zastępuje prawnika i nie zatrzyma kogoś, kto celowo omija kontrole.

## Jak dostać kit

**Kitu jeszcze nie ma w sprzedaży.** Będzie dostępny jako subskrypcja na [Patreonie (SimpleCraftStudio)](https://www.patreon.com/c/SimpleCraftStudio). Obserwuj stronę, żeby wiedzieć, kiedy ruszy.

Masz pytanie przed zakupem? Otwórz [issue](../../issues). Zgłoszenia są publiczne, więc nie podawaj w nich prywatnych danych.

## Licencja

© 2026 Maciej Jackowicz (Maqjack), SimpleCraftStudio. Wszelkie prawa zastrzeżone. Ta strona nie jest open source; patrz [LICENSE.txt](LICENSE.txt). Kit jest sprzedawany na osobnej licencji.

SWPA to niezależny produkt, niepowiązany z twórcami wymienionych tu narzędzi ani przez nich nierekomendowany.
