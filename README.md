# AlertScriber

**Triagem e documentação automática de alertas do Trend Micro Vision One.** Capture, valide, documente e bloqueie: tudo em uma janela.

O **AlertScriber** é uma ferramenta desktop para Windows que automatiza a triagem e a documentação de **alertas** do **Trend Micro Vision One** em rotinas de SOC.

Ela lê o alerta direto da página da workbench, extrai origem, destino, porta e assinatura, monta o relatório no padrão da equipe e gera a lista de IPs para bloqueio no **Deep Security** e no **Suspicious Object Management (SOM)**, já com a reputação consultada no **VirusTotal**.

**Resultado:** redução de cerca de **90%** no tempo de documentação dos alertas.

## Compatibilidade

| Plataforma | Uso no AlertScriber |
|---|---|
| **Trend Micro Vision One (XDR)** | Origem dos alertas: lê as workbenches de alertas (`WB-...`) com os campos `Rule name`, `src`, `dst`, `dpt` e `act` |
| **Trend Micro Deep Security** / Workload Security | Destino de bloqueio: listas de IPs em bloco ou um por um, com a workbench como comentário |
| **Trend Micro Suspicious Object Management (SOM)** | Destino de bloqueio: IPs um por vez, em lotes de até 10 |
| **VirusTotal (API v3)** | Reputação dos IPs públicos antes do bloqueio |
| **Google Chrome / Microsoft Edge** | Captura pelo favorito (bookmarklet) |
| **Windows 10 / 11** | Sistema operacional (PowerShell 5.1, já instalado) |

> Feito em **PowerShell + Windows Forms**, distribuído como um único `.bat`. Não precisa instalar nada.

---

## Sumário

- [Compatibilidade](#compatibilidade)
- [O problema](#o-problema)
- [O que a ferramenta faz](#o-que-a-ferramenta-faz)
- [Telas](#telas)
- [Como usar](#como-usar)
- [Captura pelo navegador (bookmarklet)](#captura-pelo-navegador-bookmarklet)
- [Lista de bloqueio e VirusTotal](#lista-de-bloqueio-e-virustotal)
- [Segurança e privacidade](#segurança-e-privacidade)
- [Arquivos gerados](#arquivos-gerados)
- [Requisitos](#requisitos)
- [Documentação técnica](#documentação-técnica)

---

## O problema

Na triagem de alertas, cada workbench precisava ser documentada à mão:

1. abrir a workbench no Vision One;
2. copiar o número da workbench;
3. procurar no texto o IP de origem, o destino, a porta e a assinatura;
4. escrever tudo no formato do relatório;
5. checar a reputação do IP e montar a lista de bloqueio para cada console e cada ambiente.

Era um trabalho repetitivo, lento e sujeito a erro: IP copiado errado, workbench duplicada ou um alerta que não foi resetado passando despercebido.

## O que a ferramenta faz

| Recurso | Descrição |
|---|---|
| **Extração automática** | Regex extrai assinatura (`Rule name`), origem (`src`), destino (`dst` / host), porta (`dpt`) e ação do evento (`act`). |
| **Captura pelo navegador** | Um favorito (bookmarklet) envia a página da workbench para o programa pela área de transferência, sem precisar copiar e colar. |
| **Fluxo guiado** | Assistente em 4 etapas: Workbench → Dados → Ação → Relatório. |
| **Validações** | Formato da workbench (`WB-00000-AAAAMMDD-00000`), workbench duplicada e IP de origem repetido no mesmo relatório. |
| **Alerta de `act` ≠ Reset** | Destaca em vermelho os eventos em que a conexão **pode não ter sido resetada**. |
| **IP interno** | IPs privados (RFC 1918, CGNAT, link-local, loopback, ULA IPv6) recebem automaticamente a ação "conexão interna". |
| **Ações padrão** | Lista de ações reutilizáveis, editável e salva em JSON. |
| **Relatório** | Copiado automaticamente para a área de transferência e salvo em TXT. Dá para continuar um relatório já existente, abrindo o TXT ou colando o texto. |
| **VirusTotal (API v3)** | Consulta a reputação dos IPs públicos com fila, intervalo configurável, tratamento de HTTP 429 e cache de 24 h. |
| **Lista de bloqueio** | Separa os IPs por destino (Deep Security e SOM, em dois ambientes), controla o que já foi bloqueado e permite desfazer. |
| **Atalhos globais** | `Ctrl+Alt+B` copia o próximo IP e `Ctrl+Alt+M` marca como bloqueado, sem sair do console. |

## Telas

> Prints com dados fictícios serão adicionados em `docs/img/`.

Fluxo do assistente: **Workbench → Dados → Ação → Relatório**, além da janela **Lista de bloqueio** (VirusTotal + Deep Security / SOM).

## Como usar

1. Baixe `src/AlertScriber.bat` e dê dois cliques.
   - O programa pede elevação (UAC) e abre a janela.
2. Escolha **Novo relatório**, **Abrir TXT...** ou **Colar texto do relatório**.
3. Para cada alerta:
   - **Workbench:** cole o número (o botão *Colar* encontra o padrão `WB-...` no texto copiado);
   - **Dados:** cole o texto do alerta. Se os dados estiverem completos, o programa avança sozinho;
   - **Ação:** confira os dados extraídos e escolha a ação.
4. Clique em **Gerar relatório**. O texto vai para a área de transferência e, a partir de 2 alertas, também é salvo em `Alertas_AAAA-MM-DD_HHMM.txt` na Área de Trabalho.

### Formato de saída

```
Relatório de Alertas

WB-12345-20260101-00001
Origem (Source): 203.0.113.10
Destino (Destination): servidor.exemplo 10.0.0.1
Porta de Destino: 443
Assinatura: 1000000 - Exemplo de assinatura de exploração
Ação: Bloqueio do ip + conexão resetada
--------------------------------------------
```

Um exemplo de entrada está em [`docs/exemplo_alerta.txt`](docs/exemplo_alerta.txt).

## Captura pelo navegador (bookmarklet)

Em vez de copiar e colar, um **favorito do navegador** lê a página da workbench e envia os dados para o programa.

1. No programa, abra **Captura → Instalar favorito de captura** e clique em **Copiar favorito**.
2. No Chrome/Edge, crie um favorito chamado `Capturar WB` e cole o código no campo URL.
3. Com a captura ligada (ela já começa ligada), abra cada workbench e clique no favorito.
4. A aba ganha um `✓` no título, e o alerta aparece na tela **Ação tomada** com a ação sugerida. Se já houver um alerta em andamento, a captura entra numa fila.

Sem favorito, `Ctrl+A` e `Ctrl+C` na página da workbench também funcionam.

Os detalhes do funcionamento estão em [docs/COMO_FUNCIONA.md](docs/COMO_FUNCIONA.md#captura-pelo-navegador).

## Lista de bloqueio e VirusTotal

- Reúne os IPs de origem únicos do relatório, ignorando os internos.
- Consulta o VirusTotal e marca como **Bloquear** os IPs com detecções maliciosas acima do limite escolhido (padrão: 1).
- Tem uma aba para cada destino: **Deep Security** e **SOM**, em dois ambientes ("business"), com nomes configuráveis.
  - **Deep Security:** copia o bloco de pendentes ou um IP por vez, com a workbench opcional como comentário `#`.
  - **SOM:** copia um IP por vez, em lotes de até 10, antes de confirmar.
- O status de cada IP fica salvo (`✓` bloqueado, `→` copiado aguardando confirmação, `·` pendente) por 90 dias.

## Segurança e privacidade

- A **chave da API do VirusTotal** é salva criptografada com **DPAPI** (`ConvertFrom-SecureString`) e só pode ser lida pelo mesmo usuário do Windows.
- O bookmarklet **não instala extensão** e não envia nada para a internet: ele só copia o texto da página para a área de transferência local.
- Somente IPs **públicos** são enviados ao VirusTotal.
- Usa o proxy do sistema com as credenciais do usuário logado, o que é compatível com proxy corporativo.
- Este repositório **não contém dados reais**: workbenches, IPs e hosts dos exemplos são fictícios. Os IPs usam as faixas de documentação da RFC 5737.

## Arquivos gerados

| Arquivo | Local | Conteúdo |
|---|---|---|
| `alertscriber_config.json` | Ao lado do `.bat` (ou `%APPDATA%\AlertScriber`) | Ações padrão, janela, nomes dos business, configuração do VT (chave criptografada) |
| `vt_cache.json` | `%APPDATA%\AlertScriber` | Cache das consultas ao VT (7 dias; válido para uso por 24 h) |
| `bloqueios.json` | `%APPDATA%\AlertScriber` | Registro de bloqueios confirmados (90 dias) |
| `Alertas_*.txt` | Área de Trabalho | Relatórios gerados |
| `alertscriber_*.log/.txt` | `%TEMP%` | Logs de erro e texto da última captura (diagnóstico) |

## Requisitos

- Windows 10/11
- Windows PowerShell 5.1 (já vem no Windows)
- Permissão de administrador (o programa pede elevação ao abrir)
- Opcional: chave de API do VirusTotal (a gratuita funciona, com 4 consultas por minuto)

## Documentação técnica

Arquitetura, regex de extração, fluxo do bookmarklet, monitor da área de transferência e fila do VirusTotal estão em **[docs/COMO_FUNCIONA.md](docs/COMO_FUNCIONA.md)**.

## Tecnologias

`PowerShell` · `Windows Forms` · `C# (P/Invoke user32.dll)` · `JavaScript (bookmarklet)` · `Regex` · `VirusTotal API v3` · `DPAPI` · `JSON`

## Autor

**Vitor Horikawa**: Analista de Segurança da Informação (SOC), em transição para Pentest.
[LinkedIn](https://www.linkedin.com/in/vitormoriyah/)

## Licença

[MIT](LICENSE)
