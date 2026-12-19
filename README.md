# AmneziaWG GKI Kernel Module & App Auto-Builder

Автоматическая сборка модуля ядра **AmneziaWG** (`amneziawg.ko`), пропатченных утилит (`awg`, `awg-quick`) и Android-приложения (`AmneziaWG.apk`) в единый ZIP-архив для **KernelSU / KernelSU Next** (и совместимых root-менеджеров) под Android GKI-ядра.

---

## Возможности

- **Модуль ядра без исходников ядра устройства**: собирается в контейнере [DDK (`ylarod/ddk-min`)](https://github.com/ylarod/ddk) под целевой KMI (например, `android14-6.1`) с подменой `UTS_RELEASE` (`vermagic`) под конкретную строку `uname -r`.
- **Обход ограничений экспорта символов GKI (`gki_ksyms.c`)**: динамическое разрешение неэкспортированных символов ядра (криптография, `dst_cache`, `ip_tunnel_header_ops`, `siphash` и др.) при загрузке модуля через `kprobes` + `kallsyms_lookup_name`.
- **Поддержка встроенного WireGuard**: патч `compat.h` снимает блокировку сборки при наличии встроенного в ядро WireGuard и добавляет совместимость таймеров.
- **Пропатченные `awg-tools` и встроенное приложение**:
  - Приоритет модуля ядра: `awg-quick` проверяет наличие `/sys/module/amneziawg` перед запуском userspace-бэкенда `amneziawg-go`.
  - В сборке `AmneziaWG.apk` исправлены имена бинарников (`libawg.so` / `libawg-quick.so`) и применены фиксы работы с kernel-бэкендом, поэтому ручное копирование утилит **не требуется**.
  - Поддержка 16 KB page size (`zipalign -P 16`).
- **Интеграция с KernelSU Next**:
  - Автоматическая загрузка `amneziawg.ko` при старте системы (`post-fs-data.sh`).
  - Автоматическая установка `AmneziaWG.apk` при прошивке модуля (`customize.sh`) и удаление при удалении модуля (`uninstall.sh`).
  - Отображение живого статуса загрузки модуля в карточке менеджера (`status: ✅ Loaded` / `❌ Failed`).
  - Кнопка **«Действие»** (`action.sh`) для повторной попытки `insmod` и диагностики (`dmesg`, `/proc/modules`, проверка утилит и APK).

---

## Как собрать (GitHub Actions)

1. Сделайте форк репозитория (или поместите workflow в `.github/workflows/build-awg.yml`).
2. Узнайте параметры ядра вашего устройства (в терминале с root или через `adb shell`):
   ```sh
   uname -r
   ```
   Например: `6.1.162-android14-11-g9dd05ae3a1de-ab16261587` (из этой строки видно, что ветка KMI — `android14-6.1`).
3. Перейдите во вкладку **Actions** → **Build AmneziaWG GKI Module** → **Run workflow** и укажите параметры:

| Параметр | Описание | Значение по умолчанию |
| --- | --- | --- |
| `kmi` | Ветка GKI KMI (тег образа `ylarod/ddk-min`) | `android14-6.1` |
| `awg_tag` | Тег/ветка репозитория `amneziawg-linux-kernel-module` | `v3.1.20261113-02` |
| `target_uname` | Точная строка `uname -r` вашего устройства (`vermagic`) | `6.1.162-android14-11-g9dd05ae3a1de-ab16261587` |
| `app_ref` | Ветка или тег `amneziawg-android` | `master` |

4. После завершения сборки скачайте артефакт `amneziawg-kmod-<kmi>`. Внутри находятся:
   - `amneziawg-kmod-<kmi>.zip` — готовый модуль для прошивки в KernelSU / KernelSU Next;
   - `amneziawg.ko` — скомпилированный модуль ядра отдельно;
   - `AmneziaWG.apk` — подписанный APK отдельно.

---

## Постоянная подпись APK (опционально)

Если секреты подписи не заданы, workflow при каждом запуске генерирует новый временный ключ (`release.keystore.jks`). Из-за этого при обновлении модуля поверх уже установленного приложения `pm install -r` завершится конфликтом подписи.

Чтобы обновления устанавливались без удаления старой версии, добавьте свой keystore в **Settings → Secrets and variables → Actions**:

| Secret | Описание |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | Файл `.jks` / `.keystore`, закодированный в base64 (`base64 -w0 release.keystore.jks`) |
| `ANDROID_KEYSTORE_PASSWORD` | Пароль от хранилища ключей |
| `ANDROID_KEY_ALIAS` | Alias ключа |
| `ANDROID_KEY_PASSWORD` | Пароль от ключа |

---

## Установка на устройство

> **Важно:** Если у вас уже установлено официальное приложение AmneziaWG (из Google Play или GitHub Releases), **удалите его перед прошивкой модуля**, иначе встроенная установка APK не пройдёт из-за несовпадения цифровой подписи.

1. Скачайте `amneziawg-kmod-<kmi>.zip` на телефон.
2. Откройте **KernelSU Next** (или KernelSU / Magisk) → **Модули** → **Установить** и выберите скачанный ZIP.
3. Перезагрузите устройство.
4. Откройте установленное приложение **AmneziaWG**:
   - Перейдите в **Настройки** (Settings) и включите **Use kernel module** (Использовать модуль ядра).
   - Выдайте приложению root-права в менеджере KernelSU Next.
5. Импортируйте или включите туннель.

---

## Проверка статуса и диагностика

После перезагрузки в списке модулей KernelSU Next в описании карточки будет отображаться актуальное состояние:

- `status: ✅ Loaded (v...) | <kmi>` — модуль успешно загружен в ядро (`/sys/module/amneziawg` существует).
- `status: ❌ Failed (...)` — ошибка при `insmod` (например, несовпадение `vermagic` или отсутствующий символ).
- `status: ⏳ Reboot required to load module` — требуется перезагрузка после установки.

Для подробной проверки нажмите кнопку **«Действие»** (Action) на карточке модуля — скрипт выведет:
- текущий `uname -r` и запись из `/proc/modules`;
- последние ошибки ядра из `dmesg` (если загрузка не удалась);
- статус бинарников `/system/bin/awg`, `/system/bin/awg-quick` и установленного пакета `org.amnezia.awg`.

---

## Используемые проекты

- [amnezia-vpn/amneziawg-linux-kernel-module](https://github.com/amnezia-vpn/amneziawg-linux-kernel-module)
- [amnezia-vpn/amneziawg-tools](https://github.com/amnezia-vpn/amneziawg-tools)
- [amnezia-vpn/amneziawg-android](https://github.com/amnezia-vpn/amneziawg-android)
- [ylarod/ddk](https://github.com/ylarod/ddk)
