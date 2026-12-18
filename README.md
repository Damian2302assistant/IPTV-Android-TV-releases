# IPTV TV — wydania APK

Gotowe pliki APK aplikacji IPTV na Android TV. Kod jest prywatny, tu są tylko wydania.

## Którą wersję instalować

| Co | Wersja | Gdzie |
|---|---|---|
| **Wersja w aplikacji (stabilna)** | najnowsze wydanie oznaczone **Latest** | zakładka Releases → Latest. Aplikacja sama ją proponuje: Ustawienia → Sprawdź aktualizację |
| **Glass TV (test)** | wydania z „Glass” w nazwie (`test-N`) | tylko do testu na X96, instalacja ręczna przez adb. Nie trafia do aktualizatora |
| Test z main | `build-N` oznaczone Pre-release | wersje kandydujące, instalacja ręczna. Nie trafia do aktualizatora, dopóki nie zostanie awansowana |
| Test gałęzi | `test-N` bez „Glass” w nazwie | jednorazowe testy poprawek przed scaleniem, archiwalne |

Aktualizator w aplikacji czyta tylko wydanie **Latest**, więc nic oznaczonego jako Pre-release nie zainstaluje się samo.

## Rodzaje tagów

- `build-N` bez Pre-release — pełne wydanie (było kiedyś w aktualizatorze).
- `build-N` z Pre-release — build z gałęzi main, testowy, nieawansowany.
- `test-N` — build z gałęzi roboczej. Glass TV ma w nazwie „Glass”.

Numer `N` to versionCode, więc nowszy numer zawsze instaluje się jako aktualizacja starszego (`adb install -r`).

Historia zmian jest w opisie każdego pełnego wydania.
