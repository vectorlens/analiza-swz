# Analiza SWZ

[English](README.en.md)

Sprawdź w Claude, do kiedy złożyć ofertę, czy trzeba wnieść wadium i które zapisy umowy zmienił zamawiający. Wystarczy link do publicznego postępowania na **e-Zamówieniach**. Claude wskazuje dokumenty i strony, na których możesz sprawdzić odpowiedź. Konektor łączy się z bezpłatną usługą VECTORLENS. Nie wymaga konta VECTORLENS.

**[Połącz Analizę SWZ z Claude](https://przetargi.vectorlens.ai/)**

[Zobacz 36-sekundowe demo](https://przetargi.vectorlens.ai/#film) · [Zadaj pierwsze pytanie](https://przetargi.vectorlens.ai/#pytanie)

## Przykład z przetargu

[Przetarg na remont Biblioteki Uniwersyteckiej w Toruniu](https://ezamowienia.gov.pl/mp-client/search/list/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5)

> Czy zamawiający przesunął termin składania ofert? Wskaż dokument i stronę dla każdej zmiany.

Pierwotny termin przypadał 28 października 2026 r. Pierwsza zmiana przesunęła go na 5 listopada, a kolejna na **19 listopada o 11:00**. [SWZ][original] · [Modyfikacja nr 3][first] · [Modyfikacja nr 4][second]

<details>
<summary>Konfiguracja ręczna, Claude Code i ChatGPT Desktop</summary>

W kliencie obsługującym zdalny MCP przez HTTP podaj nazwę **Analiza SWZ** i adres `https://przetargi.vectorlens.ai/mcp`. W Claude możesz otworzyć gotowy formularz dla [konta osobistego](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Analiza+SWZ&connectorUrl=https%3A%2F%2Fprzetargi.vectorlens.ai%2Fmcp) lub [właściciela zespołu](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=Analiza+SWZ&connectorUrl=https%3A%2F%2Fprzetargi.vectorlens.ai%2Fmcp). Po dodaniu konektora przez właściciela członkowie zespołu wybierają **Analiza SWZ → Connect** w [swoich konektorach](https://claude.ai/customize/connectors).

| Klient | Jak dodać |
|---|---|
| Claude Code | W sesji wpisz `/plugin marketplace add vectorlens/analiza-swz`, a następnie `/plugin install analiza-swz@vectorlens-przetargi`. Potwierdź instalację i otwórz nową sesję. |
| ChatGPT Desktop, lokalny tryb Work/Codex | W terminalu uruchom `codex plugin marketplace add https://github.com/vectorlens/analiza-swz.git`, następnie `codex plugin add analiza-swz@vectorlens-przetargi`. Wybierz wtyczkę w nowej rozmowie. |

</details>

Wersja 1.x zachowuje nazwę wtyczki `analiza-swz`, nazwę katalogu `vectorlens-przetargi` i adres usługi MCP przez HTTP podany wyżej. Konfiguracja i instrukcje w tym repozytorium są dostępne na licencji MIT. [Licencja](LICENSE) · [Regulamin](https://przetargi.vectorlens.ai/regulamin) · [Prywatność](https://przetargi.vectorlens.ai/privacy) · [Pomoc](mailto:hello@vectorlens.ai) · [Zgłoś problem](https://github.com/vectorlens/analiza-swz/issues)

[original]: https://ezamowienia.gov.pl/mp-readmodels/api/Tender/DownloadDocument/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5_13#page=10
[first]: https://ezamowienia.gov.pl/mp-readmodels/api/Tender/DownloadDocument/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5_32#page=1
[second]: https://ezamowienia.gov.pl/mp-readmodels/api/Tender/DownloadDocument/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5_47#page=1
