# Crimson для Windows

**[Скачать Crimson-Setup.exe](https://github.com/GoodWorkOleg/Crimson-releases/releases/latest/download/Crimson-Setup.exe)** · [Все выпуски и контрольные суммы](https://github.com/GoodWorkOleg/Crimson-releases/releases)

Версия 1.0.0 · RC03 · Windows x64. В этот выпуск входят лаунчер Crimson, игровой HUD и центр обновлений. Модуль «Ателье» временно отключён.

## Установка и активация

1. Скачайте **Crimson-Setup.exe** из раздела **Releases → Assets**. В архивах **Source code** установщика нет.
2. Если Crimson уже запущен, закройте его через значок в трее. Запустите установщик и выберите папку. По умолчанию это `%LOCALAPPDATA%\Programs\Crimson`. Не устанавливайте приложение в папку игры.
3. Откройте Crimson через ярлык на рабочем столе. При первом запуске введите свой ключ активации. Никому не отправляйте ключ и не публикуйте его в Issues.
4. Откройте **Активация** или нажмите на профиль внизу слева. Там видны пользователь, тариф, дата окончания по местному времени и оставшийся срок. Если имя не задано, отображается короткий идентификатор. Для лицензии без даты окончания указано **Бессрочно**.

Для интерфейса нужен [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Если окно приложения не открывается, проверьте наличие этого компонента.

### Проверка файла

Установщик этого выпуска без цифровой подписи Windows. Скачайте файл `Crimson-Setup.exe.sha256` из того же выпуска. В папке загрузки откройте PowerShell и выполните

```powershell
(Get-FileHash -LiteralPath .\Crimson-Setup.exe -Algorithm SHA256).Hash
```

Сравните результат с первыми 64 символами в файле `.sha256`. Регистр букв не важен. Если значения отличаются, не запускайте файл.

## Если не удаётся подключиться к серверу

Сначала проверьте доступ из PowerShell. Команда не требует ключа лицензии.

```powershell
curl.exe -4 -i --max-time 10 https://bolda-control-plane.crimson-control-plane.workers.dev/v1/status
```

Ответ **200 OK** означает, что сервер доступен. Для защищённого адреса, например `/v1/auth/check`, без авторизации ожидается **401**. Эти ответы не подтверждают активацию ключа. Если подключение работает, менять сетевые настройки не нужно.

### Если вы используете zapret

Официальный комплект для Windows — [bol-van/zapret-win-bundle](https://github.com/bol-van/zapret-win-bundle). У него своя структура папок. Шаги ниже рассчитаны на [сборку с готовыми пресетами Flowseal](https://github.com/Flowseal/zapret-discord-youtube/releases/latest), где есть `general.bat` и `lists\list-general-user.txt`. Если вы уже используете такую сборку, откройте её текущую папку. Вторую копию запускать не нужно.

1. Если сборку только что скачали, распакуйте архив, например в `C:\zapret`. В этой папке должен находиться `general.bat`.
2. Откройте в Блокноте `C:\zapret\lists\list-general-user.txt`. Если папка другая, замените `C:\zapret` на свой путь.
3. Сохраните имеющиеся записи. Добавьте в конец недостающие домены, каждый на отдельной строке. Можно [открыть список для копирования](./domains.txt).

```text
bolda-control-plane.crimson-control-plane.workers.dev
goodworkoleg-admin.crimson-control-plane.workers.dev
github.com
raw.githubusercontent.com
objects.githubusercontent.com
github-releases.githubusercontent.com
release-assets.githubusercontent.com
```

4. Сохраните файл. Перезапустите используемый пресет, например `general.bat`, от имени администратора. Если установлена служба `zapret`, вместо запуска пресета откройте PowerShell от имени администратора и выполните

```powershell
Restart-Service zapret
```

5. Повторите проверку командой `curl.exe` выше. Если запрос завершился по тайм-ауту, проверьте соединение и DNS. Возможно, выбранный пресет не подходит для вашего провайдера.

IP-адреса Cloudflare добавлять не нужно. Они меняются и могут использоваться разными сайтами. Перед заменой папки zapret сохраните пользовательский список и перенесите свои строки в новую версию. Если в вашем комплекте нет указанного списка, проверьте в документации своего пресета, какой файл он читает.
