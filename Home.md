---

# Wiki: Tłumacz Napisów AI

## 📥 Pobierz Tłumacz Napisów AI

Kliknij, aby pobrać najnowszą wersję:

🔗 **[[Pobierz tutaj](https://github.com/MASELKO-95/Tlumacz-napisow-ai/releases/tag/Ai)](https://github.com/MASELKO-95/Tlumacz-napisow-ai/releases/tag/Ai)**

## Opis

Tłumacz Napisów AI to projekt oparty na modelu `facebook/nllb-200-1.3B`, który tłumaczy dialogi z plików `.ass` z zachowaniem płci mówcy. Wykorzystuje on zaawansowane algorytmy rozpoznawania zaimków, co pozwala na ich poprawną zamianę na polski odpowiednik.

---

## 📋 Wymagania

- **Python 3.11**

Zainstaluj wymagane biblioteki:

```bash
pip install -r requirements.txt
```

---

## 🔧 Instalacja

1. Upewnij się, że masz zainstalowanego Pythona w wersji 3.11.
2. Zainstaluj wymagane biblioteki w katalogu `Models`.

---

## 🚀 Uruchomienie

Aby uruchomić program:

```bash
python main_gui.py
```

---

## 💻 Użytkowanie

Pliki w folderze `input` zawierają przykłady:

- `Example.wav` — plik audio z głosem mówcy
- `Example.ass` — plik napisów w formacie `.ass`
- `Example.mp4` — plik wideo (jeśli chcesz wyodrębnić dźwięk)

W folderze `output` znajdziesz pliki z wynikami analizy.

---

## 🔎 Moduły i funkcjonalność

### 1. **check_dependencies.py**
   - **Cel:** Sprawdza zależności i instalację wymaganych bibliotek.
   - **Opis:** Upewnia się, że wszystkie wymagane pakiety są zainstalowane.

### 2. **glowny_tlumacz.py**
   - **Cel:** Wykonuje właściwe tłumaczenie na podstawie rozpoznanych zaimków.
   - **Opis:** Przetwarza plik `.ass`, identyfikuje zaimki i tłumaczy je na polski w zależności od płci mówcy.

### 3. **rozpoznanie_zaimnkow.py**
   - **Cel:** Rozpoznaje zaimki męskie i żeńskie w tekstach.
   - **Opis:** Przekształca wykryte zaimki w kontekście płci mówcy (np. zamienia "on" na "ona").

---

## 📝 Przykłady słownika zaimków

W pliku `rozpoznanie_zaimnkow.py` znajduje się słownik do zamiany zaimków. Oto trzy przykłady, jak działają te zmiany:

1. **Zaimki męskie na żeńskie:**
   ```python
   "on kupił"  -> "ona kupiła"
   ```

2. **Zaimki żeńskie na męskie:**
   ```python
   "ona była"  -> "on był"
   ```

3. **Zaimki neutralne:**
   ```python
   "my poszliśmy" -> "my poszłyśmy"
   ```

Zaimki te są automatycznie rozpoznawane i zamieniane w pliku `.ass` w zależności od głosu mówcy.

---

## 📂 Struktura katalogów

```
Ai_tlumacz/
├── input/             # Pliki wejściowe
│   ├── Example.wav    # Plik audio
│   ├── Example.ass    # Plik napisów .ass
│   └── Example.mp4    # Plik wideo (jeśli chcesz wyodrębnić dźwięk)
├── Models/            # Moduły AI
│   ├── check_dependencies.py
│   ├── glowny_tlumacz.py
│   ├── rozpoznanie_zaimnkow.py
│   └── requirements.txt
├── output/            # Pliki wyjściowe
│   └── Example_voice_log.txt
└── tempsf/            # Pliki tymczasowe
```

---

## 📌 Edycja kodu pod własne potrzeby

Plik `rozpoznanie_zaimnkow.py` zawiera słownik, który można edytować, by dostosować tłumaczenie zaimków do własnych potrzeb.

---

## 📝 Licencja

Projekt udostępniany jest na zasadach licencji [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html).

- **Pełna treść licencji GNU GPL v3:** [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html)

---

## Poszczególne pliki wyjaśnienie 
---
## `audio_extraction.py`

```python
import os
from pydub import AudioSegment

def extract_audio_from_video(video_path, output_audio_path):
    """
    Funkcja wyodrębnia dźwięk z pliku wideo (np. .mp4) i zapisuje go jako plik audio (np. .wav).

    Parametry:
    video_path (str): Pełna ścieżka do pliku wideo, z którego ma zostać wyodrębniony dźwięk.
    output_audio_path (str): Pełna ścieżka do pliku audio, do którego zapisany zostanie wyodrębniony dźwięk.

    Zwraca:
    None: Funkcja zapisuje dźwięk w formacie WAV w określonej lokalizacji.
    W przypadku błędu wyświetla komunikat o błędzie.
    """
    try:
        # Ładowanie pliku wideo i ekstrakcja dźwięku
        audio = AudioSegment.from_file(video_path, format="mp4")
        
        # Zapis wyodrębnionego dźwięku jako plik WAV
        audio.export(output_audio_path, format="wav")
        print(f"Dźwięk wyodrębniony do: {output_audio_path}")
    except Exception as e:
        # Obsługa błędów, jeśli coś pójdzie nie tak
        print(f"Błąd podczas wyodrębniania dźwięku z pliku {video_path}: {e}")

if __name__ == "__main__":
    """
    Skrypt do ekstrakcji dźwięku z plików wideo w katalogu wejściowym i zapisania ich jako pliki audio.
    
    W tym przypadku:
    - Wczytuje pliki wideo (.mp4) z folderu wejściowego (input).
    - Wyodrębnia z nich dźwięk i zapisuje jako pliki WAV w folderze tymczasowym (tempsf).
    """
    input_folder = "../input"  # Ścieżka do folderu z plikami wideo
    output_folder = "../tempsf"  # Ścieżka do folderu, w którym będą zapisywane pliki audio

    # Iteracja przez pliki w katalogu input
    for file_name in os.listdir(input_folder):
        # Sprawdzenie, czy plik ma rozszerzenie .mp4 (wideo)
        if file_name.endswith(".mp4"):
            video_path = os.path.join(input_folder, file_name)  # Pełna ścieżka do pliku wideo
            audio_output_file = os.path.join(output_folder, f"{os.path.splitext(file_name)[0]}.wav")  # Ścieżka pliku audio

            # Wywołanie funkcji do wyodrębnienia dźwięku
            extract_audio_from_video(video_path, audio_output_file)
```

### Szczegółowa dokumentacja:

1. **import os**  
   - Importuje moduł `os`, który pozwala na interakcję z systemem plików, umożliwiając operacje takie jak sprawdzanie i manipulowanie plikami.

2. **from pydub import AudioSegment**  
   - Importuje klasę `AudioSegment` z biblioteki `pydub`, która umożliwia manipulację plikami audio, w tym konwersję i zapis w różnych formatach.

3. **extract_audio_from_video(video_path, output_audio_path)**  
   - Funkcja wyodrębnia dźwięk z wideo i zapisuje go w formacie WAV.
   - **Argumenty:**
     - `video_path` (str): Pełna ścieżka do pliku wideo, z którego ma zostać wyodrębniony dźwięk.
     - `output_audio_path` (str): Pełna ścieżka do pliku, w którym zapisany zostanie wyodrębniony dźwięk.
   - **Działanie:**
     - Funkcja używa `AudioSegment.from_file()` do załadowania pliku wideo i wyodrębnienia z niego dźwięku. Następnie zapisuje go w formacie WAV w ścieżce wskazanej przez `output_audio_path`.

4. **Main block (`if __name__ == "__main__":`)**
   - **input_folder**: Określa katalog, w którym znajdują się pliki wideo, z których będą wyodrębniane dźwięki.
   - **output_folder**: Określa katalog, w którym zostaną zapisane pliki audio.
   - Skrypt przeszukuje folder wejściowy (`input_folder`) w poszukiwaniu plików `.mp4`. Dla każdego takiego pliku wywołuje funkcję `extract_audio_from_video()`, aby wyodrębnić dźwięk i zapisać go w folderze tymczasowym (`output_folder`).

### Przykłady:

1. **Wejście:**
   - Folder `../input/` zawiera pliki wideo takie jak `video1.mp4`, `video2.mp4`.
   - Skrypt wyodrębni dźwięk z tych plików i zapisze je w folderze `../tempsf/` jako `video1.wav`, `video2.wav`.

2. **Wyjście:**
   - Skrypt wydrukuje komunikaty:  
     `Dźwięk wyodrębniony do: ../tempsf/video1.wav`  
     `Dźwięk wyodrębniony do: ../tempsf/video2.wav`

3. **Błąd:**
   - Jeśli wystąpi problem podczas wyodrębniania dźwięku, np. plik nie jest poprawnym plikiem wideo lub brak bibliotek, zostanie wyświetlony komunikat o błędzie, np.  
     `Błąd podczas wyodrębniania dźwięku z pliku ../input/video1.mp4: [opis błędu]`.



## `check_dependencies.py`

```python
import subprocess
import sys
import platform

def install_package(package):
    """
    Funkcja sprawdza, czy pakiet jest zainstalowany w systemie. Jeśli nie, stara się zainstalować go
    automatycznie za pomocą pip. W przypadku problemów z instalacją informuje użytkownika.

    Parametry:
    package (str): Nazwa pakietu, który ma zostać sprawdzony i ewentualnie zainstalowany.

    Zwraca:
    None
    """
    try:
        # Próba zaimportowania pakietu, aby sprawdzić, czy jest zainstalowany
        __import__(package)
    except ImportError:
        # Jeśli pakiet nie jest zainstalowany, informujemy użytkownika
        print(f"Brak pakietu: {package}. Pobierz go ręcznie lub zainstaluj automatycznie.")
        try:
            # Próbujemy zainstalować pakiet za pomocą pip
            subprocess.check_call([sys.executable, "-m", "pip", "install", package])
            print(f"Pakiet {package} został pomyślnie zainstalowany.")
        except subprocess.CalledProcessError:
            # Jeśli instalacja się nie powiedzie, informujemy o błędzie
            print(f"Nie udało się zainstalować pakietu: {package}. Pobierz go ręcznie.")

# Sprawdzamy system operacyjny, na którym działa skrypt
oS_name = platform.system()
print(f"Uruchamianie na systemie: {oS_name}")

# Lista wymaganych bibliotek
REQUIRED_LIBRARIES = [
    "tk", "pydub", "numpy", "sounddevice", "librosa", "transformers", "tensorflow",
    "re", "os", "collections", "time"
]

# Instalacja brakujących pakietów
for package in REQUIRED_LIBRARIES:
    install_package(package)

print("Wszystkie wymagane pakiety zostały sprawdzone!")
```

### Szczegółowa dokumentacja:

1. **Importowanie modułów:**
   - `subprocess`: Moduł do wykonywania poleceń systemowych, w tym do uruchamiania `pip` w celu instalacji pakietów.
   - `sys`: Moduł zawierający informacje o systemie i interpretatorze Pythona.
   - `platform`: Moduł, który pozwala na sprawdzenie, na jakim systemie operacyjnym działa skrypt.

2. **Funkcja `install_package(package)`**
   - **Opis**: Funkcja sprawdza, czy dany pakiet Python jest zainstalowany. Jeśli pakiet nie jest dostępny, podejmuje próbę jego zainstalowania za pomocą `pip`. Jeśli instalacja nie powiedzie się, skrypt informuje użytkownika o problemie.
   - **Parametry:**
     - `package` (str): Nazwa pakietu, który jest sprawdzany i instalowany (jeśli jest brakujący).
   - **Działanie:**
     - Skrypt próbuje zaimportować pakiet. Jeśli pakiet nie jest zainstalowany (`ImportError`), wywołuje `subprocess.check_call` do uruchomienia polecenia `pip install`.
     - Jeżeli instalacja się nie uda (np. błąd połączenia, problemy z dostępem), skrypt informuje użytkownika o błędzie.

3. **Sprawdzanie systemu operacyjnego**
   - `platform.system()` pozwala uzyskać nazwę systemu operacyjnego (np. "Windows", "Linux", "Darwin") i drukuje ją na ekranie.

4. **Lista wymaganych bibliotek:**
   - **REQUIRED_LIBRARIES**: Lista pakietów wymaganych do działania projektu. Zawiera takie biblioteki jak:
     - `tk` – biblioteka do tworzenia GUI.
     - `pydub` – do manipulacji plikami audio.
     - `numpy` – biblioteka do obliczeń numerycznych.
     - `sounddevice` – do nagrywania i odtwarzania dźwięku.
     - `librosa` – do analizy dźwięku.
     - `transformers` – do pracy z modelami NLP (np. BERT).
     - `tensorflow` – biblioteka do uczenia maszynowego.
     - `re`, `os`, `collections`, `time` – standardowe biblioteki do operacji na danych, pracy z systemem, i manipulacji czasem.

5. **Instalacja pakietów:**
   - Skrypt iteruje po wszystkich bibliotekach z listy `REQUIRED_LIBRARIES` i wywołuje funkcję `install_package(package)` dla każdej z nich, aby upewnić się, że wszystkie wymagane pakiety są zainstalowane.

6. **Podsumowanie:**
   - Po zakończeniu instalacji pakietów skrypt wypisuje komunikat informujący, że wszystkie wymagane pakiety zostały sprawdzone.

### Przykład działania:

1. **Uruchomienie skryptu**:  
   Skrypt sprawdza system operacyjny (np. "Windows") i zaczyna iterację po liście wymaganych bibliotek.

2. **Brak pakietu**:  
   Jeśli brakuje jakiegoś pakietu, np. `pydub`, skrypt spróbuje go zainstalować za pomocą `pip`. Jeśli instalacja zakończy się sukcesem, wyświetli komunikat:  
   `Pakiet pydub został pomyślnie zainstalowany.`

3. **Zakończenie**:  
   Po zakończeniu procesu sprawdzania i instalacji skrypt wypisuje:  
   `Wszystkie wymagane pakiety zostały sprawdzone!`


### Dokumentacja dla skryptu `main_gui.py`

Skrypt `main_gui.py` to aplikacja GUI oparta na bibliotece `tkinter`, która umożliwia użytkownikowi wybór i uruchamianie różnych modułów tłumaczenia i rozpoznawania zaimków z plików wideo, audio i napisów. Skrypt sprawdza także i instaluje brakujące zależności przed uruchomieniem GUI.

#### **Główne elementy skryptu:**

1. **Importowanie bibliotek:**
   - `tkinter`: Biblioteka do tworzenia interfejsów graficznych.
   - `filedialog`, `messagebox`, `scrolledtext`: Moduły `tkinter` do obsługi dialogów do wyboru plików, komunikatów o błędach i tekstów w oknach przewijanych.
   - `os`, `subprocess`, `sys`: Biblioteki systemowe do operacji na plikach, uruchamiania zewnętrznych skryptów i sprawdzania wersji systemu.

2. **Sprawdzanie i instalacja zależności:**
   - Skrypt sprawdza, czy wszystkie wymagane biblioteki (wymienione w `REQUIRED_LIBRARIES`) są zainstalowane w systemie.
   - Jeśli któryś z pakietów jest brakujący, automatycznie uruchamia proces instalacji za pomocą `pip` i wyświetla komunikat o zainstalowanych pakietach.

3. **Moduły i funkcje GUI:**
   - **`select_file(entry, title, filetypes)`**: Funkcja pomocnicza do wyboru pliku za pomocą okna dialogowego. Zaktualizuje odpowiednie pole tekstowe w GUI.
   - **`run_audio_extraction()`**: Uruchamia skrypt `audio_extraction.py`, który wyodrębnia dźwięk z pliku wideo (MP4).
   - **`run_audio_recognition()`**: Uruchamia skrypt `pronoun_recognition.py`, który rozpoznaje zaimki z pliku audio (WAV).
   - **`run_ass_translation()`**: Uruchamia skrypt `main_translator.py` do tłumaczenia plików napisów ASS przy użyciu pliku z danymi o zaimkach.
   - **`run_ass_correction()`**: Uruchamia skrypt `validate_ass.py` do korekty zaimków w plikach ASS.
   - **`load_custom_dictionary()`**: Wczytuje plik słownika z folderu `Mods` i wyświetla jego zawartość w nowym oknie.

4. **Interfejs użytkownika (GUI):**
   - **Moduł wyboru**: Użytkownik wybiera jeden z dostępnych modułów: `audio_extraction`, `audio_recognition`, `ass_translation`, `ass_correction` lub `custom_dictionary`. W zależności od wyboru, wyświetlają się odpowiednie pola w GUI.
   - **Frames**:
     - **`extraction_frame`**: Frame do ekstrakcji audio z wideo.
     - **`recognition_frame`**: Frame do rozpoznawania zaimków z pliku audio.
     - **`ass_frame`**: Frame do tłumaczenia i korekty napisów ASS.
     - **`custom_frame`**: Frame do wczytywania słownika z folderu `Mods`.

5. **Przyciski i akcje:**
   - Każdy moduł ma swój przycisk uruchamiający odpowiednią funkcję. Przyciski zmieniają się dynamicznie w zależności od wybranego modułu.

6. **Struktura folderów i plików:**
   - **`Mods`**: Folder, w którym użytkownik przechowuje pliki słowników.
   - **`audio_extraction.py`, `pronoun_recognition.py`, `main_translator.py`, `validate_ass.py`**: Skrypty, które wykonują konkretne operacje, jak wyodrębnianie audio, rozpoznawanie zaimków, tłumaczenie napisów i korekta napisów.

7. **Funkcja `switch_module(*args)`**:
   - Ta funkcja dynamicznie zmienia widoczny moduł w GUI na podstawie wybranego przez użytkownika modułu. Ukrywa wszystkie inne sekcje (frames) i pokazuje odpowiednią.

8. **Funkcja `populate_custom_listbox()`**:
   - Wczytuje listę plików słowników z folderu `Mods` i wyświetla ją w `Listbox`. Użytkownik wybiera słownik, a zawartość pliku wyświetla się w nowym oknie.

9. **GUI główne:**
   - Okno główne z tytułem „AI Translator - Modules”.
   - Przyciski radiowe umożliwiające wybór modułu.
   - Przycisk „Run” pozwalający uruchomić wybrany moduł.

#### **Podsumowanie:**
Skrypt tworzy intuicyjny interfejs do zarządzania różnymi modułami w projekcie tłumaczenia i rozpoznawania zaimków. Dzięki automatycznemu sprawdzaniu zależności, użytkownik nie musi martwić się o brakujące biblioteki. Interfejs pozwala na łatwe wybieranie plików, a każda akcja jest potwierdzana stosownymi komunikatami.


## `main_translator.py` 

Skrypt `main_translator.py` tworzy interfejs graficzny (GUI) w Tkinterze do tłumaczenia plików napisów `.ass` przy użyciu modelu tłumaczeniowego (takiego jak `facebook/nllb-200-1.3B` z Hugging Face). Obsługuje również dodawanie własnych reguł tłumaczeniowych przy użyciu pliku słownika i zachowuje style w napisach. Oto szczegóły poszczególnych części skryptu:

1. **Ładowanie modelu (`load_translation_model`)**: 
   - Funkcja ta ładuje model tłumaczeniowy oraz tokenizer za pomocą `AutoModelForSeq2SeqLM` i `AutoTokenizer` z biblioteki Hugging Face.

2. **Przetwarzanie tekstu (`extract_text_and_styles` i `rebuild_text_with_styles`)**:
   - Funkcje te są odpowiedzialne za wyodrębnianie i przywracanie stylów w napisach, zachowując je podczas tłumaczenia tekstu.

3. **Tłumaczenie (`translate_text`)**:
   - Funkcja ta tłumaczy tekst dialogu w napisach z języka angielskiego na polski, zachowując style i inne formatowanie.

4. **Zastosowanie reguł słownika (`apply_mod_rules`)**:
   - Po przetłumaczeniu tekstu, stosowane są reguły tłumaczeniowe z pliku słownika. Reguły te mogą zamieniać tekst, ignorować pewne fragmenty lub usuwać je.

5. **Wczytywanie reguł z pliku słownika (`load_mod_rules`)**:
   - Funkcja ta odczytuje plik słownika, który zawiera reguły jak `[replace]`, `[ignore]` i `[delete]`, i wczytuje je do odpowiedniej struktury.

6. **Przetwarzanie pliku `.ass` (`process_ass_file`)**:
   - Funkcja ta przetwarza każdą linię pliku `.ass`, tłumacząc tylko te, które zawierają dialogi, i zachowując resztę pliku (np. formatowanie i inne informacje).

7. **GUI do interakcji z użytkownikiem**:
   - GUI umożliwia użytkownikowi wybór pliku `.ass` i pliku słownika oraz rozpoczęcie procesu tłumaczenia. Umożliwia również zapisanie przetłumaczonego pliku.

**Główne funkcje skryptu:**
- Tłumaczenie plików napisów.
- Zastosowanie własnych reguł tłumaczeniowych (np. zamiana, ignorowanie, usuwanie).
- Zachowanie stylów i formatowania w plikach `.ass`.

## `pronoun_recognition.py`

Ten skrypt `pronoun_recognition.py` służy do rozpoznawania płci na podstawie analizy plików audio, takich jak pliki `.wav`, w katalogu wejściowym. Skrypt przetwarza te pliki, wykrywa aktywność głosową, określa płeć osoby mówiącej na podstawie analizy częstotliwości fundamentalnej (f0) i zapisuje wyniki do pliku logu.

### Kluczowe komponenty skryptu:

1. **Klasa `RozpoznanieZaimnkow`**:
   - **Inicjalizacja**: Konstruktor klasy ustawia domyślne wartości katalogów wejściowych, wyjściowych i tymczasowych, a także parametry takie jak częstotliwość próbkowania, próg głośności (RMS) i czas trwania segmentu audio.
   
2. **Funkcje pomocnicze**:
   - **`format_time`**: Konwertuje czas w sekundach na format `HH:MM:SS`.
   - **`_log_voice`**: Zapisuje wykryte segmenty głosowe z przypisaną płcią (1 dla mężczyzny, 0 dla kobiety) oraz czasem ich wystąpienia.
   - **`_detect_gender`**: Na podstawie analizy częstotliwości fundamentalnej (f0) rozpoznaje płeć. Jeśli median f0 jest mniejszy niż 165 Hz, uznaje to za "Mężczyznę", w przeciwnym razie "Kobieta".
   - **`_compute_rms`**: Oblicza wartość RMS dla segmentu audio, co pozwala na ocenę głośności.
   - **`_detect_voice_activity`**: Używa funkcji `librosa.effects.split` do wykrywania segmentów z aktywnością głosową.
   - **`_process_audio_file`**: Przetwarza jeden plik audio, dzieląc go na segmenty i wykrywając płeć dla każdego segmentu, a wyniki zapisuje do logu.
   
3. **Funkcja `start`**:
   - Przetwarza wszystkie pliki `.wav` w katalogu wejściowym, wykrywając segmenty głosowe i określając płeć. Wyniki są zapisane w pliku tymczasowym (`temp_data.txt`), a najczęściej wykrytą płeć zapisuje do tego samego pliku.

4. **Główna logika skryptu**:
   - Skrypt iteruje przez wszystkie pliki audio w katalogu wejściowym. Dla każdego pliku:
     - Wykrywa aktywność głosową.
     - Dzieli plik na segmenty.
     - Analizuje każdy segment w celu wykrycia płci na podstawie częstotliwości f0.
     - Zapisuje wyniki do logu i pliku tymczasowego.

### Przykłady użycia:
- **Input**: Pliki audio `.wav` w katalogu `../input`.
- **Output**: Logi o wykrytej płci oraz czasach (w formacie HH:MM:SS) zapisane do `voice_log.txt`. Ponadto, wynik większościowy płci (1 - Mężczyzna, 0 - Kobieta) zapisywany do pliku `temp_data.txt`.

### Działanie:
1. Skrypt rozpoczyna przetwarzanie wszystkich plików audio w katalogu `../input`.
2. Dla każdego pliku:
   - Wykrywa segmenty głosowe (czyli fragmenty, gdzie ktoś mówi).
   - Określa płeć na podstawie analizy częstotliwości.
   - Zapisuje wykryte dane do pliku logu oraz oblicza najczęściej wykrytą płeć.
3. Na końcu, najczęściej wykrytą płeć zapisuje do pliku tymczasowego `temp_data.txt`.

### Potencjalne zastosowania:
- **Analiza nagrań głosowych** w celu automatycznego przypisania płci do fragmentów dialogów.
- **Projekt tłumaczeniowy**, gdzie ważne jest odpowiednie przetłumaczenie zaimków w zależności od płci mówiącego.

Ten skrypt `pronoun_recognition.py` służy do rozpoznawania płci na podstawie analizy plików audio, takich jak pliki `.wav`, w katalogu wejściowym. Skrypt przetwarza te pliki, wykrywa aktywność głosową, określa płeć osoby mówiącej na podstawie analizy częstotliwości fundamentalnej (f0) i zapisuje wyniki do pliku logu.

### Kluczowe komponenty skryptu:

1. **Klasa `RozpoznanieZaimnkow`**:
   - **Inicjalizacja**: Konstruktor klasy ustawia domyślne wartości katalogów wejściowych, wyjściowych i tymczasowych, a także parametry takie jak częstotliwość próbkowania, próg głośności (RMS) i czas trwania segmentu audio.
   
2. **Funkcje pomocnicze**:
   - **`format_time`**: Konwertuje czas w sekundach na format `HH:MM:SS`.
   - **`_log_voice`**: Zapisuje wykryte segmenty głosowe z przypisaną płcią (1 dla mężczyzny, 0 dla kobiety) oraz czasem ich wystąpienia.
   - **`_detect_gender`**: Na podstawie analizy częstotliwości fundamentalnej (f0) rozpoznaje płeć. Jeśli median f0 jest mniejszy niż 165 Hz, uznaje to za "Mężczyznę", w przeciwnym razie "Kobieta".
   - **`_compute_rms`**: Oblicza wartość RMS dla segmentu audio, co pozwala na ocenę głośności.
   - **`_detect_voice_activity`**: Używa funkcji `librosa.effects.split` do wykrywania segmentów z aktywnością głosową.
   - **`_process_audio_file`**: Przetwarza jeden plik audio, dzieląc go na segmenty i wykrywając płeć dla każdego segmentu, a wyniki zapisuje do logu.
   
3. **Funkcja `start`**:
   - Przetwarza wszystkie pliki `.wav` w katalogu wejściowym, wykrywając segmenty głosowe i określając płeć. Wyniki są zapisane w pliku tymczasowym (`temp_data.txt`), a najczęściej wykrytą płeć zapisuje do tego samego pliku.

4. **Główna logika skryptu**:
   - Skrypt iteruje przez wszystkie pliki audio w katalogu wejściowym. Dla każdego pliku:
     - Wykrywa aktywność głosową.
     - Dzieli plik na segmenty.
     - Analizuje każdy segment w celu wykrycia płci na podstawie częstotliwości f0.
     - Zapisuje wyniki do logu i pliku tymczasowego.

### Przykłady użycia:
- **Input**: Pliki audio `.wav` w katalogu `../input`.
- **Output**: Logi o wykrytej płci oraz czasach (w formacie HH:MM:SS) zapisane do `voice_log.txt`. Ponadto, wynik większościowy płci (1 - Mężczyzna, 0 - Kobieta) zapisywany do pliku `temp_data.txt`.

### Działanie:
1. Skrypt rozpoczyna przetwarzanie wszystkich plików audio w katalogu `../input`.
2. Dla każdego pliku:
   - Wykrywa segmenty głosowe (czyli fragmenty, gdzie ktoś mówi).
   - Określa płeć na podstawie analizy częstotliwości.
   - Zapisuje wykryte dane do pliku logu oraz oblicza najczęściej wykrytą płeć.
3. Na końcu, najczęściej wykrytą płeć zapisuje do pliku tymczasowego `temp_data.txt`.

### Potencjalne zastosowania:
- **Analiza nagrań głosowych** w celu automatycznego przypisania płci do fragmentów dialogów.
- **Projekt tłumaczeniowy**, gdzie ważne jest odpowiednie przetłumaczenie zaimków w zależności od płci mówiącego.

Jeśli potrzebujesz jakiejkolwiek pomocy lub modyfikacji tego skryptu, daj mi znać!

## `pvalidate_ass.py`

### Kluczowe funkcje:
1. **Konwersja czasu:**
   - Funkcja `time_to_seconds` konwertuje czas w formacie `HH:MM:SS` na sekundy.

2. **Wczytywanie interwałów płci:**
   - Funkcja `load_gender_intervals` odczytuje interwały płci z pliku `.txt`, przypisując płeć (0 dla kobiety, 1 dla mężczyzny) do określonych przedziałów czasowych w napisach.

3. **Dostosowanie zaimków:**
   - Funkcja `adjust_pronouns` zmienia męskie zaimki w dialogach na żeńskie na podstawie słownika `masc_to_fem`.

4. **Przetwarzanie pliku .ass:**
   - Funkcja `process_ass_file` przetwarza plik napisów, wczytując jego linie, identyfikując linie dialogowe w sekcji `[Events]` i dostosowując zaimki na podstawie wykrytych interwałów płci dla każdego znacznika czasowego dialogu.

5. **Interfejs graficzny (GUI):**
   - Prosty interfejs graficzny za pomocą `tkinter` pozwala użytkownikowi na wybór pliku wejściowego `.ass`, pliku z danymi o płci oraz wskazanie lokalizacji zapisu pliku wynikowego.

### Sugestie do poprawy:
1. **Obsługa błędów:**
   - Już obsługujesz błędy związane z plikami (np. `FileNotFoundError`), ale warto dodać sprawdzenie dla błędnych formatów interwałów płci w pliku `.txt` (np. wartości nienumeryczne lub brakujące dane).

2. **Wydajność:**
   - Jeśli przetwarzasz duże pliki `.ass` z wieloma dialogami, warto zoptymalizować część z dostosowywaniem zaimków, przetwarzając plik linia po linii i w większych partiach, co może zmniejszyć zużycie pamięci.

3. **Informacje zwrotne dla użytkownika:**
   - Chociaż `messagebox.showinfo` jest przydatny do komunikatów o sukcesie, można dodać bardziej szczegółowy panel logów lub komunikaty w konsoli, które będą pokazywały postęp przetwarzania większych plików.

4. **Testowanie przypadków brzegowych:**
   - Upewnij się, że słownik (`masc_to_fem`) działa poprawnie dla wszystkich wariantów męskich zaimków, takich jak specyficzne formy regionalne lub bardziej złożone zdania. Może warto rozbudować słownik o dodatkowe przypadki brzegowe, jeśli zajdzie taka potrzeba.

5. **Personalizacja:**
   - Możesz dodać opcję, która pozwoli użytkownikowi wybrać, czy dostosowywać zaimki tylko dla dialogów "żeńskich", "męskich", czy dla obu.

### Przykład użycia:
1. **Uruchamianie skryptu:**
   - Podczas uruchamiania skryptu użytkownik będzie musiał wybrać trzy pliki:
     - Plik `.ass` z napisami.
     - Plik `.txt` z danymi o płci.
     - Ścieżkę do pliku wynikowego, w którym zapisany zostanie przetworzony plik `.ass`.

2. **Proces:**
   - Skrypt odczyta plik napisów, znajdzie linie dialogowe w sekcji `[Events]` i sprawdzi znacznik czasowy każdej z nich w stosunku do interwałów płci. Jeśli płeć się zgadza, dostosuje zaimki w dialogu.



