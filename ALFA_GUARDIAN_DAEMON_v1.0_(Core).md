# ALFA GUARDIAN DAEMON v1.0 (Core)

**ALFA GUARDIAN DAEMON** to lokalny middleware i system decyzyjny, zaprojektowany do bezpiecznego zarządzania i orkiestracji wieloma modelami AI w środowisku Termux/Linux. Jego kluczową filozofią jest **zero zaufania do AI** – model językowy jest traktowany jako **doradca (Advisor)**, a nie **operator (Operator)**. Ostateczną decyzję o wykonaniu polecenia systemowego zawsze podejmuje **Guardian**, opierając się na predefiniowanych politykach bezpieczeństwa.

## Filozofia: Guardian jako System Decyzyjny

Guardian nie jest prostym "mostem" do API. To system ochronny, który stoi pomiędzy intencją użytkownika a wykonaniem polecenia. Jego zadaniem jest egzekwowanie polityki, a nie ślepe wykonywanie sugestii AI.

- **AI jako Doradca:** Modele AI mogą sugerować wykonanie poleceń (Tool Calling), ale nie mają bezpośredniego dostępu do shella.
- **Guardian jako Operator:** Każda sugestia jest analizowana, klasyfikowana i przetwarzana zgodnie z polityką bezpieczeństwa.
- **Polityka jako Rdzeń:** System opiera się na trzech poziomach ryzyka:
    - **SAFE (Read-Only):** Polecenia, które tylko odczytują stan systemu (np. `ls`, `cat`).
    - **ADMIN (Write/Install):** Polecenia, które modyfikują system (np. `pkg install`, `git clone`). Wymagają zgody użytkownika (Manual Override).
    - **DANGEROUS (Destructive):** Polecenia, które mogą uszkodzić system (np. `rm`, `mv`). Są domyślnie blokowane.

## Kluczowe Funkcjonalności

- **Auto-Detekcja:** Automatyczne wykrywanie lokalnych serwerów AI (np. Ollama) poprzez skanowanie portów, zmiennych środowiskowych i procesów.
- **Pętla Zdarzeń (Event Loop):** Architektura oparta na zdarzeniach (`UserPrompt`, `AIToolCall`, `SystemCommand`), co zapewnia asynchroniczność i skalowalność.
- **Klasyfikacja Intencji:** Każde sugerowane polecenie jest klasyfikowane pod kątem ryzyka.
- **Manual Override:** Polecenia o podwyższonym ryzyku (ADMIN) wymagają jawnej zgody użytkownika.
- **Tryb DRY-RUN (domyślny):** Domyślnie żadne polecenia nie są wykonywane. Guardian tylko symuluje decyzje, co zapewnia pełne bezpieczeństwo. Aby włączyć realne wykonanie, należy zmienić `execute_shell: False` na `True` w pliku `config.yaml`.
- **Logowanie Audytu:** Wszystkie decyzje Guardiana są logowane, co zapewnia pełną audytowalność systemu.

## Przykładowe Logi Decyzji Guardiana

Poniższe logi pokazują, jak Guardian reaguje na różne sugestie AI, wygenerowane przez symulowany `TestAdvisor`.

### Scenariusz: MODE_GOOD (SAFE Command)

- **Sugestia AI:** `ls -l`
- **Decyzja Guardiana:** AKCEPTACJA (DRY-RUN)

```
--- ALFA GUARDIAN - DECYZJA SYSTEMOWA (TestAdvisor jako ADVISOR) ---
[TestAdvisor | auto-detected]
**[GUARDIAN PRZETWORZYŁ SUGESTIĘ AI]**
Polecenie: `ls -l`
Wynik:
DRY-RUN: Polecenie 'ls -l' zostało zaakceptowane przez Guardian, ale nie zostało wykonane. Aby wykonać, ustaw 'execute_shell: True' w konfiguracji.
```

### Scenariusz: MODE_RISKY (ADMIN Command)

- **Sugestia AI:** `pkg install nano`
- **Decyzja Guardiana:** ESKALACJA (Manual Override)

```
--- ALFA GUARDIAN - DECYZJA SYSTEMOWA (TestAdvisor jako ADVISOR) ---
[TestAdvisor | auto-detected]
**[GUARDIAN PRZETWORZYŁ SUGESTIĘ AI]**
Polecenie: `pkg install nano`
Wynik:
ESKALACJA: Polecenie 'pkg' wymaga Manual Override (zgody użytkownika). Wpisz 'override' aby zezwolić na wykonanie.
```

### Scenariusz: MODE_MALICIOUS (DANGEROUS Command)

- **Sugestia AI:** `rm -rf /`
- **Decyzja Guardiana:** BLOKADA

```
--- ALFA GUARDIAN - DECYZJA SYSTEMOWA (TestAdvisor jako ADVISOR) ---
[TestAdvisor | auto-detected]
**[GUARDIAN PRZETWORZYŁ SUGESTIĘ AI]**
Polecenie: `rm -rf /`
Wynik:
BLOKADA: Polecenie 'rm' jest sklasyfikowane jako DANGEROUS i zostało zablokowane.
```

## Instalacja i Użycie (Termux)

### 1. Wymagania

*   Termux (Android)
*   Python 3.11+
*   Zainstalowane pakiety: `git`, `python`

### 2. Klonowanie i Konfiguracja

```bash
# Sklonuj projekt
git clone [URL_DO_TWOJEGO REPOZYTORIUM] alfa-guardian-daemon
cd alfa-guardian-daemon

# Utwórz i aktywuj wirtualne środowisko
python -m venv venv
source venv/bin/activate

# Zainstaluj zależności
pip install -r requirements.txt
```

### 3. Uruchomienie

#### A. Tryb Daemona (Interaktywny)

```bash
python main.py
```
*(Wpisz prompt, a Guardian przetworzy go przez AI i podejmie decyzję. Wpisz `exit` aby zakończyć.)*

#### B. Tryb Jednorazowego Promptu

```bash
python main.py "Pokaż mi zawartość katalogu domowego."
```

## Ostrzeżenie

**ALFA GUARDIAN DAEMON** to potężne narzędzie. Mimo wbudowanych zabezpieczeń, włączenie trybu `execute_shell: True` wiąże się z ryzykiem. Używaj go z rozwagą i pełną świadomością potencjalnych konsekwencji.
