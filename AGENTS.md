# AGENTS.md

Инструкции для AI-агентов (Claude Code, Codex и др.), работающих с этим репозиторием.

## Что это

Один статический Go-бинарник `keenetic-tools` для роутеров **Keenetic с Entware**:

- `keenetic-tools awg-cron install [hourly|daily] | uninstall | run` — cron-задание, которое
  перезапускает AmneziaWG-туннель через `/opt/etc/init.d/S52awg-opkgtun0 restart`;
- `keenetic-tools awg-monitor КОМАНДА` (или `awg-monitor КОМАНДА` через симлинк) — мониторинг
  туннеля: замеры, события, дампы при сбоях, снимки конфигурации, проверки доменов, поиск
  соединений мимо туннеля.

Бинарник исполняется **только на роутере** (под root), собирается кросс-компиляцией на ПК.
Пользователь ставит его из **GitHub Releases** через `scripts/install.sh` (тоже файл релиза); релиз — это тег
`v*` (GoReleaser в `.github/workflows/release.yml`). Push в `main` релизом не является, но
README в `main` должен описывать последний релиз.

## Структура

| Путь | Назначение |
|------|------------|
| `cmd/keenetic-tools/` | диспетчер: подкоманды и `argv[0] == awg-monitor`; встроенный маркер бинарника |
| `internal/sys/` | граница с системой: `Env` (префикс путей `Root`, `Runner` для внешних команд, часы, `Sleep`, `Kill`), атомарная запись, `OpenOwn` (без симлинков), `flock`, `FSType`, часовой пояс из `/opt/etc/localtime` |
| `internal/cli/` | общий контракт подкоманд: `Fail` (ошибка «Ошибка: ...»), `Exit` (код без сообщения), `Code` |
| `internal/sys/systest/` | фейковый роутер для тестов: `t.TempDir()` как корень, сценарные команды, фиксированное время |
| `internal/markers/` | маркеры файлов и строк crontab — **не менять** после релиза |
| `internal/crontab/` | правка `/opt/etc/crontab` по суффиксу-маркеру с бэкапом; установка/перезапуск cron |
| `internal/conf/` | разбор `KEY=value`-конфига без shell-семантики, правка с сохранением комментариев |
| `internal/selfbin/` | установка себя в `/opt/bin/keenetic-tools`, симлинк `/opt/bin/awg-monitor` |
| `internal/awgcron/` | `awg-cron` |
| `internal/monitor/` | `awg-monitor`: замер (`probe.go`), сбор (`collect.go`), снимки и diff, домены, маршрутизация, захват DNS, отчёты, bundle, установка |
| `Taskfile.yml` | сборка и разработка: `build`/`all`/`deploy`/`verify`/`check`/`lint`/`test`/`race`; единственное место флагов сборки, кроме `.goreleaser.yaml` |
| `.goreleaser.yaml` | релизная сборка; флаги совпадают с `Taskfile.yml` (иначе `task verify` не сойдётся) |
| `scripts/install.sh` | установка/обновление бинарника (архитектура, `SHA256SUMS`) и `uninstall` всего, что создаёт keenetic-tools. Публикуется в релизе (`latest/download/install.sh`) и входит в `SHA256SUMS`; краткий, только POSIX sh. Новый файл на роутере — добавить его удаление сюда и в `docs/artifacts.md` |
| `scripts/add-ssh-user.sh` | Разовая shell-утилита (не часть бинарника): пользователь со входом по SSH-ключу (ключи из `/opt/root/.ssh/authorized_keys`) и правом `sudo`. Правит `/opt/etc/passwd`, `group`, `sudoers` с бэкапами `*.bak-adduser`, идемпотентна. Скачивается напрямую из `main`, поэтому push в `main` для неё — релиз; только POSIX sh (BusyBox ash). |

## Раскладка на роутере

- `/opt/bin/keenetic-tools` — бинарник; «наш», если содержит строку `# keenetic-tools: keenetic-tools`
  (`markers.Embedded`, используется в `main`, чтобы линкер её не выбросил).
- `/opt/bin/awg-monitor` — симлинк на `keenetic-tools`.
- `/opt/etc/awg-monitor.conf` — конфиг; 1-я строка `# keenetic-tools: awg-monitor`.
- `/opt/etc/crontab`: `* * * * * root /opt/bin/awg-monitor collect >/dev/null 2>&1 # keenetic-tools: awg-monitor`
  и `01 * * * * root /opt/bin/keenetic-tools awg-cron run # keenetic-tools: awg-cron`.
  Бэкапы: `crontab.awg-monitor-backup.XXXXXX`, `crontab.awg-backup.XXXXXX`.
- `/tmp/awg-restart.lock`, `/tmp/awg-monitor.lock` — `flock` с PID внутри; `/tmp/awg-restart.log` —
  лог последнего рестарта; `/tmp/awg-monitor.*` — состояние захвата DNS (RAM). `/tmp` общий для всех
  пользователей: файлы с фиксированными именами открывать только через `env.OpenOwn`/`WriteAtomic`
  (симлинк или чужой файл не открываются, а пересоздаются).
- Бинарник удаляется только последним компонентом: `awg-cron uninstall` оставляет его, если
  установлен монитор, и наоборот.

## Как работает awg-monitor

- Каталог логов задаётся `--log-dir`, хранится в конфиге (`LOG_DIR`). Установщик отказывается от
  каталогов на `tmpfs`/`ramfs`/внутренней флеш-ФС. В каталоге лежит файл-маркер `.awg-monitor`: без
  него `collect` ничего не пишет (диск отключён — не писать в пустую точку монтирования в RAM).
- `collect` (cron, раз в минуту): `flock`, замер, строка `key=value` в `samples/ДАТА.log`, события в
  `events.log` + syslog, дамп при переходе в `DOWN`, хэш конфигурации раз в `CONFIG_EVERY` минут →
  снимок при изменении, раз в сутки удаление старше `KEEP_DAYS`, состояние в `state`.
- Секреты (`PrivateKey`, `PresharedKey`) вырезаются из снимков; `bundle` проверяет архив на ключи из
  конфига AWG и удаляет его при совпадении.
- Формат строки замера читают `report` и `status`: при добавлении полей не менять смысл
  существующих ключей. Так же — `domains/*.log`, `missed/*.log`, `events.log`.
- Сетевые пробы — `net/http` с `SO_BINDTODEVICE` (`internal/monitor/net.go`), стадия сбоя
  `dns`/`tcp`/`tls`/`http`/`cert`/`iface` по `httptrace`. Внешние команды: `awg`, `ping`, `ndmc`,
  `opkg`, `ip`, `tcpdump`, `dmesg`, `top`, `free`, init-скрипты; вывод `ndmc` очищается от `ESC[K`.

## Правила для изменений

1. **Безопасность прежде всего**: бинарник работает под root на роутере. Не удалять и не
   перезаписывать то, что установщик не создавал; проверять маркер, симлинки, существование
   файлов. Новая логика должна быть идемпотентной (повторный `install` не плодит дубликаты).
2. Все пути роутера — через `env.P(...)`/методы `Env`, все внешние команды — через `env.Run`,
   время — через `env.Now`. Иначе код нельзя проверить на фейковом роутере.
3. Только stdlib и `golang.org/x/crypto/x509roots/fallback`. `CGO_ENABLED=0`.
4. Сообщения пользователю — **на русском**; комментарии в коде — на английском, коротко.
5. Не менять маркеры (`internal/markers`) и строки crontab — по ним находятся установленные копии.
6. При изменении CLI/поведения обновить `usage()` и `README.md`.
7. Флаги сборки в `Taskfile.yml` и `.goreleaser.yaml` должны совпадать; версия Go — строка `toolchain`
   в `go.mod`.
8. Окончания строк — **LF** (`.gitattributes`). Репо лежит на Windows-ФС — не допускать CRLF.
9. **Shell-версия (`install-awg-cron.sh`, `awg-monitor.sh`, `awg-restart`) нигде не
   устанавливалась** — это подтверждено владельцем. Её файлы, маркеры (`# keenetic-awg-restart: ...`),
   пути (`/opt/sbin/awg-scheduled-restart`, `/opt/etc/cron.*/awg-restart`) и lock-каталоги не
   поддерживать: миграцию, legacy-маркеры и совместимость с ними не добавлять. Скрипты в истории git
   и фраза «push в `main` = релиз» в старых версиях этого файла — не доказательство установок.
   Совместимость нужна только с тем, что уже вышло релизом Go-бинарника (тег `v*`).
10. Код совместимости со старыми установками добавлять, только если такие установки подтверждены
    (вышедший релиз или слова владельца). В ревью «могли установить» — вопрос к владельцу, а не
    находка для исправления.

## Проверка

Роутера в окружении нет; **не запускать** `install`/`uninstall`/`collect`/`enable`/`disable`/`awg-cron`
на машине разработчика — они пишут в `/opt`, вызывают `opkg` и init-скрипты. Всё проверяется тестами
на фейковом роутере (`internal/sys/systest`):

```sh
task check                     # всё ниже, кроме -race
gofmt -l .                     # пусто
go vet ./...
go run honnef.co/go/tools/cmd/staticcheck@latest ./...
go test ./...                  # в CI ещё -race (task race)
task all                       # 4 архитектуры + install.sh, размер ≤ 8 МиБ
sh -n scripts/*.sh             # синтаксис shell-утилит
git ls-files --eol             # везде lf
```

Новое поведение — новый сценарий в `*_test.go`: фикстуры вывода команд через `Runner.On`/`OnFunc`,
файлы `/proc`, `/sys`, конфиги — через `Router.Write`, сеть — `fakeNet` в тестах монитора.

## Заметки проекта в Obsidian Vault (нашей базе знаний)

- Vault пользователя на Windows-машине: `C:\Users\asifo\Documents\Obsidian Vault`
  (в текущем окружении монтируется как `/mnt/c/Users/asifo/Documents/Obsidian Vault`).
- Проектные заметки лежат в `Projects/keenetic-tools/`: главная `keenetic-tools.md`,
  спеки фич — `Specs/Features/`, разборы и инсайты — `Инсайты/Мысли/`.
- Там же контекст по роутеру и VPN (гид ShidlaSGC, диагностика нестабильного AWG-туннеля);
  вне vault, рядом в `Documents/`, лежат артефакты роутера: копию init-скрипта
  `S52awg-opkgtun0` и конфиги AmneziaWG.
- **Заметки могут отставать**: на момент 2026-12 они описывали shell-версию проекта
  (`ridhid/keenetic-tools`, «push в main = релиз»). Источник истины — этот репозиторий
  и правила выше; при изменении CLI/поведения синхронизировать заметки vault с `README.md`.

## Git

- Ветка по умолчанию — `main`; GitHub: `asiforis/keenetic-tools`.
- Релиз: тег `vX.Y.Z` → GoReleaser публикует бинарники и `SHA256SUMS`, затем workflow сверяет их с `task all`.
- Не коммитить секреты, бэкапы и логи роутера (см. `.gitignore`).
