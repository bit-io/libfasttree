# FastTree (H#)

Następca OSTree: content-addressable, zorientowany blokowo, bez hardlinków.
**Cała biblioteka i CLI są napisane w H#.** Dla innych języków jest stabilne
C ABI (`ft_*`).

> **0.9.0:** FastTree jest używany jako **biblioteka** (`use "bit -> libfasttree" from "ft"`) przez lpm, lepm i
> LegendaryOS-Builder — przez fasadę `ft::api::*` (`src/api.h#`). Zob. `docs/USING-AS-LIBRARY.md`.

## Dlaczego nie OSTree

| Cecha | OSTree | FastTree |
|---|---|---|
| Struktura repo | zbiór plików + hardlinki | jeden obraz (composefs/EROFS) + CAS na chunkach |
| Haszowanie | SHA-256, jednowątkowe | BLAKE3, drzewo Merkle |
| Weryfikacja integralności | przy przełączaniu commitów | dm-verity + digest composefs |
| Modyfikacje lokalne | stateroot | natywne warstwy OverlayFS (ulotne/trwałe) |
| Deduplikacja | całe pliki (hardlink) | chunki FastCDC o zmiennym rozmiarze |
| GC | `ostree prune` (po commitach) | `fasttree gc` (po chunkach, live-set z `CURRENT_TAG` + pins) |
| Autoryzacja rejestru | n/d | pełny OCI Bearer flow (401 → token → retry) |

## Układ repozytorium

```
Bit.hk                  manifest pakietu (bit): lib + CLI, komendy build-lib/test-all/fsck
src/lib.h#              wejście biblioteki (zbiera moduły)
src/api.h#              fasada dla H# (typy proste) — lpm/lepm/builder (0.6)
src/main.h#             binarka `fasttree`
src/blake3.h#           BLAKE3 w czystym H# (zweryfikowany względem referencji)
src/hashing.h#          hashe jako hex, algorytm (blake3 | sha256-fallback)
src/chunker.h#          FastCDC (gear hash)
src/json.h#             parser/serializator JSON (std -> json w H# 0.9 jest płaski)
src/sys.h#              narzędzia zewnętrzne z kodem wyjścia, listowanie drzewa, stderr
src/store.h#            lokalny CAS (shardowany, wersjonowany plikiem FORMAT)
src/manifest.h#         manifest = drzewo Merkle rootfs; build / JSON / diff
src/layers.h#           warstwy OCI: tar + whiteout + opaque + hardlinki + xattr
src/gc.h#               mark-and-sweep (CURRENT_TAG + pins.json), blokada repo + karencja
src/repo.h#             tagi, pins/unpin, rollback, usuwanie tagów
src/derive.h#           derive: nowy tag = baza + zmiany (layering)
src/fsck.h#             weryfikacja integralności: store, manifest, całe repo
src/stats.h#            statystyki: rozmiary, deduplikacja, sieroty, szacunek GC
src/ioengine.h#         wsadowe I/O (backend sekwencyjny + `cat`)
src/dur.h#              (0.9, edycja 2027) fsync pliku/katalogu przez std -> posix
src/lock.h#             (0.9, edycja 2027) flock repozytorium: zapisy współdzielone, gc wyłączny
src/par.h#              (0.9, edycja 2027) równoległe mapowanie zadań (std -> conc)
src/sindex.h#           (0.9) indeks store (INDEX) z odciskiem shardów
src/sign.h#             (0.9) podpisy manifestów (ssh-keygen -Y) i weryfikacja obrazów (cosign)
src/oci.h#              klient rejestru OCI (transport: curl)
src/composefs.h#        obraz composefs + mount + dm-verity
src/overlay.h#          OverlayFS (ulotny tmpfs / trwały)
src/cli.h#              komendy CLI
src/ft.h#               STABILNE C ABI (symbole ft_*) — jedyna powierzchnia FFI
src/tests/*_test.h#     testy jednostkowe H# (75 z 0.8 + 10 nowych plików w 0.9)
scripts/                build-lib.sh, run-tests.sh
```

## Budowanie

Wymaga kompilatora `h#` **1.0+** z zainstalowaną biblioteką standardową (0.9: moduły
`dur`, `lock`, `par` są w edycji 2027 i używają `std -> posix` / `std -> conc`; reszta
projektu zostaje w edycji 2026 — edycje nie przeciekają między plikami).

```bash
scripts/build-lib.sh [--release]   # build/libfasttree.so, .a i build/fasttree
scripts/run-tests.sh [wzorzec]     # testy H# (odtwarza harness `bit test`)
bit build --emit so                # alternatywnie przez bit (.hlib | so | a)
```

Zależności uruchomieniowe (narzędzia, nie biblioteki): `tar`, `cp`, `curl`,
`find`, `ln`; dla `deploy`/`overlay` dodatkowo `mkcomposefs`, `mount.composefs`,
`veritysetup`, `losetup`, `mount` (composefs trzeba zbudować ze źródeł:
`meson setup build -Dfuse=disabled && ninja -C build`).

## Model systemu

Jak FastTree ma się do Fedora Silverblue, skąd biorą się aktualizacje i pakiety
Fedory oraz czego jeszcze brakuje do pełnego systemu: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Komendy CLI

```
fasttree pull <registry>/<repo>:<tag> [--as <nazwa>]   pobierz obraz OCI -> manifest + chunki w CAS
fasttree snapshot <katalog> <tag>         manifest z lokalnego katalogu (bez rejestru)
fasttree list                             tagi z oznaczeniami [current, previous, pinned]
fasttree stats [tag]                      rozmiary, deduplikacja, sieroty, ile zwolni gc
fasttree fsck [--repair]                  weryfikacja store + manifestów (kod 1 przy problemach)
fasttree verify <tag>                     weryfikacja jednego manifestu względem store
fasttree diff <tag-a> <tag-b>             różnice na poziomie plików i chunków
fasttree checkout <tag> <katalog>         odtwórz drzewo ze store (katalog nie może istnieć)
fasttree deploy <tag> [--atomic]          obraz composefs + dm-verity + symlink current
fasttree derive <baza> <katalog-zmian> <nowy-tag>   nowy tag = baza + zmiany (katalog, upperdir overlayfs, warstwa OCI)
fasttree overlay commit <nazwa> <nowy-tag>   zapisz zmiany overlaya na aktywnym wdrożeniu jako tag
fasttree rollback                         wróć do PREVIOUS_TAG (atomowa podmiana symlinku)
fasttree pin <tag> "<notatka>" | pins | unpin <tag>
fasttree rm <tag>                         usuń manifest/artefakty (nie aktywny, nie przypięty)
fasttree gc [--dry-run]                   mark-and-sweep po chunkach
fasttree status [--diff] | overlay create|remove|list|diff | version
```

`fsck` wykrywa uszkodzone obiekty (hash != nazwa), brakujące chunki, niezgodne
rozmiary i root, `CURRENT_TAG`/piny bez manifestu. `--repair` usuwa uszkodzone
obiekty i porzucone `*.tmp.*`; manifestów nie naprawia — brakujące chunki trzeba
dociągnąć ponownym `pull`/`snapshot`.

## Użycie z H#

```h#
mod store
mod manifest

fn main() is
    let o: store::OpenResult = store::open("/var/lib/fasttree/store")
    let b: manifest::BuildResult = manifest::build_default("/srv/rootfs", o.store)
    write(b.manifest.root)
end
```

## C ABI

Eksportuje je moduł `ft` jako `ft_<nazwa>` (`int` → `int64_t`, `string` →
`const char*`). Konwencje: bezstanowe (store/manifest po ścieżce, bez uchwytów),
wyniki złożone jako JSON `{"ok":true,...}` / `{"ok":false,"error":"..."}`,
dane binarne jako hex lub pliki, zwróconych napisów **nie wolno zwalniać**.
Pełna lista: `src/ft.h#`. Rozszerzenia 0.3 (addytywne, `abi_version` nadal 1,
`abi_minor` = 1; `root` = katalog repo jak w `gc_run`):
`repo_tags`, `repo_pins`, `repo_unpin`, `repo_rollback`, `repo_remove_tag`,
`repo_derive` (`abi_minor` = 2),
`fsck_store`, `fsck_manifest`, `fsck_repo`, `stats_manifest`, `stats_repo`.

## Format na dysku (bez zmian, `formatVersion = 1`)

Format jest stabilny: store i manifest zapisane przez dowolną wersję 0.x czyta
każda inna (ten sam `root`, te same granice chunków, ten sam layout).

* **Manifest** `manifests/<tag>.json`: `formatVersion`, `hashAlgo`, `chunker`
  (min/avg/max), `root`, `entries[]` posortowane po `path` (bajtowo).
  Czytelnik z nowszym `formatVersion` **musi** odrzucić plik.
* **Store** `store/objects/<hex[0:2]>/<hex[2:]>` + plik `FORMAT` (dziś `1`).

## Status — co zweryfikowano, a co nie

Zweryfikowane przez uruchomienie (kompilator h# 0.9.0, Linux x86_64):

* BLAKE3: 14 wektorów 0–100 000 B zgodnych z oficjalnym `blake3` (Python).
* FastCDC: granice i hashe chunków identyczne z modelem referencyjnym.
* Root Merkle manifestu przeliczony niezależnie w Pythonie — zgodny.
* Pełny `pull` z fikcyjnego rejestru z **Bearer auth**, whiteoutem, opaque
  whiteoutem, hardlinkiem, symlinkiem i bitem wykonania; rekonstrukcja plików
  ze store bajt w bajt; `pin`, `gc` (usuwanie sierot, abort przy braku manifestu).
* 75 testów H# w 15 plikach (w tym layout_test: /temp -> /state/var/tmp) (`scripts/run-tests.sh`): fsck, repo, stats, ABI, CLI end-to-end, derive, utwardzenie (0.8).
* 0.3: pełny przepływ CLI (snapshot, diff, checkout, fsck z uszkodzeniem i `--repair`, pin/rm/rollback) na prawdziwych plikach.

**Nie zweryfikowane** (brak środowiska): symbole C `ft_*` rozszerzeń 0.3 (sprawdzone tylko z poziomu H#; potrzebny backend LLVM — z backendem C++ kompilator eksportuje nazwy zmanglowane), `.github/workflows/ci.yml`, prawdziwe `mkcomposefs`/`mount.composefs`, `overlay commit` na zamontowanym overlayu (logika `derive` jest testowana na katalogach),
dm-verity z device-mapper, `mount -t overlay` (w testach `deploy` użyto atrap
narzędzi; ścieżki błędów i wykrywanie możliwości są testowane), `ci.yml` na
prawdziwym GitHub Actions.

## Zmiany w 0.9.0

**Status weryfikacji:** zmiany napisano bez dostępu do kompilatora H# — kod 0.9.0 nie był
kompilowany ani uruchamiany. Zweryfikowano osobno (w Pythonie i w powłoce, na prawdziwym
GNU tar/dd/find): równoważność chunkera okienkowego z monolitycznym, scalanie warstw
(whiteout, opaque, zamiana plik↔katalog, odmowa przez symlink wychodzący), parsowanie
rekordów `find` ze ścieżkami z TAB/LF, składnię skryptu `prune`. **Uruchom
`scripts/run-tests.sh` na własnym kompilatorze przed użyciem produkcyjnym** — szczególnie
`lock_par_test`, `store_ext_test` (zstd), `sign_sindex_test` (ssh-keygen).

Bezpieczeństwo i poprawność:
* **Weryfikacja digestów** (`oci.h#`): każdy pobrany blob jest sprawdzany względem
  `layer.digest` (sha256/sha512), niezgodny plik jest usuwany; manifest pobrany po
  `repo@sha256:…` musi mieć ten digest. Naprawiono parsowanie referencji `@sha256:`
  (0.8 wkładało `@sha256` do nazwy repozytorium).
* **Blokada repozytorium** (`lock.h#`): `snapshot`/`pull`/`derive`/`deploy` biorą `flock`
  współdzielony, `gc` wyłączny — `gc` nie skasuje chunków trwającego `pull`. Dodatkowo
  `gc --grace <s>` (domyślnie 600 s w CLI) zostawia świeże sieroty.
* **Trwałość** (`dur.h#`, `sys.h#`): `fsync` + `rename` + `fsync` katalogu dla manifestów,
  CURRENT_TAG i plików sterujących; chunki: tryb `FASTTREE_FSYNC=batch` (domyślny —
  `syncfs` przed zapisem manifestu), `always`, `off`.
* **Unikalne pliki tmp** (`store::put_range(..., wid)`): nazwa zawiera PID i numer wątku.
* **Podpisy** (`sign.h#`): `fasttree sign|verify-sig`, `FASTTREE_SIGN_KEY`,
  `FASTTREE_ALLOWED_SIGNERS` (deploy odmawia niepodpisanych), `FASTTREE_COSIGN_KEY` (pull).
* **Whiteout wg specyfikacji OCI**: dotyczy tylko niższych warstw (stare scalanie
  usuwało własny plik warstwy leżący obok `.wh.*`).
* `list_tree` parsuje rekordy po znakach RS/US, więc ścieżki z TAB/LF nie psują
  parsowania; `snapshot` odmawia ich jawnym komunikatem (materializacja z założenia
  odrzuca znaki sterujące). `diff` widzi zmianę celu symlinku.

Wydajność:
* **Strumieniowanie dużych plików**: pliki > okna (`FASTTREE_WINDOW_KB`, domyślnie 4096)
  są chunkowane oknami (`chunker::scan` przenosi stan), pamięć nie zależy od rozmiaru
  pliku; granice chunków identyczne jak dotąd (format bez zmian).
* **Bez kopii podtablic**: `blake3::hash_range`, `store::put_range` — dedup-hit nie alokuje.
* **Równoległość** (`par.h#`): `--jobs N` / `FASTTREE_JOBS` dla chunkowania (`build_cfg`),
  `fsck` i pobierania warstw. **Domyślnie 1** (zachowanie jak w 0.8) — współbieżność
  runtime'u H# nie była tu sprawdzona, włącz po przejściu testów.
* **Scalanie warstw** wprost z tara (`layers::merge_layer_tar`): zero forków na plik,
  jeden zapis zamiast rozpakuj+kopiuj. `FASTTREE_LAYER_MERGE=copy` wraca do starej ścieżki.
* `store::scan_objects`: jeden `find` zamiast 256×`list_dir` + stat na obiekt; `gc` i
  `stats` korzystają ze skanu, `stats` dodatkowo z indeksu `INDEX` (`fasttree index`).
* `manifest::diff` porównuje chunki bez haszowania.

Funkcje:
* **Wznawianie pobierania** (`.part` + `curl -C -`) i równoległe pobieranie warstw.
* **Kompresja chunków zstd** (opt-in `--compress zstd` / `FASTTREE_COMPRESS=zstd`):
  obiekty `.zst`, hash nadal z surowych bajtów (dedup bez zmian); store dostaje FORMAT 2
  dopiero przy włączeniu kompresji, starsze wersje odmówią otwarcia zamiast nie zobaczyć obiektów.
* Ostrzeżenie o różnych parametrach FastCDC w `diff` i `gc`.

Świadomie NIE zrobione:
* **Wbudowany `crypto::blake3` z H# 1.0** nie jest używany: ma sygnaturę `string -> string`,
  a napis w H# jest zakończony zerem, więc nie nadaje się do danych binarnych.
  Wystarczy w stdlib wariant na `bytes`, by dodać backend jednym wywołaniem w `hashing::hash_range`.
* **`root` Merkle nie obejmuje `link_target` symlinków** (`manifest::entry_hash`). Zmiana
  łamałaby weryfikację istniejących manifestów, więc wymaga podniesienia `format_version`
  manifestu — zostawione do decyzji.

## Zmiany w 0.8.0

* **Naprawa kompilacji**: `sys::write_text` nie zależy już od typu zwracanego
  `fs::write` (bool/void zależnie od stdlib) — błąd „return type mismatch in
  `sys_write_text`: expected `bool`, found `void`”. Wszystkie zapisy tekstowe
  przechodzą przez `sys::write_text` i są **atomowe** (tmp + rename + weryfikacja rozmiaru).
* Usunięto ostrzeżenia M001 (`data` użyte po przeniesieniu) w `store::put` i `ioengine::write_file`.
* **Wydajność**: `blake3::compress` rozwinięty bez alokacji, pełne bloki czytane
  bez pętli wewnętrznych — snapshot ~36 MiB: 2.45 s → 1.57 s, `root` manifestu bez zmian.
* **Bezpieczeństwo**: `text::safe_rel_path` + walidacja ścieżek w `materialize_tree`.
* Dodano brakujące `scripts/build-lib.sh`, `scripts/run-tests.sh`, `docs/`.
* Spójne wersje (`Bit.hk` = `api::version()` = 0.8.0).

## Znane ograniczenia

* **Brak `io_uring`** — H# 0.9 nie ma async I/O ani FFI do liburing.
  `ioengine` zachowuje API (`IoJob`, `read_batch`, `write_batch`), backend jest
  sekwencyjny; składanie plików z chunków idzie przez `cat`.
* **Pamięć**: tablica `[int]` zajmuje 8 B/bajt, więc okno 4 MiB to ~32 MiB RAM (0.9:
  pamięć nie zależy już od rozmiaru pliku). Zwrócone przez C ABI napisy żyją do końca procesu.
* **Ścieżki z tabulatorem lub nową linią**: parsowanie działa, ale `snapshot` je odrzuca
  (materializacja odrzuca znaki sterujące).
* Okienkowe czytanie dużych plików wymaga GNU `dd` (`iflag=skip_bytes,count_bytes`).
* **HTTP przez `curl`** (wbudowany klient H# nie ma TLS ani nagłówków).
  Bloby mają limit 1 h na żądanie; przerwane pobieranie jest wznawiane.
* Hash: `FASTTREE_HASH=sha256` przełącza z BLAKE3 na SHA-256 (fallback).

## Obejścia błędów kompilatora H# 0.9 (patrz komentarze w kodzie)

`u32`/`u64` przesuwają arytmetycznie (stąd `int` + maski), `while i < <literał>
255` bywa obcinane do 8 bitów, `to_string(<wyrażenie>)` i `.len()` w warunkach
potrafią ucinać wartości lub wywalać program, pole struktury w warunku
potrafi trafić w złe pole, literały z `{...}` są interpolowane, `.pop()` i
`std -> strbuf/map` nie mają kodowania w LLVM, `assert_eq` porównuje napisy po
wskaźniku (stąd `src/tests/check.h#`). Kod unika tych konstrukcji; przy
aktualizacji kompilatora warto je ponownie sprawdzić.

## Układ: /temp

Obok `/system /state /packages /tools /home` istnieje `/temp` — odpowiednik `/tmp`. To symlink `temp -> state/var/tmp`
(tworzony przez `layout::apply_compat_links` / `fasttree layout links`, katalog docelowy z `layout::ensure` ma tryb 1777).
Ścieżka dostępna w kodzie jako `layout::Layout.temp` (symlink) i `layout::temp_dir(l)` (katalog docelowy); manifest
wdrożenia zapisuje `[layout] temp = "/temp"`. Zmiana jest wyłącznie dodatkiem — dotychczasowe ścieżki bez zmian.
