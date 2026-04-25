# Tecnam PRO

Statyczna aplikacja do szybkiego local-planningu lotniskowego dla Tecnama P2006T.

## GitHub Pages

Repo jest przygotowane pod GitHub Pages:

1. wrzuć pliki do repozytorium,
2. w ustawieniach repo włącz GitHub Pages z `GitHub Actions`,
3. workflow z `.github/workflows/deploy-pages.yml` opublikuje stronę automatycznie.

## AVWX

Publiczny plik `avwx-config.js` nie zawiera tokena.

Do lokalnego lub prywatnego użycia możesz skopiować:

- `avwx-config.local.example.js`

do:

- `avwx-config.local.js`

i wkleić własny token AVWX.

Nie commituj ani nie wrzucaj `avwx-config.local.js` do publicznego repo, bo ujawni token API.
Jeśli chcesz mieć live AVWX na publicznym GitHub Pages, potrzebny będzie backend/proxy albo świadoma zgoda na publiczne ujawnienie tokena.

## Pliki statyczne

Aplikacja używa ścieżek względnych, więc działa z podkatalogu GitHub Pages.
