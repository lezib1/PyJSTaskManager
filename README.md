# PyJS Task Manager (v0.1.0)

![Platform](https://shields.io)
![Version](https://shields.io)
![License](https://shields.io)

[English](#english) | [Русский](#русский)

---

## English

**PyJS Task Manager** is a desktop application for configuring, managing, and running Python and JavaScript scripts on Windows. It uses your system interpreters from `PATH` (no bundled environments) and lets you run scripts with CLI arguments, control execution timeouts, inspect live logs, and manage `pip` / `npm` packages.

### ✨ Key Features
* **Task Management:** Create tasks for `.py` and `.js` scripts with custom names (up to 100 chars), categories (up to 9 custom task types), custom output folders, and individual or global timeouts (1–120 min).
* **Execution & Live Logs:** Pass command-line arguments, stop running processes (including child processes), view real-time logs, copy output, or save logs as `log-YYYY-MM-DD.txt`.
* **Package Manager:** View globally installed `pip` and `npm` packages, install new ones, or force-upgrade existing packages in the background.
* **Search, Filters & Sorting:** Filter tasks by status (*Not run, Success, Warning, Failed, Running now*), script type (Python / JavaScript), or custom categories.
* **Backups & Workspace:** Export and import tasks, task types, and global settings in a single JSON file with automatic rollback backup (`tasks.json.bak`). Set a default environment folder for quick file dialogs.
* **Hotkeys:** `F5` to reload UI without interrupting active tasks; `Ctrl + Mouse Wheel` to zoom interface (`100%–140%`).

### 📋 System Requirements
* **OS:** Windows 10 / 11 (x64)
* **Python 3.x** added to `PATH` (for `.py` scripts and `pip`)
* **Node.js** added to `PATH` (for `.js` scripts and `npm`)

Verify your environment in `cmd.exe`:
```cmd
python --version
node --version
```

### 🚀 Installation & License Activation
1. **License Agreement:** Before installing or activating the software, please read the **[License Agreement](./LICENSE)**. By requesting a license key, activating, or using **PyJS Task Manager**, you confirm that you have read and accepted its terms.
2. Download the latest archive from the **[Releases](../../releases)** page and extract it to any folder (no installation required).
3. Run `PyJSTaskManager.exe`. All user data is stored in `%APPDATA%\pyjs-task-manager\`.
4. **Activation:**
   * On first launch, copy your **HWID** from the activation screen.
   * Send your HWID to the developer at **[lezib@mail.ru](mailto:lezib@mail.ru)** to receive a time-limited evaluation `license.key` file (terms for obtaining a permanent non-evaluation license are arranged individually with the author).
   * Click **"Select license file"** (*Выбрать файл лицензии*) and choose your `license.key`.
   * To update or renew a key later, go to **Settings → License → Update key**.

### ⚠️ Notes & Limitations
* **Antivirus:** The `v0.1.0` executable is not code-signed. If Windows Defender or your antivirus flags it, add `PyJSTaskManager.exe` to exclusions.
* **Security:** Only install trusted `pip` and `npm` packages, as package installation executes third-party setup scripts.

### 👤 Author & Support
* **Developer:** Aleksey Orlovskiy
* **Email:** [lezib@mail.ru](mailto:lezib@mail.ru) (include your **HWID** and app version `v0.1.0` when requesting an evaluation key, renewal, or permanent license).

---

## Русский

**PyJS Task Manager** — десктопное приложение для настройки, управления и запуска скриптов Python и JavaScript в Windows. Программа использует системные интерпретаторы из `PATH` (без встроенных окружений), позволяет запускать скрипты с аргументами, управлять таймаутами, просматривать логи в реальном времени и устанавливать пакеты `pip` / `npm`.

### ✨ Основные возможности
* **Управление задачами:** создание задач для `.py` и `.js` скриптов с названиями (до 100 символов), категориями (до 9 пользовательских типов), выбором папки результатов и индивидуальным или глобальным таймаутом (1–120 мин).
* **Запуск и логирование:** передача аргументов командной строки, принудительная остановка дерева процессов, просмотр лога в реальном времени, копирование и сохранение в `log-YYYY-MM-DD.txt`.
* **Менеджер пакетов:** просмотр установленных глобально пакетов `pip` и `npm`, установка и принудительное обновление пакетов в фоновом режиме.
* **Поиск, фильтры и сортировка:** фильтрация по статусам (*Не запускались, Успех, Предупреждение, Не выполнено, Работающие сейчас*), виду скрипта (Python / JavaScript) и типам задач.
* **Бэкапы и окружение:** экспорт и импорт задач, справочника типов и настроек в один JSON-файл с автоматическим созданием резервной копии (`tasks.json.bak`). Настройка общей рабочей папки для быстрого доступа к скриптам.
* **Горячие клавиши:** `F5` — перезагрузка интерфейса без прерывания запущенных задач; `Ctrl + колесо мыши` — масштабирование интерфейса (`100%–140%`).

### 📋 Системные требования
* **ОС:** Windows 10 / 11 (x64)
* **Python 3.x** в `PATH` — для `.py`-скриптов и пакетов `pip`
* **Node.js** в `PATH` — для `.js`-скриптов и пакетов `npm`

Проверка в командной строке (`cmd.exe`):
```cmd
python --version
node --version
```

### 🚀 Установка и активация лицензии
1. **Лицензионное соглашение:** перед установкой и активацией программы обязательно ознакомьтесь с **[Лицензионным соглашением](./LICENSE)**. Запрашивая лицензионный ключ, активируя или используя **PyJS Task Manager**, вы подтверждаете, что прочитали и принимаете его условия.
2. Скачайте архив со сборкой из раздела **[Releases](../../releases)** и распакуйте в любую папку (установка не требуется).
3. Запустите `PyJSTaskManager.exe`. Данные и настройки хранятся в `%APPDATA%\pyjs-task-manager\`.
4. **Активация:**
   * При первом запуске скопируйте ваш **HWID** на экране активации.
   * Отправьте HWID разработчику на почту **[lezib@mail.ru](mailto:lezib@mail.ru)**, чтобы получить тестовый файл `license.key` с ограничением по времени (условия получения постоянной нетестовой лицензии согласовываются с автором индивидуально).
   * Нажмите **«Выбрать файл лицензии»** и укажите полученный `license.key`.
   * Для обновления или продления ключа перейдите в **Настройки → Лицензия → Обновить ключ**.

### ⚠️ Примечания и ограничения
* **Антивирус:** исполняемый файл `v0.1.0` не подписан сертификатом. При блокировке добавьте `PyJSTaskManager.exe` в исключения антивируса.
* **Безопасность:** устанавливайте только проверенные пакеты `pip` и `npm`, так как при установке выполняется код пакета.

### 👤 Автор и поддержка
* **Разработчик:** Aleksey Orlovskiy
* **Почта для связи:** [lezib@mail.ru](mailto:lezib@mail.ru) (при обращении по вопросам тестовой или постоянной лицензии указывайте ваш **HWID** из раздела *Настройки → Лицензия* и версию `v0.1.0`).
