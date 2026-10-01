# BCIShow — wydania

Prywatne archiwum instalatorów BCIShow. **Bez kodu źródłowego.**

Każda wersja to osobne wydanie (zakładka *Releases*) z instalatorami
i opisem: data wydania, zawartość wersji i zmiany. Wydania publikuje
automatycznie repozytorium `milaneuro/BCIShow` po oznaczeniu wersji tagiem
`vX.Y.Z`; niczego tu nie wgrywa się ręcznie.

Do każdego wydania dołączony jest `releases.yaml` — inwentarz wszystkich
wersji w chwili tego wydania.

## Licencja a wersje

Licencja obejmuje program na stałe i aktualizacje przez rok. Klient, któremu
aktualizacje się skończyły, używa ostatniej wersji wydanej **przed** datą
`aktualizacje do` w swojej licencji — w `releases.yaml` to ostatnia pozycja
z `date` mniejszą lub równą tej dacie.

Klienci nie mają dostępu do tego repozytorium. Instalatory trafiają do nich
przez Zanfię.
