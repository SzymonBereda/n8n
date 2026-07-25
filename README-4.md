# n8n News Ranking Bot

Automatyczny workflow n8n, który pobiera newsy o oszustwach finansowych z kanałów RSS, wybiera top 5 tematów przy pomocy GPT i wysyła listę na Telegram każdego ranka.

## Co robi

1. **Schedule Trigger** — uruchamia się codziennie o 7:00.
2. **RSS Read (x3)** — pobiera nagłówki z trzech kanałów RSS Google News (investment scam, crypto scam, Ponzi scheme).
3. **Merge + Aggregate** — łączy wszystkie nagłówki w jedną listę.
4. **AI ranking (OpenAI)** — ocenia tematy w skali 1–10 pod kątem "hooka", możliwości opowiedzenia jako historii w formacie 45–60s oraz aktualności, zwracając top 5 jako JSON.
5. **Code node** — formatuje top 5 w czytelną wiadomość na Telegram i przygotowuje rekordy do zapisu.
6. **Data Table** — zapisuje top 5 tematów z danego dnia (temat, ocena, uzasadnienie, data) do dalszego wykorzystania.
7. **Telegram** — wysyła sformatowaną listę top 5 na wskazany czat.

## Diagram workflow

```
Schedule Trigger
      │
      ▼
RSS Read x3 ──► Merge ──► Aggregate ──► AI ranking (GPT)
                                              │
                                              ▼
                                     Code (formatowanie wiadomości)
                                        │           │
                                        ▼           ▼
                                  Data Table    Telegram
                                  (zapis top 5) (wysyłka wiadomości)
```

## Konfiguracja

1. Zaimportuj `messages.json` do n8n (**Import from File**).
2. Podłącz własne credentiale:
   - konto **OpenAI** (do node'a rankingowego)
   - konto **Telegram** (bot token)
3. Zamień `YOUR_TELEGRAM_CHAT_ID` w node "Send a text message" na swój prawdziwy Telegram chat ID.
4. (Opcjonalnie) Stwórz Data Table o nazwie `dzienne_tematy` z kolumnami: `numer`, `temat`, `uzasadnienie`, `data` — albo dostosuj node Data Table do własnej tabeli.
5. Dostosuj zapytania RSS w node'ach `RSS Read` do tematów, które Cię interesują.
6. Aktywuj workflow.

## Uwagi

- Wyeksportowany JSON zawiera tylko wewnętrzne referencje do credentiali n8n, a nie same klucze API czy tokeny — te są przechowywane zaszyfrowane na instancji n8n i nigdy nie są eksportowane.
- Zbudowany jako część pipeline'u treści dla faceless kanału edukacyjnego o przestępstwach finansowych.
