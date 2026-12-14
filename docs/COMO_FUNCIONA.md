# Como funciona

Documentação técnica do **AlertScriber**.

## Visão geral

```
┌───────────────────────────┐   clipboard    ┌────────────────────────────────────┐
│ Navegador (Vision One)    │ ─────────────▶ │ AlertScriber · PowerShell+WinForms │
│ bookmarklet "Capturar WB" │ + marcador, WB │ monitor de clipboard (500 ms)      │
└───────────────────────────┘                │ extração por regex                 │
                                             │ validação / fila                   │
                                             │ relatório TXT + clipboard          │
                                             │ lista de bloqueio ─▶ VirusTotal    │
                                             └────────────────────────────────────┘
                                                        │ Ctrl+Alt+B / M
                                                        ▼
                                       Deep Security  •  Suspicious Object Mgmt
```

## 1. Um arquivo só: `.bat` com PowerShell embutido

O `.bat` é um *poliglota*: a parte de cima é Batch e, depois do marcador `#PS-START`, vem o PowerShell.

1. **Elevação:** `fltmc` só funciona como administrador. Se falhar, o script se reabre com `Start-Process -Verb RunAs` (UAC).
2. **Extração:** o PowerShell lê o próprio `.bat`, recorta tudo a partir de `#PS-START` e grava em `%TEMP%\alertscriber.ps1` (UTF-8 com BOM, para manter os acentos).
3. **Execução:** roda o `.ps1` com `-STA` (exigido pelo Windows Forms e pela área de transferência) e `-WindowStyle Hidden`, para não deixar um console aberto. Se der erro, mostra um `MessageBox` e grava um log em `%TEMP%`.

Assim, a ferramenta é distribuída como um único arquivo, sem instalador e sem depender da *execution policy* do usuário.

## 2. Extração dos campos (regex)

| Campo | Regex | Observação |
|---|---|---|
| Assinatura | `Rule name:[ \t]*(?:\r?\n[ \t]*)?([^\r\n]+)` | Valor na mesma linha ou na de baixo |
| Origem | `\(src\)\s*([0-9a-fA-F\.:]+)` | IPv4/IPv6, sem o país entre parênteses |
| Destino | `^\s*(\S+\s+\d{1,3}(?:\.\d{1,3}){3})\s*$` | Linha "host IP"; se não houver, usa `(interestedHost)` + `(dst)` |
| Porta | `\(dpt\)\s*(\d+)` | |
| Ação do evento | `\(act\)[ \t]*([^\r\n]+)` | Usada no aviso de act ≠ Reset |

`DadosCompletos()` exige `Rule name`, `(src)`, `(dpt)` e `(dst)`. Quando os dados colados estão completos, o assistente avança sozinho.

## 3. Validações

- **Formato da workbench:** `^WB-\d{5}-\d{8}-\d{5}$`.
- **Workbench duplicada:** procura nos alertas da sessão e no relatório carregado.
- **IP de origem repetido:** a workbench não é anotada e fica bloqueada na sessão, com a mensagem indicando onde o IP já aparece.
- **Relatório carregado:** antes de aceitar, `DuplicadosNaBase()` rejeita TXT com workbench ou IP repetidos.
- **act ≠ Reset:** painel vermelho na tela de ação e linha vermelha na lista, porque a conexão pode não ter sido resetada.

## 4. Continuar um relatório existente

`ConverterBase()` lê, com regex, os blocos de um relatório gerado pelo programa e converte cada um em um alerta editável. Para editar esses alertas pelas telas normais, `BrutoSintetico()` recria um texto cru equivalente.

O programa também reconstrói o relatório e compara com o original, ignorando espaços. Se houver texto fora do padrão, como anotações manuais, o usuário escolhe entre:

- **converter**, editando os alertas, mas perdendo o texto livre;
- **manter o texto original** e só acrescentar os alertas novos.

## Captura pelo navegador

### O bookmarklet

O favorito é um `javascript:` que roda **na página da workbench**, com as permissões da própria página:

1. **Coleta o texto visível:**
   - `document.body.innerText`;
   - percorre os `iframe`/`frame` **do mesmo site** (`contentDocument`);
   - entra nos **shadow roots** (`element.shadowRoot`), recursivamente, porque o console usa Web Components e parte do texto fica no shadow DOM.

   Um `Set` evita visitar o mesmo documento duas vezes.
2. **Identifica a workbench:** procura `WB-\d{5}-\d{8}-\d{5}` no título da aba e depois na URL.
3. **Monta o payload:**
   ```
   @@ALERTSCRIBER@@
   WB:WB-12345-20260101-00001
   <texto da página>
   ```
   O marcador `@@ALERTSCRIBER@@` mostra ao programa que o conteúdo veio do favorito.
4. **Copia para a área de transferência:**
   - `navigator.clipboard.writeText()` quando a página é *secure context* (HTTPS);
   - se não for, cria um `textarea` invisível e usa `document.execCommand('copy')`.
5. **Dá retorno visual:** acrescenta `✓` ao título da aba e mostra um aviso por 2 segundos ("✓ Enviado ao AlertScriber").

Nada é instalado no navegador e nenhum dado sai da máquina: a única "ponte" é a área de transferência local.

### O monitor da área de transferência

- Um `System.Windows.Forms.Timer` roda a cada **500 ms**.
- Para não ler a área de transferência à toa, usa `GetClipboardSequenceNumber()` do `user32.dll` (via `Add-Type` com C#/P/Invoke). O conteúdo só é lido quando esse número muda. Se o P/Invoke falhar, compara o texto com o último lido.
- Ao ligar a captura, o conteúdo que já estava copiado é ignorado.
- Com uma caixa de diálogo aberta, a captura espera.
- A captura é processada quando:
  - o texto começa com `@@ALERTSCRIBER@@` (veio do favorito); ou
  - contém `Rule name` e um `WB-...` (veio de `Ctrl+A`/`Ctrl+C` da página), exceto na etapa de colar dados manualmente.

### Processamento da captura

1. Separa a workbench e o corpo do texto. Se a página tiver mais de uma workbench, pede para abrir só o detalhe desejado.
2. Valida o formato, a workbench duplicada e a workbench bloqueada na sessão.
3. `RecortarDestaque()` recorta da página inteira só o bloco do alerta: da linha anterior a `Rule name:` até `(dst)`.
4. Se faltar algum campo, abre a tela **Dados** com o texto capturado para conferência.
5. Confere se o IP de origem é repetido.
6. Sugere a ação: a primeira ação padrão ou, se o IP de origem for **privado**, a ação "conexão interna".
7. Coloca a captura na **fila**. Se nada estiver em andamento, abre a tela **Ação tomada**; se houver, só avisa por notificação do Windows (balão + som), útil com o navegador em primeiro plano.

## 5. Detecção de IP interno

`IpPrivado()` usa `System.Net.IPAddress` e considera internos:

- **IPv4:** `10/8`, `172.16/12`, `192.168/16`, `127/8`, `0/8`, `169.254/16` (link-local), `100.64/10` (CGNAT), `224+` (multicast/reservado);
- **IPv6:** loopback, link-local, site-local, multicast e `fc00::/7` (ULA).

## 6. VirusTotal

- **Endpoint:** `GET https://www.virustotal.com/api/v3/ip_addresses/{ip}`, com o cabeçalho `x-apikey`.
- **Assíncrono sem travar a interface:** `HttpClient.SendAsync()`, conferido por um timer de 500 ms (`TickVT`).
- **Ritmo:** fila com intervalo configurável (padrão 15 s, o limite da API gratuita, de 4 por minuto).
- **Respostas:**
  - `200`: lê `last_analysis_stats` (com *fallback* por regex se o JSON falhar) e país/ASN;
  - `404`: marca como "sem registro";
  - `401`/`403`: chave recusada, para a consulta;
  - `429`: pausa 60 s e para depois de 3 seguidos (cota diária).
- **Cache:** `vt_cache.json`, válido por 24 h e limpo depois de 7 dias.
- **Regra:** `Bloquear = malicious >= limiar` (padrão 1). A marcação manual na grade tem prioridade.
- **Chave:** `ConvertTo-SecureString` + `ConvertFrom-SecureString` (DPAPI, atrelada ao usuário do Windows).
- **Proxy:** `DefaultWebProxy.Credentials = DefaultNetworkCredentials`.

## 7. Lista de bloqueio

- **Destinos:** `deep1`, `deep2`, `som1` e `som2` (Deep Security e SOM, em dois ambientes).
- **Fluxo:** copiar (`→` aguardando) e depois confirmar (`✓` bloqueado). Desfazer descarta a cópia pendente ou o último lote confirmado.
- **SOM:** lotes de até 10 IPs antes de confirmar.
- **Persistência:** `bloqueios.json` guarda o IP, o destino e a data, e mantém os registros por 90 dias.
- **Atalhos globais:** `RegisterHotKey` (C# `NativeWindow`):
  - `Ctrl+Alt+B` copia o próximo IP da aba aberta;
  - `Ctrl+Alt+M` marca como bloqueado.

  Os dois funcionam com o console do Trend Micro em primeiro plano.

## 8. Interface

- Windows Forms com paleta no estilo Windows 11 (tema claro).
- *Stepper* desenhado com GDI+ (`Graphics.FillEllipse` e `DrawString`, com antialiasing), em que é possível clicar nas etapas já concluídas.
- `ListBox` *owner-drawn* para destacar em vermelho os alertas com act ≠ Reset.
- Menu de contexto de copiar/colar e `Ctrl+A` em todas as caixas de texto.
- Posição e tamanho da janela salvos entre execuções.
- **Saída protegida:** confirmação dupla ao fechar com alertas que ainda não entraram no relatório.
