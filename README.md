# Minazee® App — wydania

Instalatory programu Minazee® App. **Bez kodu źródłowego.**

Każda wersja to osobne wydanie (zakładka *Releases*) z instalatorami
i opisem: data wydania, zawartość wersji i zmiany. Do każdego wydania
dołączony jest plik `SHA256SUMS.txt` z sumami kontrolnymi SHA-256,
którymi można sprawdzić pobrany plik.

Program bez licencji działa w Trybie Podstawowym. Licencję kupuje się
w sklepie Minazee; przychodzi mailem razem z linkiem do pobrania.

Do każdego wydania dołączony jest `releases.yaml` — spis wszystkich
wersji w chwili tego wydania.

## Licencja a wersje

Licencja obejmuje program na stałe i aktualizacje przez rok. Klient, któremu
aktualizacje się skończyły, używa ostatniej wersji wydanej **przed** datą
`aktualizacje do` w swojej licencji — w `releases.yaml` to ostatnia pozycja
z `date` mniejszą lub równą tej dacie.
