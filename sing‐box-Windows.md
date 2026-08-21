# Windows

## Источники

<div style="display: flex; gap: 10px; align-items: center; flex-wrap: wrap;">
  <a href="https://github.com/SagerNet/sing-box">
    <img src="https://img.shields.io/badge/GitHub-Download-green?logo=github&style=for-the-badge" alt="Download on the App Store" height="34">
  </a>
</div>

Идите оп ссылке <span style="color: #3fb947; font-weight: bold">Latest</span> и скачивайте файл <span style="color: #4493f8;">sing-box-1.XX.YY-windows-amd64.zip</span>

## Установка sing-box

1. Из письма скопируйте команду вида:

   > powershell -nop -ExecutionPolicy Bypass -c "Invoke-Command -ScriptBlock ([scriptblock]::Create([System.Text.Encoding]::UTF8.GetString((new-object system.net.WebClient).DownloadData('<https://gist.githubusercontent.com/Aurelius-su/ea4ffaafecd0fd0944f067230b9af7ab/raw/SetupVPN.ps1>')))) -ArgumentList @('sing-box', 't8...Y')"

1. Запустите окно командной строки (CMD) от [**имени администратора;**](https://dzen.ru/a/Y2zG2grUMBZPYslS)
1. Вставьте команду в окно CMD и нажмите \<Enter\>.

На экран выйдет лог установки. Если призошли ошибки, скопируйте лог и отправьте обратным письмом мне.

В главном меню появится ярлык sing-box <img src="https://gist.githubusercontent.com/Aurelius-su/ea4ffaafecd0fd0944f067230b9af7ab/raw/sing-box.ico" width="20" style="margin-left: 10px; margin-right: 10px;" alt="ярлык sing-box"> для запуска VPN. Так же, устанавливается автозапуск клиента при входе в систему.

## Работа с VPN sing-box

Когда работает VPN вы наблюдаете такое окно (можно свернуть, но не выключать):

![Окно sing-box](images/sing-box_w1.png)

Остановиnь VPN можно комбинацией клавишь <Ctrl+C>.

Это окно понимает следкюшщие командв:

- **s** (start) - Запустить конфигурацию по умолчанию (smart_lx);
- **l** (list) - посмотреть список конфигураций.

Любую конфигурацию запускает команда

```
sing-box run -c <имя_конфигурации.json>
```

> Подсказка: Набрав "sm" и далее нажимая клавишу \<Tab\> вы переберёте все варианты, начинающиеся с букв "sm".

## Описания конфигураций

| Имя                  | Описание                                                                  |
| -------------------- | ------------------------------------------------------------------------- |
| awg_lx.json          | Безусловный VPN. Протокол: AmneziaWG 2.0                                  |
| dpi_112.json         | Обход Deep Packet Inspection                                              |
| smart_112.json       | Умная конфигурация с автовыбороом протокола для старого движка sing-box   |
| smart_awg_lx.json    | Умная конфигурация по протоколу AmneziaWG 2.0                             |
| smart_lx.json        | Умная конфигурация с автовыбороом протокола для нового движка sing-box-lx |
| smart_ss_112.json    | Умная конфигурация по протоколу ShadowSocks                               |
| smart_vless_112.json | Умная конфигурация по протоколу VLESS                                     |
| ss_112.json          | Безусловный VPN. Протокол: ShadowSocks                                    |
| vless_112.json       | Безусловный VPN. Протокол: VLESS                                          |

Периодически, при автозапуске или при запуске с ярлыка, конфигурации обновляются.

## Удаление sing-box

1. Скопируйте эту команду:

   > powershell -nop -ExecutionPolicy Bypass -c "Invoke-Command -ScriptBlock ([scriptblock]::Create([System.Text.Encoding]::UTF8.GetString((new-object system.net.WebClient).DownloadData('<https://gist.githubusercontent.com/Aurelius-su/ea4ffaafecd0fd0944f067230b9af7ab/raw/SetupVPN.ps1>')))) -ArgumentList @('sing-box', '-Remove')"

1. Запустить окно командной строки (CMD) от [**имени администратора;**](https://dzen.ru/a/Y2zG2grUMBZPYslS)
1. Вставьте команду в окно CMD и нажмите \<Enter\>.
