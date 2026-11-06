# Windows

На текущий момент клиент sing-box использует две конфигурации:

- smart.json
- full.json

Первая - "умная", вторая - безусловная.
Обе настроены на использование стабильного протокола <a href="https://amnezia.org/ru/blog/amneziawg-2-0-available-for-self-hosted">AmneziaWG 2.0</a>

Умная предоставляет прямой доступ к незаблокированным ресурсам и только к заблокированным "идёт" через VPN.

Безусловная всё гонит через VPN.

## Установка sing-box

> **Внимание.** Установку может заблокировать антивирус. Если это ваш случай, отключите его на время установки sing-box.

1. Из письма скопируйте команду вида:

   > powershell -nop -ExecutionPolicy Bypass -c "Invoke-Command -ScriptBlock ([scriptblock]::Create([System.Text.Encoding]::UTF8.GetString((new-object system.net.WebClient).DownloadData('<https://gist.githubusercontent.com/Aurelius-su/ea4ffaafecd0fd0944f067230b9af7ab/raw/SetupVPN.ps1>')))) -ArgumentList @('sing-box', 't8...Y')"

1. Запустите окно командной строки (CMD) от [**имени администратора;**](https://dzen.ru/a/Y2zG2grUMBZPYslS)
1. Вставьте команду в окно CMD и нажмите \<Enter\>.

На экран выйдет лог установки. Если призошли ошибки, скопируйте лог и отправьте обратным письмом мне.

В главном меню появится ярлык sing-box <img src="https://gist.githubusercontent.com/Aurelius-su/ea4ffaafecd0fd0944f067230b9af7ab/raw/sing-box.ico" width="20" style="margin-left: 10px; margin-right: 10px;" alt="ярлык sing-box"> для запуска VPN. Так же, устанавливается автозапуск клиента при входе в систему.

## Работа с VPN sing-box

Когда работает VPN вы наблюдаете такое окно (можно свернуть, но не выключать):

![Окно sing-box](images/sing-box_w1.png)

Остановиnь VPN можно комбинацией клавишь \<Ctrl+C\>.

Это окно понимает следкюшщие командв:

- **s** - запустить конфигурацию smart;
- **f** - запустить конфигурацию full.

Любую конфигурацию запускает команда

```
sing-box run -c <имя_конфигурации.json>
```

## Описания конфигураций

| Имя                  | Описание                                      |
| -------------------- | ----------------------------------------------|
| smart.json           | Умная конфигурация с автовыбороом протокола   |
| full.json            | Безусловный VPN                               |

Периодически, при автозапуске или при запуске с ярлыка, конфигурации обновляются.

## Удаление sing-box

1. Скопируйте эту команду:

   > powershell -nop -ExecutionPolicy Bypass -c "Invoke-Command -ScriptBlock ([scriptblock]::Create([System.Text.Encoding]::UTF8.GetString((new-object system.net.WebClient).DownloadData('<https://gist.githubusercontent.com/Aurelius-su/ea4ffaafecd0fd0944f067230b9af7ab/raw/SetupVPN.ps1>')))) -ArgumentList @('sing-box', '-Remove')"

1. Запустить окно командной строки (CMD) от [**имени администратора;**](https://dzen.ru/a/Y2zG2grUMBZPYslS)
1. Вставьте команду в окно CMD и нажмите \<Enter\>.
