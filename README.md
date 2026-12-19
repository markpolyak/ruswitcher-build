# ruswitcher-build

[English](#english) · [Русский](#русский)

## English

CI build of [RuSwitcher](https://github.com/rashn/RuSwitcher) from upstream source on a clean GitHub
macOS runner, at a pinned commit. It uses the author's `macos/build_app.sh` with an ad-hoc signature
(not the author's certificate).

Why: RuSwitcher sees all keyboard input. Instead of the release DMG built on the author's machine,
this repo produces a build from reviewed source with a public build log.

### Usage

Actions → `build-ruswitcher` → Run workflow. Input: the full commit SHA of `rashn/RuSwitcher`
(default `fb828dc23feb37c3ac522e384dba934ab230ff3b` = v3.6.0). From a terminal:

```bash
gh workflow run build.yml -R markpolyak/ruswitcher-build -f commit=<SHA>
gh run download <run-id> -R markpolyak/ruswitcher-build
```

The `RuSwitcher-<SHA>` artifact contains `RuSwitcher.zip`, `SHA256SUMS` and upstream `LICENSE` (MIT; required
with redistributed copies). The same checksums are
printed in the `Inspect and package` step log; compare them after downloading. Artifacts are kept for 7 days.
Before building a new version, review the changes with `git diff <old SHA> <new SHA>` in an upstream clone.

### Why dependencies are pinned by SHA, not tags

```yaml
uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

| Reference | Meaning | Can change |
|---|---|---|
| `@v7` | floating tag for the latest v7.x | yes, moved on every release |
| `@v7.0.1` | tag of a specific release | yes, a git tag can be re-pointed |
| `@3d3c42e…` | a specific commit | **no**, the hash identifies the content |

Git tags are mutable. If an Action's maintainer account is compromised, a tag can be re-pointed to a
malicious commit, and every workflow referencing that tag runs it on the next run. This happened in
March 2025 with `tj-actions/changed-files`, whose tags were re-pointed to code that dumped CI secrets.
Pinning by SHA prevents this. The `# v7.0.1` comment tells a human which release the hash corresponds to.

| Dependency | SHA | Release |
|---|---|---|
| `actions/checkout` | `3d3c42e5aac5ba805825da76410c181273ba90b1` | v7.0.1 |
| `actions/upload-artifact` | `cf430e030ddbb5b0abf93d22962f4752f3646cd9` | v7.0.2 |
| `rashn/RuSwitcher` (source) | `fb828dc23feb37c3ac522e384dba934ab230ff3b` | v3.6.0 |

The `Verify commit` step also checks the checked-out RuSwitcher commit against the input SHA.
To check that a hash matches a release: `gh api repos/actions/checkout/commits/v7.0.1 --jq .sha`.
The downside: updates do not arrive automatically. To upgrade an Action, replace the hash by hand
and verify it the same way.

### Signature and macOS permissions

The build is ad-hoc signed, so macOS asks again for Accessibility and Input Monitoring after each
new build. Turn off RuSwitcher's built-in update check, otherwise it offers to replace this build
with the author's release.

## Русский

Сборка [RuSwitcher](https://github.com/rashn/RuSwitcher) из исходников апстрима в GitHub Actions на чистом
macOS-раннере, по зафиксированному коммиту. Используется авторский скрипт `macos/build_app.sh`,
подпись — ad-hoc (без сертификата автора).

Зачем: RuSwitcher видит весь ввод с клавиатуры, поэтому вместо готового релиза, собранного на машине
автора, используется сборка из проверенного исходного кода с открытым логом.

### Запуск

Actions → `build-ruswitcher` → Run workflow, на входе — полный SHA коммита `rashn/RuSwitcher`
(по умолчанию `fb828dc23feb37c3ac522e384dba934ab230ff3b` = v3.6.0). Или из терминала:

```bash
gh workflow run build.yml -R markpolyak/ruswitcher-build -f commit=<SHA>
gh run download <run-id> -R markpolyak/ruswitcher-build
```

Артефакт `RuSwitcher-<SHA>` содержит `RuSwitcher.zip`, `SHA256SUMS` и `LICENSE` апстрима (MIT требует
прикладывать его к распространяемым копиям); суммы печатаются
в логе шага `Inspect and package` — их стоит сверить после скачивания. Артефакт хранится 7 дней.

Перед сборкой новой версии полезно посмотреть изменения: `git diff <старый SHA> <новый SHA>`
в клоне апстрима.

### Почему версии указаны хешами, а не тегами

В workflow все внешние зависимости зафиксированы по SHA коммита:

```yaml
uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

После `@` указывается версия Action. Варианты:

| Запись | Что означает | Может измениться |
|---|---|---|
| `@v7` | плавающий тег на последний v7.x | да, автор двигает его при каждом релизе |
| `@v7.0.1` | тег конкретного релиза | да — тег в git можно перевесить на другой коммит |
| `@3d3c42e…` | конкретный коммит | **нет** — хеш однозначно определяет содержимое |

Теги в git изменяемы. Если аккаунт автора Action скомпрометирован, тег можно перевесить на
вредоносный коммит, и все, кто ссылается на тег, выполнят чужой код при следующем запуске.
Именно так случилось в марте 2025 года с `tj-actions/changed-files`: теги перевесили на код,
выгружавший секреты из CI. Ссылка по хешу от этого защищает. Комментарий `# v7.0.1` — подсказка
для человека, какому релизу соответствует хеш.

Что зафиксировано:

| Зависимость | Хеш | Релиз |
|---|---|---|
| `actions/checkout` | `3d3c42e5aac5ba805825da76410c181273ba90b1` | v7.0.1 |
| `actions/upload-artifact` | `cf430e030ddbb5b0abf93d22962f4752f3646cd9` | v7.0.2 |
| `rashn/RuSwitcher` (исходники) | `fb828dc23feb37c3ac522e384dba934ab230ff3b` | v3.6.0 |

Коммит RuSwitcher дополнительно проверяется в шаге `Verify commit` (`git rev-parse HEAD`
сравнивается с входным SHA).

Проверить соответствие хеша релизу:

```bash
gh api repos/actions/checkout/commits/v7.0.1 --jq .sha
```

Минус подхода — обновления не приходят сами: чтобы перейти на новую версию Action,
нужно вручную заменить хеш (и сверить его тем же способом).

### Подпись и разрешения macOS

Сборка подписана ad-hoc, поэтому после каждой новой сборки macOS заново запросит
разрешения Accessibility и Input Monitoring. Встроенную проверку обновлений в RuSwitcher
стоит выключить — иначе она предложит заменить эту сборку авторским релизом.
