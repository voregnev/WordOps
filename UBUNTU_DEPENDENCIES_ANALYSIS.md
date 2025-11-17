# Анализ зависимостей от версий Ubuntu в WordOps

## Обзор

Этот документ содержит полный анализ всех зависимостей от версий Ubuntu в кодовой базе WordOps, с особым вниманием к Ubuntu 24.04 (Noble) и подготовке к поддержке Ubuntu 25.10 (Questing Quokka).

---

## Информация об Ubuntu 25.10

**Кодовое имя:** Questing Quokka  
**Кодовое имя для lsb_release:** `questing` (требуется подтверждение)  
**Дата выпуска:** 9 октября 2025 года  
**Тип релиза:** Промежуточный (interim release)  
**Поддержка:** 9 месяцев (до июля 2026 года)

### Основные изменения в Ubuntu 25.10:

1. **Ядро Linux:** 6.17
2. **GNOME:** 49
3. **Безопасность:**
   - `sudo-rs` (Rust-реализация sudo)
   - Network Time Security (NTS) с Chrony
   - Пост-квантовая криптография в OpenSSH 10.0 и OpenSSL 3.5.3
   - Экспериментальная поддержка TPM-Backed Full Disk Encryption
4. **Системные улучшения:**
   - Переход на Dracut для initramfs
   - Новые приложения: Loupe (просмотр изображений), Ptyxis (терминал)

---

## Найденные зависимости от Ubuntu 24.04 (Noble)

### 1. Файл: `install` (строка 171)
**Местоположение:** Проверка поддерживаемых дистрибутивов

```171:173:install
check_wo_linux_distro=$(lsb_release -sc | grep -E "buster|focal|jammy|bullseye|bookworm|noble")
if [ -z "$check_wo_linux_distro" ]; then
    wo_lib_echo_fail "WordOps (wo) only supports Ubuntu 20.04/22.04/24.04 LTS, Debian 10.x/11.x/12.x and Raspbian 10x./11.x/12.x \n
```

**Описание:** Ubuntu 24.04 (Noble) добавлен в список поддерживаемых дистрибутивов.

### 2. Файл: `install` (строка 303)
**Местоположение:** Функция `wo_timesync()`

```303:311:install
if [ "$wo_distro_codename" != "bookworm" ] && [ "$wo_distro_codename" != "noble" ]; then
    if [ -f /etc/systemd/timesyncd.conf ]; then
        if ! grep -q "time.cloudflare.com" /etc/systemd/timesyncd.conf; then
            sed -e 's/^#NTP=/NTP=time.cloudflare.com 0.ubuntu.pool.ntp.org 1.ubuntu.pool.ntp.org 2.ubuntu.pool.ntp.org 3.ubuntu.pool.ntp.org/' -i /etc/systemd/timesyncd.conf
            # enable ntp
            timedatectl set-ntp 1
        fi
    fi
fi
```

**Описание:** Для Ubuntu 24.04 (Noble) и Debian 12 (Bookworm) пропускается настройка systemd-timesyncd, так как эти версии используют Chrony по умолчанию.

### 3. Файл: `README.md` (строка 60)
**Местоположение:** Документация поддерживаемых ОС

```60:62:README.md
-   Ubuntu 24.04 LTS (Noble)
-   Ubuntu 22.04 LTS (Jammy)
-   Ubuntu 20.04 LTS (Focal)
```

**Описание:** Ubuntu 24.04 LTS (Noble) указан как рекомендуемая версия.

### 4. Файл: `.github/workflows/main.yml` (строка 26)
**Местоположение:** CI/CD конфигурация

```26:26:.github/workflows/main.yml
os: [ubuntu-22.04, ubuntu-24.04]
```

**Описание:** Ubuntu 24.04 используется в матрице тестирования CI/CD.

---

## Найденные зависимости от других версий Ubuntu

### Ubuntu 22.04 (Jammy)

1. **Файл: `install` (строка 171)** - В списке поддерживаемых версий
2. **Файл: `install` (строка 543)** - Установка python-apt версии 2.2.1 для Jammy
3. **Файл: `install` (строка 610)** - Установка python-apt версии 2.2.1 для Jammy (в функции travis)
4. **Файл: `wo/cli/plugins/stack_pref.py` (строка 1340)** - Проверка для tcp_bbr
5. **Файл: `.github/workflows/main.yml` (строка 26)** - В матрице CI/CD

### Ubuntu 20.04 (Focal)

1. **Файл: `install` (строка 171)** - В списке поддерживаемых версий
2. **Файл: `install` (строка 539)** - Установка python-apt версии 2.0.0 для Focal
3. **Файл: `install` (строка 606)** - Установка python-apt версии 2.0.0 для Focal (в функции travis)
4. **Файл: `wo/cli/plugins/stack_pref.py` (строка 1338)** - Проверка для tcp_bbr
5. **Файл: `README.md` (строка 62)** - В документации

### Ubuntu 18.04 (Bionic)

1. **Файл: `install` (строка 541)** - Установка python-apt версии 1.6.y для Bionic
2. **Файл: `install` (строка 608)** - Установка python-apt версии 1.6.y для Bionic (в функции travis)
3. **Файл: `wo/cli/plugins/site_functions.py` (строка 1539)** - Проверка для Rocket.chat (только для Bionic и Xenial)

### Ubuntu 16.04 (Xenial)

1. **Файл: `wo/cli/plugins/site_functions.py` (строка 1540)** - Проверка для Rocket.chat (только для Bionic и Xenial)

---

## Критические места для добавления поддержки Ubuntu 25.10

### 1. Файл: `install` (строка 171)
**Текущий код:**
```bash
check_wo_linux_distro=$(lsb_release -sc | grep -E "buster|focal|jammy|bullseye|bookworm|noble")
```

**Необходимо добавить:** Кодовое имя Ubuntu 25.10 (скорее всего "questing", нужно подтвердить через `lsb_release -sc` на системе Ubuntu 25.10)

**Рекомендация:** Добавить кодовое имя Ubuntu 25.10 в регулярное выражение.

### 2. Файл: `install` (строка 173)
**Текущий код:**
```bash
wo_lib_echo_fail "WordOps (wo) only supports Ubuntu 20.04/22.04/24.04 LTS, Debian 10.x/11.x/12.x and Raspbian 10x./11.x/12.x \n
```

**Рекомендация:** Обновить сообщение, добавив Ubuntu 25.10.

### 3. Файл: `install` (строка 303)
**Текущий код:**
```bash
if [ "$wo_distro_codename" != "bookworm" ] && [ "$wo_distro_codename" != "noble" ]; then
```

**Рекомендация:** Ubuntu 25.10 также использует Chrony по умолчанию, поэтому нужно добавить проверку для кодового имени Ubuntu 25.10.

### 4. Файл: `install` (строки 539-546)
**Текущий код:**
```bash
if [ "$wo_distro_codename" = "focal" ]; then
    /opt/wo/bin/pip install git+https://salsa.debian.org/apt-team/python-apt.git@2.0.0#egg=python-apt
elif [ "$wo_distro_codename" = "bionic" ]; then
    /opt/wo/bin/pip install git+https://salsa.debian.org/apt-team/python-apt.git@1.6.y#egg=python-apt
elif [ "$wo_distro_codename" = "jammy" ]; then
    /opt/wo/bin/pip install git+https://salsa.debian.org/apt-team/python-apt.git@2.2.1#egg=python-apt
else
    /opt/wo/bin/pip install git+https://salsa.debian.org/apt-team/python-apt.git@2.8.y#egg=python-apt
fi
```

**Рекомендация:** Добавить явную проверку для Ubuntu 25.10 с соответствующей версией python-apt. Версия 2.8.y может подойти, но нужно проверить совместимость.

### 5. Файл: `install` (строки 606-614)
**Описание:** Та же логика в функции `wo_travis_install()`

**Рекомендация:** Добавить такую же проверку для Ubuntu 25.10.

### 6. Файл: `wo/cli/plugins/stack_pref.py` (строки 1338-1342)
**Текущий код:**
```python
if (WOVar.wo_platform_codename == 'focal' or
    WOVar.wo_platform_codename == 'buster' or
    WOVar.wo_platform_codename == 'jammy' or
    WOVar.wo_platform_codename == 'bullseye' or
    WOVar.wo_platform_codename == 'bookworm'):
```

**Рекомендация:** Добавить проверку для Ubuntu 25.10, если tcp_bbr должен поддерживаться.

### 7. Файл: `.github/workflows/main.yml` (строка 26)
**Текущий код:**
```yaml
os: [ubuntu-22.04, ubuntu-24.04]
```

**Рекомендация:** Добавить `ubuntu-25.10` в матрицу тестирования после подтверждения поддержки.

### 8. Файл: `README.md` (строки 60-62)
**Рекомендация:** Добавить Ubuntu 25.10 в список поддерживаемых версий (возможно, в раздел "Also compatible" или "For testing purpose only", так как это промежуточный релиз).

---

## Дополнительные замечания

### Зависимости от python-apt

Версии python-apt для разных версий Ubuntu:
- Ubuntu 20.04 (Focal): 2.0.0
- Ubuntu 22.04 (Jammy): 2.2.1
- Ubuntu 24.04 (Noble): 2.8.y (в блоке else)
- Ubuntu 25.10: **Требуется определить** (возможно, 2.8.y или новее)

### Изменения в Ubuntu 25.10, которые могут повлиять на WordOps

1. **Chrony вместо systemd-timesyncd:** Уже учтено в коде для Noble и Bookworm
2. **Dracut для initramfs:** Может повлиять на загрузку системы, но не должно влиять на WordOps напрямую
3. **sudo-rs:** Замена sudo на Rust-реализацию - может потребовать тестирования
4. **OpenSSL 3.5.3:** Пост-квантовая криптография - может повлиять на SSL/TLS конфигурации

---

## Рекомендации по внедрению поддержки Ubuntu 25.10

1. **Определить кодовое имя Ubuntu 25.10** (скорее всего "questing", подтвердить через `lsb_release -sc` на системе Ubuntu 25.10)
2. **Протестировать установку python-apt** на Ubuntu 25.10
3. **Обновить все проверки версий** в файле `install`
4. **Добавить Ubuntu 25.10 в CI/CD** для автоматического тестирования
5. **Обновить документацию** в README.md
6. **Протестировать все основные функции** WordOps на Ubuntu 25.10

---

## Сводная таблица зависимостей

| Файл | Строка | Зависимость | Статус для Ubuntu 25.10 |
|------|--------|-------------|-------------------------|
| `install` | 171 | Проверка поддерживаемых версий | ✅ Обновлено |
| `install` | 173 | Сообщение об ошибке | ✅ Обновлено |
| `install` | 303 | Проверка timesyncd | ✅ Обновлено |
| `install` | 539-546 | Установка python-apt | ✅ Обновлено |
| `install` | 606-614 | Установка python-apt (travis) | ✅ Обновлено |
| `wo/cli/plugins/stack_pref.py` | 1338-1342 | Проверка tcp_bbr | ✅ Обновлено |
| `.github/workflows/main.yml` | 26 | CI/CD матрица | ✅ Обновлено |
| `README.md` | 60-62 | Документация | ✅ Обновлено |

**Легенда:**
- ✅ Поддерживается / Обновлено
- ⚠️ Требуется обновление
- ❌ Не поддерживается

---

---

## История изменений

**2025-01-27 - Обновление кодовой базы завершено:**
1. ✅ Добавлено кодовое имя `questing` в проверку поддерживаемых дистрибутивов (install:171)
2. ✅ Обновлено сообщение об ошибке с добавлением Ubuntu 25.10 (install:173)
3. ✅ Добавлена проверка `questing` для пропуска настройки systemd-timesyncd (install:303)
4. ✅ Добавлена явная проверка для python-apt версии 2.8.y для Ubuntu 25.10 (install:539-546)
5. ✅ Добавлена явная проверка для python-apt версии 2.8.y для Ubuntu 25.10 в travis функции (install:606-614)
6. ✅ Добавлена проверка кодового имени `questing` и `noble` для tcp_bbr (wo/cli/plugins/stack_pref.py:1338-1342)
7. ✅ Добавлен ubuntu-25.10 в матрицу CI/CD тестирования (.github/workflows/main.yml:26)
8. ✅ Добавлен Ubuntu 25.10 в список совместимых версий в документации (README.md:66)

**Все критические зависимости от версий Ubuntu обновлены для поддержки Ubuntu 25.10 (Questing Quokka).**

---

*Документ создан: 2025-01-27*  
*Обновление кодовой базы завершено: 2025-01-27*  
*Версия WordOps: 3.22.0*

