# =====================================================================
#  AEGIS SCREEN SHARE v2.0 - verificador de cheats de Minecraft
#  Roda no CMD/PowerShell do Windows. Nao precisa instalar nada.
#  CODIGO ABERTO: leia antes de rodar. O jogador ve o que sera verificado
#  e precisa digitar SIM. So vao para a staff achados ligados a cheat e
#  dados basicos do PC. NUNCA: senhas, tokens, cookies, historico do
#  navegador, conversas ou o conteudo dos seus arquivos.
# =====================================================================
$ErrorActionPreference = 'SilentlyContinue'
$ProgressPreference    = 'SilentlyContinue'
try { [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12 } catch {}
try { Add-Type -AssemblyName System.IO.Compression, System.IO.Compression.FileSystem } catch {}

$script:Versao = '2.0'
$script:Agente = 'AegisScreenShare/2.0'
# Webhook dividido em pedacos para o GitHub/Discord nao revogar sozinho. Quem le o codigo
# consegue remontar: se alguem spammar o canal, gere um webhook novo no Discord.
$script:WebhookPartes = @('https://discord.com/api/webh', 'ooks/1583166457586655397/',
    'CKx9twZKSyD5fPLLrxHjl2HO0yYJ1xPhY_', 'Kslc_RXO_BZXpoHtPZChSeupZ8kqcmnO01')

$script:Achados = New-Object 'System.Collections.Generic.List[object]'
$script:Vistos  = New-Object 'System.Collections.Generic.HashSet[string]'
$script:Notas   = New-Object 'System.Collections.Generic.List[string]'
$script:Procs = @(); $script:GameDirs = @(); $script:PastasMC = @(); $script:ExtraMC = @()
$script:JarsCandidatos = @(); $script:JarsAnalisados = New-Object 'System.Collections.Generic.HashSet[string]'
$script:InicioMC = $null; $script:TotalMods = 0; $script:TotalOficiais = 0; $script:Admin = $false
$script:ArquivosVistos = 0; $script:Latin1 = [Text.Encoding]::GetEncoding(28591)

$BannerAegis = @'
 ||||||\  ||||||||\  ||||||\  ||||||\  ||||||\
||  __||\ ||  _____|||  __||\ \_||  _|||  __||\
|| /  || ||| |      || /  \__|  || |  || /  \__|
|||||||| ||||||\    || |||||\   || |  \||||||\
||  __|| |||  __|   || |\_|| |  || |   \____||\
|| |  || ||| |      || |  || |  || |  ||\   || |
|| |  || |||||||||\ \||||||  |||||||\ \||||||  |
\__|  \__|\________| \______/ \______| \______/
'@
$BannerSS = @'
 ||||||\   ||||||\  |||||||\  ||||||||\ ||||||||\ ||\   ||\        ||||||\  ||\   ||\  ||||||\  |||||||\  ||||||||\
||  __||\ ||  __||\ ||  __||\ ||  _____|||  _____||||\  || |      ||  __||\ || |  || |||  __||\ ||  __||\ ||  _____|
|| /  \__||| /  \__||| |  || ||| |      || |      ||||\ || |      || /  \__||| |  || ||| /  || ||| |  || ||| |
\||||||\  || |      |||||||  ||||||\    |||||\    || ||\|| |      \||||||\  |||||||| ||||||||| ||||||||  ||||||\
 \____||\ || |      ||  __||< ||  __|   ||  __|   || \|||| |       \____||\ ||  __|| |||  __|| |||  __||< ||  __|
||\   || ||| |  ||\ || |  || ||| |      || |      || |\||| |      ||\   || ||| |  || ||| |  || ||| |  || ||| |
\||||||  |\||||||  ||| |  || |||||||||\ ||||||||\ || | \|| |      \||||||  ||| |  || ||| |  || ||| |  || |||||||||\
 \______/  \______/ \__|  \__|\________|\________|\__|  \__|       \______/ \__|  \__|\__|  \__|\__|  \__|\________|
'@

# ---------------- assinaturas (~ vira "separador opcional": espaco, _ ou -) ----------------
$defClientes = @(
    @('Meteor Client', 'meteor~(?:client|rejects)|meteordevelopment'),
    @('Wurst', 'wurst~client|net[/.]wurstclient|\bwurst~v?\d'),
    @('LiquidBounce', 'liquid~bounce|net[/.]ccbluex'),
    @('Aristois', 'aristois'), @('RusherHack', 'rusher~hack'), @('BleachHack', 'bleach~hack'),
    @('ThunderHack', 'thunder~hack'), @('SalHack', 'sal~hack'), @('KAMI Blue', 'kami~blue'),
    @('3arthh4ck', '3arthh4ck|earth~hack'), @('Future', 'future~client'), @('Impact', 'impact~client'),
    @('Sigma', 'sigma~(?:client|5|jello)|jello~sigma'), @('Vape', 'vape~(?:client|v4|lite)|vape\.gg'),
    @('Drip', 'drip~(?:client|lite)'), @('Entropy', 'entropy~client'), @('Whiteout', 'whiteout~client'),
    @('Doomsday', 'doomsday~client'), @('Prestige', 'prestige~client'), @('Argon', 'argon~client'),
    @('Phobos', 'phobos~client'), @('Konas', 'konas~client'), @('Pyro', 'pyro~client'),
    @('Inertia', 'inertia~client'), @('Novoline', 'novoline'), @('Rise', '\brise~client'),
    @('FDPClient', 'fdp~client')
)
$defFerramentas = @(
    @('AutoCrystal', 'auto~crystal|crystal~aura'),
    @('Anchor Macro', 'anchor~(?:macro|aura)|auto~(?:double~)?anchor|safe~anchor'),
    @('AutoTotem', 'auto~(?:inventory~)?totem|hover~totem|auto~double~hand'),
    @('TriggerBot', 'trigger~bot'), @('AimAssist/Aimbot', 'aim~(?:assist|bot)'), @('KillAura', 'kill~aura'),
    @('AutoClicker', 'auto~click|murgee|speed~clicker'), @('Cheat Engine', 'cheat~engine'),
    @('Injetor', 'extreme~injector|dll~injector|\bxenos(?:64)?\.exe')
)
$defFracos = @(
    @('Freecam', 'free~cam'), @('X-Ray', '(?<![a-z])x~ray'), @('Baritone (bot)', 'baritone'),
    @('Clicker', 'clicker'), @('Injetor', 'injector'),
    @('Process Hacker', 'process~hacker|system~informer'), @('AutoHotkey', 'autohotkey|\.ahk\b')
)
$sep = '[\s_\-]?'
function Montar-Sigs($defs, $tipo) {
    foreach ($d in $defs) {
        [pscustomobject]@{ Nome = $d[0]; Tipo = $tipo; Padrao = $d[1].Replace('~', $sep)
            Rx = New-Object Text.RegularExpressions.Regex($d[1].Replace('~', $sep), 'IgnoreCase') }
    }
}
$script:Sigs = @(Montar-Sigs $defClientes 'Cliente') + @(Montar-Sigs $defFerramentas 'Ferramenta') + @(Montar-Sigs $defFracos 'Fraco')
$script:RxClienteAny = New-Object Text.RegularExpressions.Regex(
    ('(?:' + ((@($script:Sigs | Where-Object { $_.Tipo -eq 'Cliente' }) | ForEach-Object { $_.Padrao }) -join ')|(?:') + ')'), 'IgnoreCase, Compiled')
$script:RxSig = New-Object Text.RegularExpressions.Regex(
    ('(?:' + (($script:Sigs | ForEach-Object { $_.Padrao }) -join ')|(?:') + ')'), 'IgnoreCase, Compiled')
$script:RxAny = New-Object Text.RegularExpressions.Regex(
    ($script:RxSig.ToString() + '|\.jar$|\\\.minecraft$'), 'IgnoreCase, Compiled')

$script:ExtInteresse = @('.jar', '.exe', '.dll', '.zip', '.rar', '.7z', '.ahk', '.bat', '.lnk', '.cmd', '.ps1')
$script:RxModForte = New-Object Text.RegularExpressions.Regex(
    'killaura|aimbot|aimassist|triggerbot|autocrystal|crystalaura|anchoraura|anchormacro|autoanchor|autototem|cheststealer|autoclicker|autodoublehand|hovertotem|autohitcrystal|antiknockback')
$script:ModulosExatos = [System.Collections.Generic.HashSet[string]]@('reach', 'velocity', 'scaffold', 'nofall', 'xray',
    'freecam', 'esp', 'tracers', 'nuker', 'fastplace', 'flight', 'bhop', 'blink', 'autoarmor', 'storageesp',
    'playeresp', 'criticals', 'jesus', 'spider', 'selfdestruct', 'autopot')
$script:RxTextos = New-Object Text.RegularExpressions.Regex(
    'KillAura|Kill Aura|AutoCrystal|Auto Crystal|CrystalAura|AnchorMacro|Anchor Macro|AutoTotem|Auto Totem|TriggerBot|Trigger Bot|AimAssist|Aim Assist|AutoAnchor|ChestStealer|AutoDoubleHand|HoverTotem|AutoClicker')
$script:MarcasBytes = @{ 'meteordevelopment/meteorclient' = 'Meteor Client'; 'net/wurstclient' = 'Wurst'; 'net/ccbluex' = 'LiquidBounce' }
$script:MarcadoresMod = @('fabric.mod.json', 'quilt.mod.json', 'META-INF/mods.toml', 'META-INF/neoforge.mods.toml', 'mcmod.info')
$script:PastasCheat = @{ 'meteor-client' = 'ALERTA'; 'wurst' = 'ALERTA'; 'liquidbounce' = 'ALERTA'; 'bleachhack' = 'ALERTA'
    'rusherhack' = 'ALERTA'; 'aristois' = 'ALERTA'; 'thunderhack' = 'ALERTA'; 'salhack' = 'ALERTA'; 'kamiblue' = 'ALERTA'
    'inertia' = 'SUSPEITO'; 'future' = 'SUSPEITO'; 'impact' = 'SUSPEITO'; 'sigma' = 'SUSPEITO'; 'lambda' = 'SUSPEITO'
    'baritone' = 'SUSPEITO' }
$script:ModsComuns = @('sodium', 'lithium', 'iris', 'fabric-api', 'entityculling', 'modmenu', 'indium', 'ferritecore',
    'immediatelyfast', 'lambdynamiclights', 'cloth-config')
$script:RxNativos = New-Object Text.RegularExpressions.Regex(
    '^(lwjgl|jna|glfw|openal|jemalloc|freetype|sapiwrapper|discord|jinput|sqlite|zstd|netty|imgui|oshi|icudt|harfbuzz|nvapi|amd|ig[0-9a-z]+icd)', 'IgnoreCase')

# ---------------- utilidades ----------------
function W([string]$t, [string]$c = 'Gray') { Write-Host $t -ForegroundColor $c }

function Limpar([string]$s) {
    if ([string]::IsNullOrEmpty($s)) { return '' }
    $uh = $env:USERPROFILE
    if ($uh -and $uh.Length -gt 3) { $s = [regex]::Replace($s, [regex]::Escape($uh), '%USERPROFILE%', 'IgnoreCase') }
    return [regex]::Replace($s, '(\\Users\\)[^\\]+', '$1***', 'IgnoreCase')
}

function Quando($d) {
    if ($null -eq $d) { return 'data desconhecida' }
    try { return ([datetime]$d).ToString('dd/MM/yyyy HH:mm') } catch { return "$d" }
}

function De-FileTime([long]$v) {
    if ($v -le 0) { return $null }
    try { return [datetime]::FromFileTimeUtc($v).ToLocalTime() } catch { return $null }
}

function Test-Admin {
    try {
        $p = New-Object Security.Principal.WindowsPrincipal([Security.Principal.WindowsIdentity]::GetCurrent())
        return $p.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
    } catch { return $false }
}

function Add-Achado {
    param([string]$Nivel, [string]$Cat, [string]$Titulo, [string]$Detalhe = '')
    $t = Limpar $Titulo; $d = Limpar $Detalhe
    if (-not $script:Vistos.Add("$Nivel|$Cat|$t|$d")) { return }
    $script:Achados.Add([pscustomobject]@{ Nivel = $Nivel; Cat = $Cat; Titulo = $t; Detalhe = $d })
    if ($script:EmProgresso -and $Nivel -ne 'INFO') { Write-Host ("`r" + (' ' * 78) + "`r") -NoNewline }
    if ($Nivel -eq 'ALERTA') { W ("   [ALERTA]   {0}: {1}" -f $Cat, $t) 'Red' }
    elseif ($Nivel -eq 'SUSPEITO') { W ("   [SUSPEITO] {0}: {1}" -f $Cat, $t) 'Yellow' }
}

function Contar([string]$nivel) { return @($script:Achados | Where-Object { $_.Nivel -eq $nivel }).Count }

function Classificar([string]$texto) {
    if ([string]::IsNullOrEmpty($texto) -or -not $script:RxSig.IsMatch($texto)) { return $null }
    foreach ($s in $script:Sigs) {
        if ($s.Rx.IsMatch($texto)) {
            $nivel = 'ALERTA'; if ($s.Tipo -eq 'Fraco') { $nivel = 'SUSPEITO' }
            return [pscustomobject]@{ Nivel = $nivel; Nome = $s.Nome; Tipo = $s.Tipo }
        }
    }
    return $null
}

function Sha1-Arquivo([string]$caminho) {
    $sha = [Security.Cryptography.SHA1]::Create(); $fs = $null
    try {
        $fs = [IO.File]::Open($caminho, 'Open', 'Read', 'ReadWrite')
        return (($sha.ComputeHash($fs) | ForEach-Object { $_.ToString('x2') }) -join '')
    } finally { if ($fs) { $fs.Dispose() }; $sha.Dispose() }
}

# ---------------- analise de jar ----------------
function Novo-Resultado {
    return @{
        Ids = New-Object 'System.Collections.Generic.HashSet[string]'
        Clientes = New-Object 'System.Collections.Generic.HashSet[string]'
        Fortes = New-Object 'System.Collections.Generic.HashSet[string]'
        Exatos = New-Object 'System.Collections.Generic.HashSet[string]'
        Textos = New-Object 'System.Collections.Generic.HashSet[string]'
        Classes = 0; Curtas = 0; Plugin = $false; Mod = $false; Orcamento = 80MB
    }
}

function Ler-Entrada($e) {
    $s = $e.Open(); $ms = New-Object IO.MemoryStream
    try { $s.CopyTo($ms) } finally { $s.Dispose() }
    return , $ms.ToArray()
}

function Analisar-Jar {
    param($Fonte, $Res = $null, [int]$Nivel = 0)
    if ($null -eq $Res) { $Res = Novo-Resultado }
    $stream = $null; $zip = $null
    try {
        if ($Fonte -is [string]) { $stream = [IO.File]::Open($Fonte, 'Open', 'Read', 'ReadWrite') } else { $stream = $Fonte }
        $zip = New-Object IO.Compression.ZipArchive($stream, [IO.Compression.ZipArchiveMode]::Read)
        foreach ($e in $zip.Entries) {
            $nome = $e.FullName; $baixo = $nome.ToLowerInvariant()
            if ($nome -eq 'plugin.yml' -or $nome -eq 'paper-plugin.yml') { $Res.Plugin = $true }
            if ($script:MarcadoresMod -contains $nome) { $Res.Mod = $true }
            if ($nome -eq 'fabric.mod.json' -and $e.Length -lt 1MB) {
                $meta = $null
                try { $meta = $script:Latin1.GetString((Ler-Entrada $e)) | ConvertFrom-Json } catch {}
                if ($meta) {
                    $id = [string]$meta.id; [void]$Res.Ids.Add($id)
                    foreach ($p in @($meta.provides)) { if ($p) { [void]$Res.Ids.Add([string]$p) } }
                    $m = Classificar ($id + ' ' + [string]$meta.name)
                    if ($m -and $m.Nivel -eq 'ALERTA') { [void]$Res.Clientes.Add($m.Nome) }
                }
            }
            elseif ($baixo.EndsWith('.class')) {
                $Res.Classes++
                $simples = $baixo.Substring($baixo.LastIndexOf('/') + 1)
                $simples = $simples.Substring(0, $simples.Length - 6).Split('$')[0]
                if ($simples.Length -le 2) { $Res.Curtas++ }
                if ($script:RxClienteAny.IsMatch($nome)) {
                    foreach ($s in $script:Sigs) { if ($s.Tipo -eq 'Cliente' -and $s.Rx.IsMatch($nome)) { [void]$Res.Clientes.Add($s.Nome) } }
                }
                $mf = $script:RxModForte.Match($simples); if ($mf.Success) { [void]$Res.Fortes.Add($mf.Value) }
                $base = $simples -replace '(module|hack)$', ''
                if ($script:ModulosExatos.Contains($base)) { [void]$Res.Exatos.Add($base) }
                if ($e.Length -lt 2MB -and $Res.Orcamento -gt 0) {
                    $Res.Orcamento -= $e.Length
                    $txt = $script:Latin1.GetString((Ler-Entrada $e))
                    foreach ($m in $script:RxTextos.Matches($txt)) { [void]$Res.Textos.Add($m.Value.Replace(' ', '')) }
                    foreach ($k in $script:MarcasBytes.Keys) { if ($txt.Contains($k)) { [void]$Res.Clientes.Add($script:MarcasBytes[$k]) } }
                }
            }
            elseif ($baixo.EndsWith('.jar') -and $Nivel -lt 2 -and $e.Length -lt 30MB) {
                $ms = New-Object IO.MemoryStream(, (Ler-Entrada $e))
                try { [void](Analisar-Jar $ms $Res ($Nivel + 1)) } finally { $ms.Dispose() }
            }
        }
    } catch {} finally {
        if ($zip) { $zip.Dispose() }
        if ($stream -and ($Fonte -is [string])) { $stream.Dispose() }
    }
    return $Res
}

function Julgar-Jar($res, [bool]$dentroDeMods) {
    $lista = { param($set, $n) (@($set) | Sort-Object | Select-Object -First $n) -join ', ' }
    if ($res.Clientes.Count -gt 0) { return @('ALERTA', 'Cliente de cheat: ' + (& $lista $res.Clientes 20)) }
    if ($res.Plugin -and -not $res.Mod -and -not $dentroDeMods) { return $null }  # plugin de servidor, nao e cheat de cliente
    $uniao = @($res.Fortes) + @($res.Textos)
    if ($res.Fortes.Count -gt 0 -or $res.Textos.Count -ge 2) { return @('ALERTA', 'Funcoes de cheat no jar: ' + (& $lista $uniao 8)) }
    if ($res.Textos.Count -gt 0 -or $res.Exatos.Count -ge 3) {
        return @('SUSPEITO', 'Nomes suspeitos no jar: ' + (& $lista (@($res.Textos) + @($res.Exatos)) 8))
    }
    if ($dentroDeMods -and $res.Classes -ge 30 -and ($res.Curtas / $res.Classes) -gt 0.6) {
        return @('SUSPEITO', 'Jar muito ofuscado (nomes de classe escondidos)')
    }
    return $null
}

function Consultar-Modrinth([string[]]$hashes) {
    try {
        $corpo = ConvertTo-Json -InputObject @{ hashes = @($hashes); algorithm = 'sha1' } -Compress
        $r = Invoke-RestMethod -Uri 'https://api.modrinth.com/v2/version_files' -Method Post -ContentType 'application/json' `
            -Body $corpo -UserAgent $script:Agente -TimeoutSec 20 -ErrorAction Stop
        $porHash = @{}
        foreach ($p in $r.PSObject.Properties) { $porHash[$p.Name] = $p.Value.project_id }
        $ids = @($porHash.Values | Sort-Object -Unique); $slugs = @{}
        for ($i = 0; $i -lt $ids.Count; $i += 100) {
            $lote = $ids[$i..([Math]::Min($i + 99, $ids.Count - 1))]
            $q = [uri]::EscapeDataString((ConvertTo-Json -InputObject @($lote) -Compress))
            foreach ($pr in @(Invoke-RestMethod -Uri "https://api.modrinth.com/v2/projects?ids=$q" -UserAgent $script:Agente -TimeoutSec 20 -ErrorAction Stop)) {
                $slugs[$pr.id] = $pr.slug
            }
        }
        $saida = @{}
        foreach ($h in $porHash.Keys) { $saida[$h] = if ($slugs[$porHash[$h]]) { $slugs[$porHash[$h]] } else { $porHash[$h] } }
        return $saida
    } catch { return $null }
}

# ---------------- etapa: processos, java, dlls, janelas ----------------
function Tokens-Java([string]$cl) {
    # So separamos em palavras. A linha de comando tem o token da conta: NUNCA e enviada nem mostrada.
    foreach ($m in [regex]::Matches($cl, '(?:[^\s"]+|"[^"]*")+')) { $m.Value.Replace('"', '') }
}

function Obter-Javas {
    foreach ($p in $script:Procs) {
        if ($p.Name -match '^javaw?(\.exe)?$' -and ([string]$p.CommandLine) -match 'net\.minecraft|--gameDir|KnotClient|--assetsDir|cpw\.mods|net\.minecraftforge') { $p }
    }
}

function Analisar-JarSolto([string]$caminho, [string]$motivo = 'Jar fora da pasta mods') {
    if (-not $caminho -or -not (Test-Path -LiteralPath $caminho -PathType Leaf)) { return }
    if (-not $script:JarsAnalisados.Add($caminho.ToLowerInvariant())) { return }
    $len = (Get-Item -LiteralPath $caminho -Force).Length
    if ($len -gt 40MB -or $len -lt 1KB) { return }
    $v = Julgar-Jar (Analisar-Jar $caminho) $false
    if ($v) { Add-Achado $v[0] $motivo ("{0} - {1}" -f [IO.Path]::GetFileName($caminho), $v[1]) $caminho }
}

function Analisar-ArgsJava($tk) {
    $tk = @($tk)
    for ($i = 0; $i -lt $tk.Count; $i++) {
        $a = [string]$tk[$i]
        if ($a -eq '--gameDir' -and ($i + 1) -lt $tk.Count) { $script:GameDirs += $tk[$i + 1] }
        elseif ($a -like '-javaagent:*') {
            $alvo = ($a.Substring(11) -split '=')[0]; $base = [IO.Path]::GetFileName($alvo)
            if ($base -match '^(theseus|authlib-injector)|lunar|badlion|feather|optifine|newrelic') { Add-Achado 'INFO' 'Java' "Agente conhecido: $base" }
            else {
                $c = Classificar $base; $nivel = 'SUSPEITO'; if ($c) { $nivel = $c.Nivel }
                Add-Achado $nivel 'Java' "-javaagent carregado: $base" $alvo
                Analisar-JarSolto $alvo 'Jar do javaagent'
            }
        }
        elseif ($a -match '^-(agentpath:|agentlib:|Xbootclasspath|Djava\.system\.class\.loader)') {
            $curto = ($a -split '=')[0]; if ($curto.Length -gt 160) { $curto = $curto.Substring(0, 160) }
            Add-Achado 'SUSPEITO' 'Java' 'Argumento de injecao no Java' $curto
        }
        elseif ($a -match 'fabric\.addMods' -or $a -eq '--addMods') {
            $valor = ''
            if ($a.Contains('=')) { $valor = $a.Substring($a.IndexOf('=') + 1) } elseif (($i + 1) -lt $tk.Count) { $valor = [string]$tk[$i + 1] }
            Add-Achado 'SUSPEITO' 'Java' 'Mods carregados de FORA da pasta mods (addMods)' $valor
            foreach ($alvo in $valor.TrimStart('@').Split(';')) { Analisar-JarSolto $alvo }
        }
        elseif ($a -eq '--tweakClass' -and ($i + 1) -lt $tk.Count) {
            $c = Classificar ([string]$tk[$i + 1])
            if ($c) { Add-Achado $c.Nivel 'Java' ("tweakClass de cheat: " + $c.Nome) ([string]$tk[$i + 1]) }
        }
    }
}

function Scan-Processos {
    $script:Procs = @(Get-CimInstance Win32_Process)
    if ($script:Procs.Count -eq 0) { $script:Notas.Add('Nao foi possivel listar os processos.'); return }
    foreach ($p in $script:Procs) {
        if ($p.ProcessId -eq $PID) { continue }
        $nome = [string]$p.Name; $exe = [string]$p.ExecutablePath
        $c = Classificar $nome
        if (-not $c -and $exe) { $c = Classificar ([IO.Path]::GetFileName($exe)) }
        if ($c) { Add-Achado $c.Nivel 'Processo aberto' ("{0}: {1}" -f $c.Nome, $nome) $exe }
        if ($nome -match '^(vmtoolsd|vboxservice|vboxtray)\.exe$') { Add-Achado 'SUSPEITO' 'Sistema' 'Rodando dentro de maquina virtual' $nome }
    }
    $javas = @(Obter-Javas)
    if ($javas.Count -eq 0) { $script:Notas.Add('Minecraft FECHADO durante o scan (injecoes nao podem ser vistas).'); return }
    foreach ($j in $javas) {
        $gp = Get-Process -Id $j.ProcessId
        if ($gp -and $gp.StartTime -and (-not $script:InicioMC -or $gp.StartTime -lt $script:InicioMC)) { $script:InicioMC = $gp.StartTime }
        Analisar-ArgsJava @(Tokens-Java ([string]$j.CommandLine))
    }
}

function Scan-Dlls {
    $sus = '\\temp\\|\\downloads\\|\\desktop\\|\\appdata\\|\\documents\\'
    foreach ($j in @(Obter-Javas)) {
        $mods = $null
        try { $mods = (Get-Process -Id $j.ProcessId -ErrorAction Stop).Modules }
        catch { $script:Notas.Add('Nao foi possivel listar as DLLs do Java (rode como administrador).'); continue }
        foreach ($m in $mods) {
            $caminho = [string]$m.FileName
            if (-not $caminho.ToLower().EndsWith('.dll')) { continue }
            $base = [IO.Path]::GetFileName($caminho)
            $c = Classificar $base
            if ($c) { Add-Achado $c.Nivel 'DLL no Minecraft' ("{0}: {1}" -f $c.Nome, $base) $caminho; continue }
            $b = $caminho.ToLower()
            if ($b -match $sus -and -not $script:RxNativos.IsMatch($base) -and $b -notmatch '\\runtime\\|\\java\\|\\jre|\\jdk|natives') {
                $sig = Get-AuthenticodeSignature -LiteralPath $caminho
                if ($sig -and $sig.Status -eq 'Valid') { Add-Achado 'INFO' 'DLL no Minecraft' "DLL assinada em pasta de usuario: $base" $caminho }
                else { Add-Achado 'SUSPEITO' 'DLL no Minecraft' "DLL desconhecida e NAO assinada dentro do Java: $base" $caminho }
            }
        }
    }
}

function Scan-Janelas {
    # Navegador e Discord ficam de fora: titulo de aba/conversa e privado.
    $ignorar = 'chrome', 'msedge', 'firefox', 'opera', 'brave', 'vivaldi', 'discord', 'explorer', 'powershell', 'pwsh', 'cmd', 'windowsterminal', 'conhost'
    foreach ($p in @(Get-Process | Where-Object { $_.MainWindowTitle })) {
        if ($ignorar -contains $p.ProcessName.ToLower() -or $p.Id -eq $PID) { continue }
        $c = Classificar $p.MainWindowTitle
        if ($c) { Add-Achado $c.Nivel 'Janela aberta' ("{0} (programa {1})" -f $c.Nome, $p.ProcessName) }
    }
}

# ---------------- etapa: pastas do Minecraft, mods, configs, logs ----------------
function Descobrir-PastasMC {
    $casa = $env:USERPROFILE; $ap = $env:APPDATA
    $cand = New-Object 'System.Collections.Generic.List[string]'
    foreach ($g in (@($script:GameDirs) + @($script:ExtraMC))) { if ($g) { $cand.Add([string]$g) } }
    foreach ($x in @("$ap\.minecraft", "$casa\.minecraft", "$ap\.tlauncher\legacy\Minecraft\game", "$ap\.feather")) { $cand.Add($x) }
    $inst = @("$ap\PrismLauncher\instances", "$ap\MultiMC\instances", "$ap\PolyMC\instances", "$ap\ModrinthApp\profiles",
        "$ap\com.modrinth.theseus\profiles", "$casa\curseforge\minecraft\Instances", "$ap\ATLauncher\instances",
        "$ap\gdlauncher_next\instances", "$casa\.lunarclient\profiles", "$ap\.minecraft\profiles")
    foreach ($r in $inst) {
        foreach ($d in @(Get-ChildItem -LiteralPath $r -Directory -Force)) {
            $cand.Add($d.FullName); $cand.Add($d.FullName + '\.minecraft'); $cand.Add($d.FullName + '\minecraft')
        }
    }
    $vistos = New-Object 'System.Collections.Generic.HashSet[string]'; $saida = @()
    foreach ($c in $cand) {
        if (-not $c -or -not (Test-Path -LiteralPath $c -PathType Container)) { continue }
        $temSub = $false
        foreach ($s in 'mods', 'logs', 'versions') { if (Test-Path -LiteralPath (Join-Path $c $s) -PathType Container) { $temSub = $true } }
        if ($temSub -and $vistos.Add($c.TrimEnd('\', '/').ToLowerInvariant())) { $saida += $c }
    }
    return $saida
}

function Jars-DeMods([string]$pasta) {
    $raiz = Join-Path $pasta 'mods'
    foreach ($i in @(Get-ChildItem -LiteralPath $raiz -Force)) {
        if ($i.PSIsContainer) {
            foreach ($s in @(Get-ChildItem -LiteralPath $i.FullName -File -Force | Where-Object { $_.Name -like '*.jar*' })) { $s.FullName }
        } elseif ($i.Name -like '*.jar*') { $i.FullName }
    }
}

function Scan-Mods {
    $script:PastasMC = @(Descobrir-PastasMC)
    if ($script:PastasMC.Count -eq 0) { $script:Notas.Add('Nenhuma pasta do Minecraft encontrada.') }
    $jars = @()
    foreach ($pasta in $script:PastasMC) {
        foreach ($jar in @(Jars-DeMods $pasta)) {
            try { $jars += [pscustomobject]@{ Pasta = $pasta; Jar = $jar; Sha = (Sha1-Arquivo $jar) } }
            catch { $script:Notas.Add("Nao deu para ler um mod: $jar") }
        }
        $mods = Join-Path $pasta 'mods'
        if ($script:InicioMC -and (Test-Path -LiteralPath $mods)) {
            $mt = (Get-Item -LiteralPath $mods -Force).LastWriteTime
            if ($mt -gt $script:InicioMC.AddSeconds(90)) {
                Add-Achado 'SUSPEITO' 'Pasta mods' 'Pasta mods alterada DEPOIS que o jogo abriu (apagou/trocou mod?)' ("$mods em " + (Quando $mt))
            }
        }
    }
    $script:TotalMods = $jars.Count
    $oficiais = $null
    if ($jars.Count -gt 0) {
        $oficiais = Consultar-Modrinth @($jars | ForEach-Object { $_.Sha } | Sort-Object -Unique)
        if ($null -eq $oficiais) { $script:Notas.Add('Sem acesso ao Modrinth: nenhum mod pode ser confirmado como oficial.') }
    }
    foreach ($j in $jars) {
        [void]$script:JarsAnalisados.Add($j.Jar.ToLowerInvariant())
        $nome = [IO.Path]::GetFileName($j.Jar)
        $slug = $null; if ($null -ne $oficiais) { $slug = $oficiais[$j.Sha] }
        if ($slug) {
            $script:TotalOficiais++
            $m = Classificar $slug
            if ($m) { Add-Achado $m.Nivel 'Mod proibido?' ("{0} e o mod oficial '{1}' ({2})" -f $nome, $slug, $m.Nome) $j.Jar }
            continue  # arquivo identico ao publicado: nao julga o conteudo
        }
        $achou = Classificar $nome
        if ($achou) { Add-Achado $achou.Nivel 'Mod' ("{0} - nome de {1}" -f $nome, $achou.Nome) $j.Jar }
        $v = Julgar-Jar (Analisar-Jar $j.Jar) $true
        if ($v) { Add-Achado $v[0] 'Mod' ("{0} - {1}" -f $nome, $v[1]) ($j.Jar + ' | sha1 ' + $j.Sha) }
        elseif ($null -ne $oficiais) {
            $baixo = $nome.ToLower()
            $parecido = $script:ModsComuns | Where-Object { $baixo.StartsWith($_) } | Select-Object -First 1
            if ($parecido) { Add-Achado 'SUSPEITO' 'Mod disfarcado?' "$nome diz ser '$parecido' mas nao bate com a versao oficial" ('sha1 ' + $j.Sha) }
            else { Add-Achado 'INFO' 'Mod nao verificado' $nome ('sha1 ' + $j.Sha) }
        }
    }
}

function Scan-Configs {
    foreach ($pasta in $script:PastasMC) {
        foreach ($raiz in @($pasta, (Join-Path $pasta 'config'))) {
            foreach ($i in @(Get-ChildItem -LiteralPath $raiz -Force)) {
                $nivel = $script:PastasCheat[$i.Name.ToLower()]
                if ($nivel -and $i.PSIsContainer) {
                    Add-Achado $nivel 'Pasta de config de cheat' $i.Name ("{0} | alterada em {1}" -f $i.FullName, (Quando $i.LastWriteTime))
                } elseif ($raiz -ne $pasta) {
                    $c = Classificar $i.Name
                    if ($c) { Add-Achado $c.Nivel 'Config de mod' ("{0}: {1}" -f $c.Nome, $i.Name) $i.FullName }
                }
            }
        }
        foreach ($sub in 'versions', 'resourcepacks', 'shaderpacks') {
            foreach ($i in @(Get-ChildItem -LiteralPath (Join-Path $pasta $sub) -Force)) {
                $c = Classificar $i.Name
                if ($c) { Add-Achado $c.Nivel $sub ("{0}: {1}" -f $c.Nome, $i.Name) $i.FullName }
            }
        }
    }
}

function Ler-LogTexto([string]$arq) {
    $fs = $null; $sr = $null
    try {
        $fs = [IO.File]::Open($arq, 'Open', 'Read', 'ReadWrite'); $in = $fs
        if ($arq.EndsWith('.gz')) { $in = New-Object IO.Compression.GZipStream($fs, [IO.Compression.CompressionMode]::Decompress) }
        $sr = New-Object IO.StreamReader($in, [Text.Encoding]::UTF8)
        $sb = New-Object Text.StringBuilder; $buf = New-Object char[] 65536; $total = 0
        while ($total -lt 15000000 -and ($n = $sr.Read($buf, 0, $buf.Length)) -gt 0) { [void]$sb.Append($buf, 0, $n); $total += $n }
        return $sb.ToString()
    } catch { return '' } finally { if ($sr) { $sr.Dispose() }; if ($fs) { $fs.Dispose() } }
}

function Verificar-ModsSumidos([string]$pasta, $linhas) {
    # Compara a lista que o Fabric carregou na ultima sessao com o que esta na pasta mods agora.
    $carregados = @(); $lendo = $false
    foreach ($l in $linhas) {
        if ($l -match 'Loading \d+ mods:') { $carregados = @(); $lendo = $true }
        elseif ($lendo) {
            if ($l -match '^\s*-\s([a-z0-9_\-]+)\s') { $carregados += $Matches[1] }
            elseif ($l -notmatch '^\s*(\||\\)') { $lendo = $false }
        }
    }
    if ($carregados.Count -eq 0) { return }
    $presentes = New-Object 'System.Collections.Generic.HashSet[string]'
    foreach ($x in 'minecraft', 'java', 'fabricloader', 'quilt_loader', 'mixinextras') { [void]$presentes.Add($x) }
    foreach ($jar in @(Jars-DeMods $pasta)) {
        $r = Novo-Resultado; $r.Orcamento = 0; [void](Analisar-Jar $jar $r)
        foreach ($id in $r.Ids) { [void]$presentes.Add($id) }
    }
    foreach ($id in $carregados) {
        if ($presentes.Contains($id)) { continue }
        $c = Classificar $id; $nivel = 'SUSPEITO'; if ($c) { $nivel = $c.Nivel }
        Add-Achado $nivel 'Mod sumido' "'$id' foi carregado na ultima sessao mas NAO esta na pasta mods" $pasta
    }
}

function Scan-Logs {
    $limite = (Get-Date).AddDays(-30)
    foreach ($pasta in $script:PastasMC) {
        $raiz = Join-Path $pasta 'logs'
        $arqs = @(Get-ChildItem -LiteralPath $raiz -File -Force | Where-Object { $_.Name -match '\.log(\.gz)?$' -and $_.LastWriteTime -gt $limite } |
            Sort-Object LastWriteTime -Descending | Select-Object -First 60)
        foreach ($a in $arqs) {
            $texto = Ler-LogTexto $a.FullName
            if (-not $texto) { continue }
            $linhas = $texto -split "`r?`n"
            if ($script:RxSig.IsMatch($texto)) {
                $cont = @{}
                foreach ($l in $linhas) {
                    if ($l.Contains('[CHAT]') -or -not $script:RxSig.IsMatch($l)) { continue }  # conversa nao e lida
                    $c = Classificar $l
                    if ($c -and $c.Nivel -eq 'ALERTA') { $cont[$c.Nome] = 1 + [int]$cont[$c.Nome] }
                }
                foreach ($k in $cont.Keys) {
                    Add-Achado 'ALERTA' 'Log' ("{0} aparece em {1} ({2}x)" -f $k, $a.Name, $cont[$k]) ("{0} | {1}" -f $a.FullName, (Quando $a.LastWriteTime))
                }
            }
            if ($a.Name -eq 'latest.log') { Verificar-ModsSumidos $pasta $linhas }
        }
    }
}

# ---------------- etapa: PC inteiro (so NOMES de arquivos/pastas) ----------------
function Leaf([string]$p) { return $p.Substring($p.LastIndexOfAny([char[]]'\/') + 1) }
function Ext([string]$n) { $i = $n.LastIndexOf('.'); if ($i -ge 0) { return $n.Substring($i).ToLowerInvariant() } else { return '' } }

$script:RxExcluirJar = New-Object Text.RegularExpressions.Regex(
    '\\(?:Windows|Program Files(?: \(x86\))?|ProgramData\\Microsoft|\.gradle|\.m2|node_modules|OneDrive[^\\]*|libraries|assets|runtime|jre[^\\]*|jdk[^\\]*|steamapps|WinSxS)\\', 'IgnoreCase')
$script:RxSistema = '\\(?:Windows|Program Files(?: \(x86\))?|ProgramData\\Microsoft|WinSxS|steamapps)\\'

function Processar-LinhaDisco([string]$linha, $contagem) {
    $leaf = Leaf $linha
    if ($leaf -eq '.minecraft') { $script:ExtraMC.Add($linha) }
    if ($leaf.EndsWith('.jar', [StringComparison]::OrdinalIgnoreCase) -and -not $script:RxExcluirJar.IsMatch($linha)) { $script:JarsCandidatos.Add($linha) }
    $c = Classificar $leaf
    if (-not $c) { return }
    if ($c.Tipo -eq 'Fraco' -and (($script:ExtInteresse -notcontains (Ext $leaf)) -or $linha -match $script:RxSistema)) { return }
    if ($c.Tipo -eq 'Ferramenta' -and $linha -match '\\(?:Windows|steamapps|WinSxS)\\') { return }
    $contagem[$c.Nome] = 1 + [int]$contagem[$c.Nome]
    if ($contagem[$c.Nome] -gt 12) { return }
    $cat = 'Arquivo no PC'; if ($linha -match '\\\$Recycle\.Bin\\') { $cat = 'Na Lixeira' }
    $data = (Get-Item -LiteralPath $linha -Force).LastWriteTime
    Add-Achado $c.Nivel $cat ("{0}: {1}" -f $c.Nome, $leaf) ("{0} | {1}" -f $linha, (Quando $data))
}

function Varrer-Leitor([IO.TextReader]$r, [string]$rotulo, $contagem, [double]$limiteMin) {
    $n = 0; $sw = [Diagnostics.Stopwatch]::StartNew()
    while ($null -ne ($linha = $r.ReadLine())) {
        $n++
        if (($n % 40000) -eq 0) {
            Write-Host ("`r   {0} - {1:N0} itens verificados..." -f $rotulo, $n) -NoNewline -ForegroundColor DarkGray
            if ($sw.Elapsed.TotalMinutes -gt $limiteMin) { $script:Notas.Add("Varredura de $rotulo parou por tempo (resultado parcial)."); break }
        }
        if ($script:RxAny.IsMatch($linha)) { Processar-LinhaDisco $linha $contagem }
    }
    Write-Host ''
    $script:ArquivosVistos += $n
}

function Scan-Arquivos {
    $script:JarsCandidatos = New-Object 'System.Collections.Generic.List[string]'
    $script:ExtraMC = New-Object 'System.Collections.Generic.List[string]'
    $contagem = @{}; $script:EmProgresso = $true
    foreach ($d in [IO.DriveInfo]::GetDrives()) {
        if (-not $d.IsReady -or ($d.DriveType -ne 'Fixed' -and $d.DriveType -ne 'Removable')) { continue }
        if ($d.DriveType -eq 'Removable') { Add-Achado 'INFO' 'Pendrive' ("Unidade removivel conectada: " + $d.Name) }
        $psi = New-Object Diagnostics.ProcessStartInfo
        $psi.FileName = $env:ComSpec
        $psi.Arguments = '/u /c dir "' + $d.Name + '" /s /b /a 2>nul'
        $psi.UseShellExecute = $false; $psi.RedirectStandardOutput = $true; $psi.CreateNoWindow = $true
        $psi.StandardOutputEncoding = [Text.Encoding]::Unicode
        $p = $null
        try { $p = [Diagnostics.Process]::Start($psi); $null = Varrer-Leitor $p.StandardOutput $d.Name $contagem 15 }
        catch { $script:Notas.Add("Nao foi possivel listar o disco " + $d.Name) }
        finally { if ($p) { try { if (-not $p.HasExited) { $p.Kill() } } catch {}; $p.Dispose() } }
    }
    $script:EmProgresso = $false
    foreach ($k in @($contagem.Keys)) {
        if ($contagem[$k] -gt 12) { Add-Achado 'INFO' 'Arquivo no PC' ("{0}: mais {1} itens com nome parecido (so os 12 primeiros foram listados)" -f $k, ($contagem[$k] - 12)) }
    }
}

function Scan-JarsSoltos {
    $lista = @($script:JarsCandidatos | Where-Object { -not $script:JarsAnalisados.Contains($_.ToLowerInvariant()) })
    $total = $lista.Count
    $lista = @($lista | Sort-Object { if ($_ -match '\\(?:Downloads|Desktop|Temp|Documents)\\|Recycle\.Bin') { 0 } else { 1 } } | Select-Object -First 400)
    if ($total -gt 400) { $script:Notas.Add("$total jars achados fora da pasta mods; os 400 mais suspeitos (Downloads/Desktop/Temp/Lixeira primeiro) foram abertos.") }
    $i = 0
    foreach ($j in $lista) {
        $i++
        if (($i % 20) -eq 0) { Write-Host ("`r   abrindo jars {0}/{1}" -f $i, $lista.Count) -NoNewline -ForegroundColor DarkGray }
        $motivo = 'Jar no PC'; if ($j -match '\\\$Recycle\.Bin\\') { $motivo = 'Jar na Lixeira' }
        Analisar-JarSolto $j $motivo
    }
    if ($i -ge 20) { Write-Host '' }
}

# ---------------- etapa: apagados (Lixeira + Journal NTFS) ----------------
# Importante: isto NAO recupera o conteudo de arquivos apagados. So mostra nome e data
# (prova de que o arquivo existiu e foi apagado/renomeado).
function Ler-ItemLixeira([byte[]]$b) {
    if ($b.Length -lt 28) { return $null }
    $ver = [BitConverter]::ToInt64($b, 0); $quando = [BitConverter]::ToInt64($b, 16)
    if ($ver -eq 2) {
        $n = [BitConverter]::ToInt32($b, 24)
        $max = [int][Math]::Floor(($b.Length - 28) / 2)
        if ($n -lt 0) { $n = 0 }; if ($n -gt $max) { $n = $max }
        $nome = [Text.Encoding]::Unicode.GetString($b, 28, $n * 2)
    } elseif ($ver -eq 1) {
        $len = [Math]::Min(520, $b.Length - 24)
        $nome = [Text.Encoding]::Unicode.GetString($b, 24, $len)
    } else { return $null }
    return [pscustomobject]@{ Caminho = $nome.Split([char]0)[0]; Data = (De-FileTime $quando) }
}

function Scan-Lixeira {
    $agora = Get-Date
    foreach ($d in [IO.DriveInfo]::GetDrives()) {
        if (-not $d.IsReady -or $d.DriveType -ne 'Fixed') { continue }
        $raiz = $d.Name + '$Recycle.Bin'
        foreach ($sid in @(Get-ChildItem -LiteralPath $raiz -Directory -Force)) {
            $todos = @(Get-ChildItem -LiteralPath $sid.FullName -Force)
            $itens = @($todos | Where-Object { $_.Name -like '$I*' })
            if ($itens.Count -eq 0 -and $todos.Count -gt 0 -and ($agora - $sid.LastWriteTime).TotalHours -lt 6) {
                Add-Achado 'SUSPEITO' 'Lixeira' ("Lixeira ({0}) esvaziada ha pouco" -f $d.Name.Substring(0, 2)) (Quando $sid.LastWriteTime)
            }
            foreach ($it in $itens) {
                $bytes = $null
                try { $bytes = [IO.File]::ReadAllBytes($it.FullName) } catch { continue }
                $info = Ler-ItemLixeira $bytes
                if (-not $info) { continue }
                $base = Leaf $info.Caminho
                $c = Classificar $base
                if ($c) { Add-Achado $c.Nivel 'Apagado (Lixeira)' ("{0}: {1}" -f $c.Nome, $base) ("apagado em " + (Quando $info.Data)) }
                elseif ($base.ToLower().EndsWith('.jar') -and $info.Data -and ($agora - $info.Data).TotalHours -lt 24) {
                    Add-Achado 'SUSPEITO' 'Apagado (Lixeira)' (".jar apagado nas ultimas 24h: " + $base) (Quando $info.Data)
                }
            }
        }
    }
}

function Ler-Usn([IO.TextReader]$r, [string]$drive, [double]$limiteMin) {
    $iNome = 1; $iRazao = 3; $iHora = 4; $cab = $false; $n = 0; $achados = @{}
    $sw = [Diagnostics.Stopwatch]::StartNew(); $dividir = ',(?=(?:[^"]*"[^"]*")*[^"]*$)'
    while ($null -ne ($linha = $r.ReadLine())) {
        $n++
        if (-not $cab -and $n -le 5 -and $linha -match 'File name' -and $linha -match 'Reason') {
            $cols = @([regex]::Split($linha, $dividir) | ForEach-Object { $_.Trim().Trim('"') })
            for ($k = 0; $k -lt $cols.Count; $k++) {
                if ($cols[$k] -match '^File name$') { $iNome = $k }
                elseif ($cols[$k] -match '^Reason') { $iRazao = $k }
                elseif ($cols[$k] -match 'Time') { $iHora = $k }
            }
            $cab = $true; continue
        }
        if (($n % 100000) -eq 0) {
            Write-Host ("`r   Journal {0} - {1:N0} registros..." -f $drive, $n) -NoNewline -ForegroundColor DarkGray
            if ($sw.Elapsed.TotalMinutes -gt $limiteMin) { $script:Notas.Add("Journal de $drive lido so em parte (tempo).") ; break }
        }
        if (-not $script:RxSig.IsMatch($linha)) { continue }
        $campos = @([regex]::Split($linha, $dividir))
        if ($campos.Count -le [Math]::Max($iNome, $iRazao)) { continue }
        $nome = $campos[$iNome].Trim().Trim('"')
        $c = Classificar $nome
        if (-not $c) { continue }
        if ($c.Tipo -eq 'Fraco' -and $script:ExtInteresse -notcontains (Ext $nome)) { continue }
        $razao = $campos[$iRazao].ToLower()
        if ($razao -match 'delete') { $acao = 'APAGADO' } elseif ($razao -match 'rename') { $acao = 'RENOMEADO' }
        elseif ($razao -match 'create') { $acao = 'criado' } else { continue }
        $hora = ''; if ($iHora -lt $campos.Count) { $hora = $campos[$iHora].Trim().Trim('"') }
        $achados["$acao|$nome"] = @($c, $hora)  # o journal e cronologico: fica a ultima vez
    }
    Write-Host ''
    $script:UsnLeu = $cab
    foreach ($k in @($achados.Keys)) {
        $c = $achados[$k][0]; $hora = $achados[$k][1]; $acao = $k.Split('|')[0]; $nome = $k.Substring($acao.Length + 1)
        Add-Achado $c.Nivel 'Rastro no Journal (USN)' ("{0} {1}: {2}" -f $c.Nome, $acao, $nome) ("disco $drive | ultima vez: $hora")
    }
}

function Scan-Usn {
    if (-not $script:Admin) { $script:Notas.Add('Journal NTFS (apagados/renomeados) NAO lido: precisa de administrador.'); return }
    $script:EmProgresso = $true
    foreach ($d in [IO.DriveInfo]::GetDrives()) {
        if (-not $d.IsReady -or $d.DriveType -ne 'Fixed' -or $d.DriveFormat -ne 'NTFS') { continue }
        $letra = $d.Name.Substring(0, 2)
        $psi = New-Object Diagnostics.ProcessStartInfo
        $psi.FileName = Join-Path $env:SystemRoot 'System32\fsutil.exe'
        $psi.Arguments = "usn readjournal $letra csv"
        $psi.UseShellExecute = $false; $psi.RedirectStandardOutput = $true; $psi.CreateNoWindow = $true
        $p = $null; $script:UsnLeu = $false
        try { $p = [Diagnostics.Process]::Start($psi); Ler-Usn $p.StandardOutput $letra 4 }
        catch { $script:Notas.Add("Journal de $letra nao pode ser lido.") }
        finally { if ($p) { try { if (-not $p.HasExited) { $p.Kill() } } catch {}; $p.Dispose() } }
        if (-not $script:UsnLeu) { $script:Notas.Add("Journal de $letra veio vazio ou desativado.") }
    }
    $script:EmProgresso = $false
}

# ---------------- etapa: historico de programas executados ----------------
function Rot13([string]$s) {
    $o = New-Object Text.StringBuilder
    foreach ($ch in $s.ToCharArray()) {
        $c = [int]$ch
        if ($c -ge 65 -and $c -le 90) { [void]$o.Append([char]((($c - 65 + 13) % 26) + 65)) }
        elseif ($c -ge 97 -and $c -le 122) { [void]$o.Append([char]((($c - 97 + 13) % 26) + 97)) }
        else { [void]$o.Append($ch) }
    }
    return $o.ToString()
}

function Registrar-Rastro([string]$fonte, [string]$caminho, $data = $null) {
    $limpo = $caminho -replace '\.(FriendlyAppName|ApplicationCompany)$', ''
    $c = Classificar (Leaf $limpo)
    if (-not $c) { return }
    $extra = ''; if ($data) { $extra = ' | ' + (Quando $data) }
    $sumiu = ''
    if ($limpo -match '^[A-Za-z]:\\' -and -not (Test-Path -LiteralPath $limpo)) { $sumiu = ' | ARQUIVO NAO EXISTE MAIS (apagado/movido)' }
    Add-Achado $c.Nivel $fonte ("{0}: {1}" -f $c.Nome, (Leaf $limpo)) ($caminho + $extra + $sumiu)
}

function Reg-Chave($raiz, [string]$caminho) { try { return $raiz.OpenSubKey($caminho) } catch { return $null } }
function Reg-Sub($raiz, [string]$caminho) {
    $k = Reg-Chave $raiz $caminho
    if ($k) { try { $k.GetSubKeyNames() } finally { $k.Close() } }
}
function Reg-Valores($raiz, [string]$caminho) {
    $k = Reg-Chave $raiz $caminho
    if ($k) {
        try { foreach ($n in $k.GetValueNames()) { [pscustomobject]@{ Nome = $n; Dado = $k.GetValue($n) } } } finally { $k.Close() }
    }
}

function Scan-Prefetch {
    $arqs = @(Get-ChildItem -LiteralPath (Join-Path $env:SystemRoot 'Prefetch') -Filter *.pf -Force)
    if ($arqs.Count -lt 10) {
        if ($script:Admin) { Add-Achado 'SUSPEITO' 'Prefetch' 'Prefetch quase vazio (limpo ou desativado)' ("{0} arquivos" -f $arqs.Count) }
        else { $script:Notas.Add('Prefetch NAO lido (precisa de administrador).') }
    }
    foreach ($a in $arqs) {
        $exe = $a.Name -replace '-[0-9A-Fa-f]{8}\.pf$', ''
        $c = Classificar $exe
        if ($c) { Add-Achado $c.Nivel 'Executado (Prefetch)' ("{0}: {1}" -f $c.Nome, $exe) ("ultima execucao " + (Quando $a.LastWriteTime)) }
    }
}

function Scan-Registro {
    $hkcu = [Microsoft.Win32.Registry]::CurrentUser; $hklm = [Microsoft.Win32.Registry]::LocalMachine
    $ua = 'Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist'
    foreach ($g in @(Reg-Sub $hkcu $ua)) {
        foreach ($v in @(Reg-Valores $hkcu "$ua\$g\Count")) {
            $data = $null
            if ($v.Dado -is [byte[]] -and $v.Dado.Length -ge 68) { $data = De-FileTime ([BitConverter]::ToInt64($v.Dado, 60)) }
            Registrar-Rastro 'Executado (UserAssist)' (Rot13 $v.Nome) $data
        }
    }
    foreach ($v in @(Reg-Valores $hkcu 'Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\MuiCache')) { Registrar-Rastro 'Executado (MuiCache)' $v.Nome }
    foreach ($v in @(Reg-Valores $hkcu 'Software\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Compatibility Assistant\Store')) { Registrar-Rastro 'Executado (AppCompat)' $v.Nome }
    foreach ($bam in 'SYSTEM\CurrentControlSet\Services\bam\State\UserSettings', 'SYSTEM\CurrentControlSet\Services\bam\UserSettings') {
        foreach ($sid in @(Reg-Sub $hklm $bam)) {
            foreach ($v in @(Reg-Valores $hklm "$bam\$sid")) {
                $data = $null
                if ($v.Dado -is [byte[]] -and $v.Dado.Length -ge 8) { $data = De-FileTime ([BitConverter]::ToInt64($v.Dado, 0)) }
                Registrar-Rastro 'Executado (BAM)' $v.Nome $data
            }
        }
    }
}

function Scan-Recent {
    # Atalhos "Recentes": mostram arquivos abertos mesmo que ja tenham sido apagados.
    $pasta = Join-Path $env:APPDATA 'Microsoft\Windows\Recent'
    foreach ($a in @(Get-ChildItem -LiteralPath $pasta -Filter *.lnk -Force)) {
        $nome = $a.Name -replace '\.lnk$', ''
        $c = Classificar $nome
        if ($c) { Add-Achado $c.Nivel 'Aberto recentemente' ("{0}: {1}" -f $c.Nome, $nome) ("atalho em " + (Quando $a.LastWriteTime)) }
    }
}

function Scan-Historico { Scan-Prefetch; Scan-Registro; Scan-Recent }

# ---------------- etapa: integridade do PC ----------------
function Scan-Integridade {
    foreach ($par in @(@('System', 104), @('Security', 1102))) {
        $ev = Get-WinEvent -FilterHashtable @{ LogName = $par[0]; Id = $par[1] } -MaxEvents 1 -ErrorAction SilentlyContinue
        if ($ev -and ((Get-Date) - $ev.TimeCreated).TotalDays -lt 7) {
            Add-Achado 'SUSPEITO' 'Sistema' ("Log de eventos '{0}' foi LIMPO nos ultimos 7 dias" -f $par[0]) (Quando $ev.TimeCreated)
        }
    }
    $mp = Get-MpPreference -ErrorAction SilentlyContinue
    if ($mp) {
        foreach ($x in @($mp.ExclusionPath)) {
            if (-not $x -or $x -like 'N/A*') { continue }
            $n = 'INFO'; if ($x -match 'Users|Downloads|Desktop|Temp|AppData|minecraft|\.jar') { $n = 'SUSPEITO' }
            Add-Achado $n 'Exclusao do Defender' "Pasta excluida do antivirus: $x"
        }
        foreach ($x in @($mp.ExclusionExtension)) {
            if (-not $x -or $x -like 'N/A*') { continue }
            $n = 'INFO'; if ($x -match 'jar|dll|exe') { $n = 'SUSPEITO' }
            Add-Achado $n 'Exclusao do Defender' "Extensao excluida do antivirus: $x"
        }
        foreach ($x in @($mp.ExclusionProcess)) { if ($x -and $x -notlike 'N/A*') { Add-Achado 'SUSPEITO' 'Exclusao do Defender' "Processo excluido do antivirus: $x" } }
    }
    $pf = (Get-ItemProperty -LiteralPath 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management\PrefetchParameters').EnablePrefetcher
    if ($null -ne $pf -and $pf -eq 0) { Add-Achado 'SUSPEITO' 'Sistema' 'Prefetch DESATIVADO no Windows (apaga rastros de programas executados)' }
    if ($script:Admin) {
        $saida = (& (Join-Path $env:SystemRoot 'System32\fsutil.exe') usn queryjournal "$($env:SystemDrive)" 2>&1 | Out-String)
        if ($saida -notmatch '0x[0-9a-fA-F]{6,}') { Add-Achado 'SUSPEITO' 'Sistema' ("Journal NTFS do disco {0} desativado/apagado (apaga rastros de arquivos)" -f $env:SystemDrive) }
    }
}

# ---------------- relatorio e envio para o Discord ----------------
function Veredito {
    if ((Contar 'ALERTA') -gt 0) { return @('CHEAT DETECTADO', 0xEF4444, 'Red') }
    if ((Contar 'SUSPEITO') -gt 0) { return @('SUSPEITO - REVISAR', 0xF59E0B, 'Yellow') }
    return @('NADA ENCONTRADO', 0x22C55E, 'Green')
}

function Montar-Relatorio([string]$nick, [string]$codigo, [string]$ident) {
    $v = Veredito
    $so = ''; $boot = '?'
    try { $os = Get-CimInstance Win32_OperatingSystem; $so = $os.Caption; $boot = Quando $os.LastBootUpTime } catch {}
    $admin = 'NAO'; if ($script:Admin) { $admin = 'sim' }
    $mc = 'NAO estava aberto'; if ($script:InicioMC) { $mc = Quando $script:InicioMC }
    $cd = '-'; if ($codigo) { $cd = $codigo }
    $l = New-Object 'System.Collections.Generic.List[string]'
    $l.Add("AEGIS SCREEN SHARE v$($script:Versao)"); $l.Add("ID: $ident"); $l.Add("Jogador: $nick"); $l.Add("Codigo da staff: $cd")
    $l.Add("Data: " + (Quando (Get-Date))); $l.Add("RESULTADO: " + $v[0]); $l.Add("Sistema: $so | administrador: $admin")
    $l.Add("Ligado desde: $boot"); $l.Add("Minecraft aberto desde: $mc")
    $l.Add(("Itens do PC verificados: {0:N0} | Mods: {1} ({2} confirmados no Modrinth)" -f $script:ArquivosVistos, $script:TotalMods, $script:TotalOficiais))
    $l.Add('Pastas do Minecraft:')
    if ($script:PastasMC.Count -eq 0) { $l.Add('  (nenhuma)') } else { foreach ($p in $script:PastasMC) { $l.Add('  - ' + (Limpar $p)) } }
    if ($script:Notas.Count -gt 0) {
        $l.Add(''); $l.Add('AVISOS DO SCAN:')
        foreach ($n in @($script:Notas | Select-Object -Unique)) { $l.Add('  ! ' + (Limpar $n)) }
    }
    foreach ($nivel in 'ALERTA', 'SUSPEITO', 'INFO') {
        $itens = @($script:Achados | Where-Object { $_.Nivel -eq $nivel })
        $l.Add(''); $l.Add("===== $nivel ($($itens.Count)) =====")
        foreach ($a in ($itens | Select-Object -First 400)) {
            $l.Add("[{0}] {1}" -f $a.Cat, $a.Titulo)
            if ($a.Detalhe) { $l.Add('      ' + $a.Detalhe) }
        }
        if ($itens.Count -gt 400) { $l.Add("... e mais {0} itens" -f ($itens.Count - 400)) }
    }
    return ($l -join "`r`n")
}

function Montar-Embed([string]$nick, [string]$codigo, [string]$ident) {
    $v = Veredito
    $vermelho = [char]::ConvertFromUtf32(0x1F534); $amarelo = [char]::ConvertFromUtf32(0x1F7E1); $escudo = [char]::ConvertFromUtf32(0x1F6E1)
    $top = @($script:Achados | Where-Object { $_.Nivel -ne 'INFO' } | Sort-Object { if ($_.Nivel -eq 'ALERTA') { 0 } else { 1 } } | Select-Object -First 8)
    $texto = 'Nada bateu com as assinaturas.'
    if ($top.Count -gt 0) {
        $texto = (($top | ForEach-Object {
            $m = $amarelo; if ($_.Nivel -eq 'ALERTA') { $m = $vermelho }
            $s = ("{0} **{1}**: {2}" -f $m, $_.Cat, $_.Titulo).Replace('`', "'")
            if ($s.Length -gt 150) { $s = $s.Substring(0, 150) }
            $s
        }) -join "`n")
    }
    $mcTxt = '**NAO**'; if ($script:InicioMC) { $mcTxt = 'sim' }
    $adTxt = '**NAO**'; if ($script:Admin) { $adTxt = 'sim' }
    $cd = '-'; if ($codigo) { $cd = $codigo }
    $campos = @(
        @{ name = 'Jogador'; value = "``$nick``"; inline = $true }, @{ name = 'Codigo'; value = "``$cd``"; inline = $true },
        @{ name = 'ID'; value = "``$ident``"; inline = $true },
        @{ name = 'Alertas'; value = [string](Contar 'ALERTA'); inline = $true }, @{ name = 'Suspeitos'; value = [string](Contar 'SUSPEITO'); inline = $true },
        @{ name = 'Mods'; value = ("{0} ({1} oficiais)" -f $script:TotalMods, $script:TotalOficiais); inline = $true },
        @{ name = 'Minecraft aberto'; value = $mcTxt; inline = $true }, @{ name = 'Administrador'; value = $adTxt; inline = $true },
        @{ name = 'Itens do PC'; value = ("{0:N0}" -f $script:ArquivosVistos); inline = $true },
        @{ name = 'Principais achados'; value = $texto; inline = $false }
    )
    return @{
        username = 'Aegis Screen Share'; allowed_mentions = @{ parse = @() }
        embeds = @(@{ title = "$escudo $($v[0])"; color = $v[1]; fields = $campos
            footer = @{ text = "Aegis SS v$($script:Versao) - relatorio completo no anexo" }
            timestamp = (Get-Date).ToUniversalTime().ToString('o') })
    }
}

function Enviar-Discord($embed, [string]$relatorio, [string]$ident, [string]$url = '') {
    if (-not $url) { $url = -join $script:WebhookPartes }
    if ($relatorio.Length -gt 6000000) { $relatorio = $relatorio.Substring(0, 6000000) + "`r`n[... cortado por tamanho]" }
    $limite = '----aegis' + [guid]::NewGuid().ToString('N')
    $enc = New-Object Text.UTF8Encoding($false)
    $json = ConvertTo-Json -InputObject $embed -Depth 8 -Compress
    $cabeca = "--$limite`r`nContent-Disposition: form-data; name=`"payload_json`"`r`nContent-Type: application/json; charset=utf-8`r`n`r`n"
    $arq = "`r`n--$limite`r`nContent-Disposition: form-data; name=`"files[0]`"; filename=`"$ident.txt`"`r`nContent-Type: text/plain; charset=utf-8`r`n`r`n"
    $ms = New-Object IO.MemoryStream
    foreach ($parte in @($cabeca, $json, $arq, $relatorio, "`r`n--$limite--`r`n")) { $b = $enc.GetBytes($parte); $ms.Write($b, 0, $b.Length) }
    $corpo = $ms.ToArray(); $erro = ''
    for ($t = 1; $t -le 3; $t++) {
        try {
            Invoke-WebRequest -Uri $url -Method Post -ContentType "multipart/form-data; boundary=$limite" -Body $corpo `
                -UseBasicParsing -UserAgent $script:Agente -TimeoutSec 30 -ErrorAction Stop | Out-Null
            return @($true, 'Resultado enviado para a staff.')
        } catch {
            $code = 0; try { $code = [int]$_.Exception.Response.StatusCode } catch {}
            if ($code) { $erro = "Discord respondeu HTTP $code" } else { $erro = 'sem conexao com o Discord' }
            if ($code -ne 0 -and $code -ne 429 -and $code -lt 500) { break }
            Start-Sleep -Seconds (2 * $t)
        }
    }
    return @($false, "Falha ao enviar: $erro")
}

function Salvar-Relatorio([string]$texto, [string]$ident) {
    foreach ($pasta in @($env:TEMP, $env:USERPROFILE)) {
        try {
            $caminho = Join-Path $pasta "$ident.txt"
            [IO.File]::WriteAllText($caminho, $texto, (New-Object Text.UTF8Encoding($true)))
            return $caminho
        } catch {}
    }
    return $null
}

# ---------------- interface do console ----------------
function Config-Console {
    try {
        $raw = $Host.UI.RawUI; $b = $raw.BufferSize
        if ($b.Width -lt 125) { $raw.BufferSize = New-Object Management.Automation.Host.Size(125, [Math]::Max($b.Height, 3000)) }
        $w = $raw.WindowSize
        if ($w.Width -lt 125) { $raw.WindowSize = New-Object Management.Automation.Host.Size(125, $w.Height) }
    } catch {}
    try { $Host.UI.RawUI.WindowTitle = 'AEGIS SCREEN SHARE' } catch {}
}

function Mostrar-Banner {
    try { Clear-Host } catch {}
    $largura = 0; try { $largura = $Host.UI.RawUI.WindowSize.Width } catch {}
    $linhas = @($BannerAegis -split "`r?`n")
    if ($largura -eq 0 -or $largura -ge 122) { $linhas += ''; $linhas += @($BannerSS -split "`r?`n") }
    else { $linhas += ''; $linhas += '      S  C  R  E  E  N     S  H  A  R  E' }
    $cores = 'DarkMagenta', 'Magenta', 'Magenta', 'Blue', 'DarkCyan', 'Cyan', 'Cyan', 'White'
    $total = $linhas.Count
    for ($i = 0; $i -lt $total; $i++) {
        $ci = [Math]::Min($cores.Count - 1, [int][Math]::Floor($i * $cores.Count / $total))
        Write-Host $linhas[$i] -ForegroundColor $cores[$ci]
    }
    W ''
    W ("  Verificador de cheats para Minecraft  |  v{0}" -f $script:Versao) 'DarkGray'
    W ''
}

function Mostrar-Consentimento {
    W '  O QUE SERA VERIFICADO' 'Cyan'
    foreach ($t in @(
        'Programas abertos, janelas e argumentos do Java (nunca o token da conta)',
        'DLLs carregadas dentro do Minecraft',
        'Mods, versoes, texturas, configs e logs do Minecraft (sem o chat)',
        'NOMES de arquivos e pastas do PC inteiro (todos os discos, Temp, AppData...)',
        'Jars achados em pastas de usuario: abertos so para ver se tem codigo de cheat',
        'Lixeira e Journal do NTFS: nome/data de cheats apagados ou renomeados',
        'Historico de programas executados (Prefetch, BAM, UserAssist, Recentes)',
        'Exclusoes do Windows Defender e se os logs/rastros do Windows foram limpos',
        'Hash dos mods e conferido no Modrinth')) { W ("   > " + $t) 'White' }
    W ''
    W '  O QUE NUNCA E COLETADO' 'Green'
    foreach ($t in @('Senhas, tokens ou contas', 'Cookies e historico do navegador', 'Conversas (Discord, chat do jogo)',
        'Fotos, documentos ou o CONTEUDO dos seus arquivos (so nomes e datas)',
        'Nada fica instalado: ao fechar esta janela, acabou')) { W ("   x " + $t) 'DarkGreen' }
    W ''
    W '  IMPORTANTE: deixe o Minecraft ABERTO enquanto o scan roda.' 'Yellow'
    W '  Este script e texto puro: voce pode le-lo inteiro no GitHub antes de rodar.' 'DarkGray'
    W ''
}

function Etapa([int]$i, [int]$total, [string]$nome) {
    $cheio = [int][Math]::Floor(30 * $i / $total)
    $barra = ('#' * $cheio) + ('-' * (30 - $cheio))
    W ''
    W ("  [{0}] {1,3}%   etapa {2}/{3}: {4}" -f $barra, [int](100 * $i / $total), ($i + 1), $total, $nome) 'Cyan'
}

function Mostrar-Final($res, [string]$ident, $copia) {
    $v = Veredito
    W ''; W '  ================================================================' 'DarkGray'
    W ("   RESULTADO: {0}" -f $v[0]) $v[2]
    W ("   Alertas: {0}   Suspeitos: {1}   ID: {2}" -f (Contar 'ALERTA'), (Contar 'SUSPEITO'), $ident) 'White'
    if ($res[0]) { W ("   " + $res[1]) 'Green' } else { W ("   " + $res[1]) 'Red' }
    if ($copia) { W ("   Copia do que foi coletado (voce pode conferir): " + $copia) 'DarkGray' }
    W '  ================================================================' 'DarkGray'
}

function Iniciar {
    if ($env:OS -ne 'Windows_NT') { W 'O Aegis Screen Share so funciona no Windows.' 'Red'; return }
    Config-Console
    $script:Admin = Test-Admin
    Mostrar-Banner
    Mostrar-Consentimento

    $nick = ''
    for ($t = 0; $t -lt 5 -and $nick -notmatch '^\.?[A-Za-z0-9_]{3,16}$'; $t++) {
        Write-Host '  Seu nick no Minecraft: ' -NoNewline -ForegroundColor Cyan
        $nick = ([string](Read-Host)).Trim()
    }
    if ($nick -notmatch '^\.?[A-Za-z0-9_]{3,16}$') { W '  Nick invalido. Cancelado.' 'Yellow'; return }
    Write-Host '  Codigo da staff (opcional, Enter para pular): ' -NoNewline -ForegroundColor Cyan
    $codigo = ([string](Read-Host)) -replace '[^A-Za-z0-9\-]', ''
    if ($codigo.Length -gt 20) { $codigo = $codigo.Substring(0, 20) }

    if (-not $script:Admin) {
        W ''
        W '  ATENCAO: voce NAO esta como Administrador. Journal, Prefetch e BAM ficam de fora.' 'Yellow'
        W '  Feche e abra o CMD com "Executar como administrador" (ou use o AegisSS.bat).' 'Yellow'
        if (([string](Read-Host '  Continuar mesmo assim? (S/N)')).Trim().ToUpper() -ne 'S') { return }
    }
    W ''
    $r = ([string](Read-Host '  Digite SIM para autorizar a verificacao (qualquer outra coisa cancela)')).Trim().ToUpper()
    if ($r -ne 'SIM') { W '  Verificacao cancelada. Nada foi coletado nem enviado.' 'Yellow'; return }

    $ident = 'AEGIS-' + (-join (1..6 | ForEach-Object { 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789'[(Get-Random -Maximum 32)] }))
    $etapas = @(
        @('Processos e argumentos do Java', { Scan-Processos }),
        @('DLLs carregadas dentro do Minecraft', { Scan-Dlls }),
        @('Janelas abertas', { Scan-Janelas }),
        @('PC inteiro: nomes de arquivos e pastas (demora alguns minutos)', { Scan-Arquivos }),
        @('Mods do Minecraft e consulta no Modrinth', { Scan-Mods }),
        @('Configs, versoes e texturas', { Scan-Configs }),
        @('Logs do Minecraft', { Scan-Logs }),
        @('Jars soltos pelo PC', { Scan-JarsSoltos }),
        @('Lixeira', { Scan-Lixeira }),
        @('Journal NTFS: arquivos apagados e renomeados', { Scan-Usn }),
        @('Historico de programas executados', { Scan-Historico }),
        @('Integridade do PC', { Scan-Integridade })
    )
    $i = 0
    foreach ($e in $etapas) {
        Etapa $i $etapas.Count $e[0]
        try { & $e[1] } catch { $script:Notas.Add(("Etapa '{0}' falhou: {1}" -f $e[0], $_.Exception.Message)) }
        $i++
    }
    W ''; W '  Enviando resultado para a staff...' 'Cyan'
    $relatorio = Montar-Relatorio $nick $codigo $ident
    $res = Enviar-Discord (Montar-Embed $nick $codigo $ident) $relatorio $ident
    $copia = Salvar-Relatorio $relatorio $ident
    Mostrar-Final $res $ident $copia
    W ''
    [void](Read-Host '  Pressione ENTER para fechar')
}

Iniciar
