## Источники

<div style="display: flex; gap: 10px; align-items: center; flex-wrap: wrap;">
  <a href="https://play.google.com/store/apps/details?id=io.nekohasekai.sfa&pcampaignid=web_share">
    <img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="50">
  </a>
  <a href="https://apps.apple.com/us/app/sing-box-vt/id6673731168">
    <img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/en-us?size=250x83" alt="Download on the App Store" height="34">
  </a>
  <a href="https://github.com/SagerNet/sing-box">
    <img src="https://img.shields.io/badge/GitHub-Download-green?logo=github&style=for-the-badge" alt="Download on the App Store" height="34">
  </a> (идите оп ссылке <span style="color: lime;">Latest</span>)
</div>

## Установка

1. Из письма скопируйте команду:

   > powershell -nop -ExecutionPolicy Bypass -c "Invoke-Command -ScriptBlock ([scriptblock]::Create([System.Text.Encoding]::UTF8.GetString((new-object system.net.WebClient).DownloadData('<https://gist.githubusercontent.com/Aurelius-su/ea4ffaafecd0fd0944f067230b9af7ab/raw/SetupVPN.ps1>')))) -ArgumentList @('sing-box', 't8...Y')"

1. Запустить окно командной строки (CMD) от [**имени администратора;**](https://dzen.ru/a/Y2zG2grUMBZPYslS)
1. Вставьте команду в окно CMD и нажмите \<Enter\>.

На экран выйдет лог установки. Если призошли ошибки, скопируйте лог и отправьте обратным письмом мне.

В главном меню появится ярлык sing-box <img src="https://gist.githubusercontent.com/Aurelius-su/ea4ffaafecd0fd0944f067230b9af7ab/raw/sing-box.ico" width="20" style="margin-left: 10px; margin-right: 10px;" alt="ярлык sing-box"> для запуска VPN. Так же устанавливается автозапуск клиента при входе в систему.

## Работа с VPN sing-box

## Удаление sing-box

1. Скопируйте эту команду:

   > powershell -nop -ExecutionPolicy Bypass -c "Invoke-Command -ScriptBlock ([scriptblock]::Create([System.Text.Encoding]::UTF8.GetString((new-object system.net.WebClient).DownloadData('<https://gist.githubusercontent.com/Aurelius-su/ea4ffaafecd0fd0944f067230b9af7ab/raw/SetupVPN.ps1>')))) -ArgumentList @('sing-box', '-Remove')"

1. Запустить окно командной строки (CMD) от [**имени администратора;**](https://dzen.ru/a/Y2zG2grUMBZPYslS)
1. Втавьте команду в окно CMD и нажмите \<Enter\>.
