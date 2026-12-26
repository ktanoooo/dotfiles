# Chocolatey から winget への移行

Chocolatey で構築済みの Windows マシンを winget 管理へ切り替える手順。
新規マシンは `windows/bootstrap.ps1` が最初から winget で入れるので、この作業は不要。

アプリの入れ直しは基本的に要らない。Chocolatey のパッケージの多くは公式
インストーラーを実行しているだけなので、winget からも同じアプリとして認識される。

以下は全て**管理者 PowerShell** で実行する。

## 対応表

| Chocolatey | winget |
|---|---|
| `docker-desktop` | `Docker.DockerDesktop` |
| `vscode` | `Microsoft.VisualStudioCode` |
| `dropbox` | `Dropbox.Dropbox` |
| `postman` | `Postman.Postman` |
| `keepassxc` | `KeePassXCTeam.KeePassXC` |
| `powertoys` | `Microsoft.PowerToys` |
| `adobereader` | `Adobe.Acrobat.Reader.64-bit` |
| `mysql.workbench` | `Oracle.MySQLWorkbench` |
| `notion` | `Notion.Notion` |
| `claude` | `Anthropic.Claude` |
| `googlechrome` | `Google.Chrome` |
| `brave` | `Brave.Brave` |
| `zoom` | `Zoom.Zoom` |
| `slack` | `SlackTechnologies.Slack` |
| `discord` | `Discord.Discord` |
| `cascadiacode` | なし |

`cascadiacode` は winget にパッケージが無く、どの設定からも参照されていない
（Windows Terminal は `Hack Nerd Font` を使う）ため、一覧から外した。

## 1. winget がアプリを認識しているか確認する

```powershell
$ids = (curl "https://raw.githubusercontent.com/ktanoooo/dotfiles/main/packages/Wingetfile" -UseBasicParsing).Content -split '\s+' | Where-Object { $_ }
foreach ($id in $ids) {
    winget list --id $id --exact --source winget | Out-Null
    if ($LASTEXITCODE -eq 0) { "OK       $id" } else { "MISSING  $id" }
}
```

- `OK`: winget が認識済み。何もしなくてよい。
- `MISSING`: winget から見えていない。手順 2 で入れ直す。

## 2. MISSING のものだけ入れ直す

`MISSING` と出たものごとに、対応表の左の名前で消し、右の ID で入れる。

```powershell
choco uninstall <Chocolatey 名> -y
winget install --id <winget ID> --exact --source winget
```

そのマシンにもともと入れていないアプリなら、`winget install` だけでよい。

## 3. Chocolatey の管理記録を消す

アプリ本体は残したまま、Chocolatey の記録だけを消す。`-n` と
`--skip-autouninstaller` がアンインストーラーの実行を止める。

```powershell
choco uninstall docker-desktop vscode dropbox postman keepassxc powertoys adobereader mysql.workbench notion claude googlechrome brave zoom slack discord cascadiacode -n --skip-autouninstaller -y
```

手順 2 で消したものは「入っていない」と出るが、無視してよい。

## 4. Chocolatey 本体を消す

まず、残っているのが Chocolatey 自身だけであることを確かめる。

```powershell
choco list
```

`chocolatey` 以外が残っていたら、それは `Chocolateyfile` に載せずに手で入れた
ものである。次のコマンドは `C:\ProgramData\chocolatey` に展開されたツールごと
消すので、必要なら先に winget などで入れ直す。

```powershell
Remove-Item -Recurse -Force $env:ChocolateyInstall
[Environment]::SetEnvironmentVariable('ChocolateyInstall', $null, 'Machine')
[Environment]::SetEnvironmentVariable('ChocolateyInstall', $null, 'User')
[Environment]::SetEnvironmentVariable('ChocolateyLastPathUpdate', $null, 'User')
```

`PATH` に残る `C:\ProgramData\chocolatey\bin` は害が無い。消すなら
「システム環境変数の編集」から手で外す。

## 5. 以後の更新

```powershell
winget upgrade --all
```
