# KRONOS CORE — Telemetry Dataset

[English](#english) | [Português](#portugues)

<a id="english"></a>

## English

Operational telemetry dataset from [KRONOS CORE](https://github.com/carmipa/kronos), an anime subtitle translation pipeline that runs local LLM inference through LM Studio.

Source translator project: [carmipa/kronos](https://github.com/carmipa/kronos)

This repository is meant to expose reproducible performance and pipeline metrics, not subtitle content. Each commit is a dataset snapshot; the Git history is the public timeline.

### Repository Layout

```text
├── README.md
├── LICENSE
└── metrics/
    ├── kronos-telemetria-dataset.json     # snapshot (latest state per episode)
    ├── kronos-telemetria-execucoes.jsonl  # append-only archive, one line per run
    ├── kronos-karaoke-execucoes.jsonl     # append-only, one line per karaoke subtitle file
    ├── kronos-ocr-execucoes.jsonl         # append-only, one line per image subtitle file converted
    ├── kronos-ocr-revisoes.jsonl          # append-only, one line per saved review of those subtitles
    ├── kronos-midias.jsonl                # append-only, technical sheet of each analyzed video
    ├── identificador.json                 # check value of the anonymous-code key (never the key)
    ├── fatias/                            # append-only, every operation, one file per module
    └── csv/                               # same data, tabular
        ├── kronos-resumo.csv
        ├── kronos-ambiente-execucao.csv
        ├── kronos-traducoes-llm.csv
        ├── kronos-operacoes.csv
        ├── kronos-execucoes.csv
        ├── kronos-avisos.csv
        ├── kronos-pendencias.csv
        ├── kronos-midias.csv
        ├── kronos-midias-audios.csv
        ├── kronos-midias-legendas.csv
        ├── kronos-karaoke.csv
        ├── kronos-karaoke-avisos.csv
        ├── kronos-ocr.csv
        └── kronos-ocr-revisoes.csv
```

### CSV Files

Every metric published as JSON is also published as CSV, generated from the **same
in-memory node** — the two formats cannot drift apart.

- **Encoding** UTF-8, no BOM · **separator** `,` · **quoting** RFC 4180 (embedded quotes
  doubled) · **line ending** LF.
- Real line breaks inside a field are written as the two-character text `
`, so one
  physical line is always one record.
- **Joining tables.** `idMidia` is the same in every table for everything that came from one video:
  its technical sheet, its translations, its karaoke and its OCR. `idArquivo` is one file. A run is
  `registradoEm` + `idArquivo`.
- `kronos-avisos.csv` is tidy data: **one row per warning reason in each run**, with `quantidade`.
  `tipo` is a closed code, such as `TAGS_CORROMPIDAS` (the model broke the formatting tags) or
  `ECO_DO_ORIGINAL` (the model returned the source text). It **counts warnings, not failures**: one
  line could raise two of them.
- `kronos-pendencias.csv` counts the **lines left untranslated**, each one once, by category, root
  cause, `etapa` (the step that caught it) and `tentativas` (attempts made). To measure failures, use
  this table, and never add it to `kronos-avisos.csv`. An empty `etapa` means a run recorded before
  2026-12-28, when the cause was inferred from the warning text.
- `kronos-midias.csv` is the **technical sheet** of each analyzed video: container, codec, bit depth,
  resolution, aspect ratio, frame rate, duration, size and bitrate, with one table for the audio
  tracks and one for the subtitle tracks. Duration is rounded to the minute, and size and bitrate to
  two significant digits, on purpose: exact values would identify the file. The same `idMidia` can
  appear more than once; the latest row is the valid one.
- `resolucaoDeclarada` and `codecDeclarado` are what the file name claimed; `kronos-midias.csv` is what
  was measured. `temporada` and `episodio` come from the file name too, and are empty when it was
  ambiguous.
- `kronos-karaoke.csv` is the **song-lyric pipeline**, one row per subtitle FILE — a
  different unit from the dialogue tables, because one karaoke run sweeps a whole folder.
  `desfechoArquivo` has three values on purpose: `TRADUZIDO`, `FALHOU` and `NAO_ALCANCADO`
  (the run died before reaching any file). Its own counters — `preservadasOriginalJapones`,
  `efeitosKfxPreservados`, `acentosRepostos`, `entradasCacheDescartadas` — do not exist in
  the dialogue schema. `kronos-karaoke-avisos.csv` is its tidy warning table, joinable by
  `registradoEm` + `idArquivo`.
- In `kronos-karaoke.csv`, `traduzidas` and `reaproveitadasCache` count **lines, by where the
  lyric came from**, not calls to the model. **The meaning changed on 2026-12-16**: a
  repeated line, or the same lyric in another layer, now counts as the lyric it came from;
  before that date it always counted as `traduzidas`, even when the lyric came from the
  cache. Older rows were not rewritten: do not compare the two columns across that date.
  Their sum means the same on both sides.
- In `kronos-karaoke.csv`, `origemDoRegistro` tells you **which fields of a row mean anything**.
  `EXECUCAO` rows were measured by a live run and every field is populated.
  `MANIFESTO_HISTORICO` rows were rebuilt from audit manifests written before those
  fields existed, so `statusExecucao`, `estadoDicionario`, `acentosRepostos` and
  `entradasCacheDescartadas` come back empty **because nothing measured them** — not
  because the value was zero. Filter on this column instead of guessing.
- `kronos-operacoes.csv` is **every operation ever published**, one row each, with the file of `fatias/`
  it comes from (`fatia`) and one column per counter. An empty counter was not reported by that
  operation; `0` was reported as zero.
- In `kronos-operacoes.csv` and `kronos-execucoes.csv`, `origemDoRegistro` tells where the row came from:
  `EXECUCAO` is the normal record. `FOTO_ANTIGA` was recovered on 2026-12-29 from the July to October
  2026 snapshots, which kept fewer fields: what they did not have is **empty**, never `0` or `false`.
  Recovered translations only have the number of warnings, not the reasons, and are absent from
  `kronos-avisos.csv` and `kronos-pendencias.csv`. Their `obra` was taken from another run of the same
  file, and is empty when there is none or when the runs disagree. `TESTE_AUTOMATICO` is a recovered operation proven to
  come from the program's own automated tests: leave it out of any statistic. Some `FOTO_ANTIGA`
  operations may be tests too, because most snapshots did not keep enough to tell. For strict
  measurements use only `EXECUCAO`.
- `kronos-ocr.csv` is the **image subtitle reader**: Blu-ray (PGS) and DVD (VobSub) subtitles, which
  are drawings, turned into text by OCR. One row per file. `desfecho` is `CONCLUIDA` (finished),
  `COM_PENDENCIA` (finished, with lines waiting for a person), `FALHOU` (failed) or `NAO_ALCANCADA`
  (not converted: the run stopped first, or someone had already edited that subtitle). `causa` is the
  reason code when no subtitle came out.
- `versao` is the commit of the program that produced the row (`-alterado` = it had local changes) and
  `rodada` is one request made by the operator: every row of the same batch has the same code. Both are
  empty in rows written before 2026-12-28. Compare versions by grouping on `versao`.
- In `kronos-ocr.csv`, **empty is not zero**. Empty means nobody measured it: a file that failed
  before being read has no `falas`, and the first conversions, of 2026-12-22, did not count
  `consertoApostrofo` and `consertoDigito`. `0` means it was measured and there was none.
- `falasComDuvida` and `falasConsertadas` count **lines**. The `duvida…` and `conserto…` columns count
  **reasons**, and one line can have more than one, so they do not add up to the number of lines.
- `kronos-ocr-revisoes.csv` has one row per **saved review** of those lines: how many had their text
  changed (`textoMudado`), were confirmed as they were (`confirmadasSemMudar`) or were not speech at
  all (`naoEramFala`). `idArquivo` links it to the conversion, and is empty when the file could not
  be read.

Opening in Excel: import as UTF-8 / comma-separated instead of double-clicking, otherwise
accented characters and comma-bearing titles are misread.

### Data Format

The dataset uses a custom UTF-8 JSON format with `versaoFormato` for schema evolution.

#### `ambienteExecucao`

Safe execution-environment metadata for benchmark context.

| Field | Meaning |
|-------|---------|
| `cpu` | Public CPU name |
| `gpuPrincipal` | Dedicated GPU selected automatically from the current machine |
| `gpusDetectadas` | All GPUs reported by the current operating system/driver |
| `ramTotalGb` | Rounded total physical RAM in GB |
| `sistemaOperacional` / `arquitetura` | Runtime platform, without username, hostname, paths, IPs or device IDs |
| `hardwareColetadoAutomaticamente` | Whether the values were collected automatically from the local system |

#### `resumo`

Aggregate metrics.

| Field | Meaning |
|-------|---------|
| `totalEpisodiosTraduzidos` | Episodes processed by the LLM translation pipeline |
| `totalLinhasTraduzidas` | Subtitle dialogue lines translated |
| `tempoMedioPorLinhaMs` | Average translation latency per dialogue line |
| `totalFalasReaproveitadasDoCache` | Dialogue lines resolved from persistent cache without another LLM call |
| `alucinacoesLlmPrevenidas` | LLM responses rejected by anti-hallucination guards |
| `respostasTraducaoRejeitadas` | Invalid model attempts rejected before persistence |
| `falhasTraducaoRecuperadas` | Lines recovered by a later validated retry |
| `fallbacksTraducaoMantidos` | Distinct lines still pending after retry exhaustion |
| `arquivosRenomeados` | Files normalized by the rename module |
| `totalOperacoesRegistradas` | Recorded pipeline operations across modules |

#### `traducoesLlm[]`

Per-episode LLM translation metrics.

| Field | Meaning |
|-------|---------|
| `idArquivo` / `idMidia` | Anonymous codes of the subtitle file and of the video it came from |
| `obra` / `temporada` / `episodio` / `faixa` | Work, season, episode and track |
| `modeloLlm` | Local model id reported by LM Studio |
| `totalLinhas` / `falasTraduzidas` / `falasDoCache` | Workload and translation source |
| `tempoTotalMs` | Total episode translation duration |
| `falasItalicoRemovido` | Lines whose italic was stripped by the italic rule (null = not measured) |
| `falasItalicoPreservado` | Lines the rule ABSTAINED from: italic inherited from the `Style:` header |
| `falasMolduraReancorada` | Lines where the PIPELINE moved the formatting frame back to the line edge after the model moved it (null = not measured) |
| `falasTagMeioReordenada` | Lines with a mid-line tag that came back in another order, which the re-anchoring does not reach (null = not measured) |
| `falasNumeralCurtoLiberado` | Heavily typeset lines whose visible text is a three-letter English cardinal (one, two, six, ten), sent to translation as an exception to the short-sign rule (null = not measured) |
| `falasLetreiroCurtoBloqueado` | Heavily typeset lines with up to 3 visible characters that the short-sign rule still keeps in the source language (null = not measured) |
| `versao` / `rodada` | Program commit and operator request that produced the row (null = before 2026-12-28) |
| `quantidadeAvisos` | Count of quality warnings, without warning text |
| `registradoEm` | UTC ISO-8601 timestamp |

#### `operacoes[]`

Generic pipeline-operation metrics: `tipo`, `tempoTotalMs`, `arquivosProcessados`, `itensDetectados`, `itensCorrigidos`, `registradoEm`. This list only has the latest operations of the machine that published; the files under `fatias/` have all of them, plus `medidas`, the counters each kind of operation reports.

This covers remuxing, subtitle extraction, lore/review steps, karaoke processing, file renaming and audits.

### Privacy And Anonymization

This dataset does not publish local machine paths, usernames, hostnames, IP addresses, MAC addresses, serial numbers, device identifiers, credentials, tokens or API keys.

It does not publish subtitle text or song lyrics either, nor file names, folder names, release groups or
exact file fingerprints. Each warning becomes a reason code and a count. Files are identified by
`idArquivo` and `idMidia`, codes computed with HMAC-SHA256 and a key that never leaves the author's
machines: they tell that two rows are about the same file, not which file it is.

What identifies a row is the title of the work, season and episode, the local LLM model id and the
CPU, GPU, RAM and operating system needed to read the timings. Before each publication an automatic
check reads every file under `metrics/` and refuses to publish if it finds a file name, a path, an
address, subtitle markup or a fingerprint.

Format 3 (2026-12-28) introduced these rules; earlier snapshots followed other ones.

### Generation

The dataset is generated from the KRONOS CORE Telemetry panel through the **Publicar Dataset** button. KRONOS sanitizes the accumulated telemetry, writes `metrics/kronos-telemetria-dataset.json`, commits the snapshot and pushes it to this repository.

### License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE): free use, including commercial
use, as long as you credit the author, link the license and say if you changed the data. Suggested credit:

> KRONOS CORE Telemetry Dataset, by Paulo André Carminati, https://github.com/carmipa/kronos-anime-translation-telemetry-dataset, CC BY 4.0.

Copies obtained before 2026-12-28 keep the MIT license they came with.

<a id="portugues"></a>

## Português

Dataset de telemetria operacional do [KRONOS CORE](https://github.com/carmipa/kronos), uma esteira de tradução de legendas de anime que executa inferência LLM local via LM Studio.

Projeto do tradutor: [carmipa/kronos](https://github.com/carmipa/kronos)

Este repositório existe para expor métricas reprodutíveis de performance e pipeline, não conteúdo de legendas. Cada commit é um snapshot do dataset; o histórico Git é a linha do tempo pública.

### Estrutura Do Repositório

```text
├── README.md
├── LICENSE
└── metrics/
    ├── kronos-telemetria-dataset.json     # foto (último estado por episódio)
    ├── kronos-telemetria-execucoes.jsonl  # acervo append-only, uma linha por execução
    ├── kronos-karaoke-execucoes.jsonl     # append-only, uma linha por arquivo de karaokê
    ├── kronos-ocr-execucoes.jsonl         # append-only, uma linha por legenda em imagem convertida
    ├── kronos-ocr-revisoes.jsonl          # append-only, uma linha por revisão salva dessas legendas
    ├── kronos-midias.jsonl                # append-only, ficha técnica de cada vídeo analisado
    ├── identificador.json                 # conferência da chave dos códigos anônimos (nunca a chave)
    ├── fatias/                            # append-only, todas as operações, um arquivo por módulo
    └── csv/                               # os mesmos dados, em tabela
        ├── kronos-resumo.csv
        ├── kronos-ambiente-execucao.csv
        ├── kronos-traducoes-llm.csv
        ├── kronos-operacoes.csv
        ├── kronos-execucoes.csv
        ├── kronos-avisos.csv
        ├── kronos-pendencias.csv
        ├── kronos-midias.csv
        ├── kronos-midias-audios.csv
        ├── kronos-midias-legendas.csv
        ├── kronos-karaoke.csv
        ├── kronos-karaoke-avisos.csv
        ├── kronos-ocr.csv
        └── kronos-ocr-revisoes.csv
```

### Arquivos CSV

Toda métrica publicada em JSON é publicada também em CSV, gerada a partir do **mesmo nó em
memória** — os dois formatos não têm como divergir.

- **Codificação** UTF-8 sem BOM · **separador** `,` · **aspas** RFC 4180 (aspas internas
  duplicadas) · **fim de linha** LF.
- Quebra de linha real dentro de campo é gravada como o texto `
` de dois caracteres, para
  uma linha física ser sempre um registro.
- **Como ligar as tabelas.** `idMidia` é o mesmo em todas as tabelas para tudo o que veio de um
  vídeo: a ficha técnica, as traduções, o karaokê e o OCR dele. `idArquivo` é um arquivo. Uma
  execução é `registradoEm` + `idArquivo`.
- `kronos-avisos.csv` é tidy data: **uma linha por motivo de aviso em cada execução**, com
  `quantidade`. `tipo` é um código fechado, como `TAGS_CORROMPIDAS` (o modelo estragou as tags de
  formatação) ou `ECO_DO_ORIGINAL` (o modelo devolveu o texto de origem). Ela **conta avisos, não
  falhas**: a mesma fala podia gerar dois.
- `kronos-pendencias.csv` conta as **falas que ficaram sem tradução**, cada uma uma vez, por
  categoria, causa, `etapa` (a que percebeu a falha) e `tentativas`. Para medir falhas, use esta
  tabela, e nunca a some com `kronos-avisos.csv`. `etapa` vazia é execução anterior a 28/12/2026,
  quando a causa era deduzida do texto do aviso.
- `kronos-midias.csv` é a **ficha técnica** de cada vídeo analisado: contêiner, codec, profundidade de
  bits, resolução, proporção, quadros por segundo, duração, tamanho e taxa, com uma tabela para as
  faixas de áudio e outra para as de legenda. A duração vai em minutos inteiros, e tamanho e taxa com
  dois algarismos significativos, de propósito: os valores exatos identificariam o arquivo. O mesmo
  `idMidia` pode aparecer mais de uma vez; vale a linha mais recente.
- `resolucaoDeclarada` e `codecDeclarado` são o que o nome do arquivo dizia; `kronos-midias.csv` é o
  que foi medido. `temporada` e `episodio` também vêm do nome, e ficam vazios quando ele era ambíguo.
- `kronos-karaoke.csv` é o pipeline de **letra de música**, uma linha por ARQUIVO de
  legenda — unidade diferente das tabelas de diálogo, porque uma execução de karaokê varre
  a pasta inteira. `desfechoArquivo` tem três valores de propósito: `TRADUZIDO`, `FALHOU` e
  `NAO_ALCANCADO` (a execução morreu antes de alcançar arquivo nenhum). Os contadores
  próprios dela — `preservadasOriginalJapones`, `efeitosKfxPreservados`, `acentosRepostos`,
  `entradasCacheDescartadas` — não existem no schema do diálogo.
  `kronos-karaoke-avisos.csv` é a tabela tidy de avisos dela, ligada por
  `registradoEm` + `idArquivo`.
- Em `kronos-karaoke.csv`, `traduzidas` e `reaproveitadasCache` contam **linhas, pela origem
  da letra**, e não chamadas ao modelo. **O sentido mudou em 16/12/2026**: a linha repetida,
  ou a mesma letra em outra camada, passou a contar como a letra que a originou; antes
  dessa data contava sempre como `traduzidas`, mesmo com a letra vinda do cache. As linhas
  antigas não foram reescritas: não compare as duas colunas através dessa data. A soma das
  duas significa a mesma coisa dos dois lados.
- Em `kronos-karaoke.csv`, `origemDoRegistro` diz **quais campos da linha significam alguma coisa**.
  Linha `EXECUCAO` foi medida por uma execução ao vivo e tem todos os campos preenchidos.
  Linha `MANIFESTO_HISTORICO` foi reconstruída de manifestos de auditoria escritos antes
  desses campos existirem, então `statusExecucao`, `estadoDicionario`, `acentosRepostos` e
  `entradasCacheDescartadas` voltam vazios **porque nada os mediu** — não porque o valor
  era zero. Filtre por esta coluna em vez de adivinhar.
- `kronos-operacoes.csv` traz **toda operação já publicada**, uma por linha, com o arquivo de `fatias/`
  de onde ela vem (`fatia`) e uma coluna por contador. Contador vazio é o que aquela operação não
  informou; `0` é o que ela informou como zero.
- Em `kronos-operacoes.csv` e `kronos-execucoes.csv`, `origemDoRegistro` diz de onde veio a linha.
  `EXECUCAO` é o registro normal. `FOTO_ANTIGA` foi recuperada em 29/12/2026 dos snapshots de julho a
  outubro de 2026, que guardavam menos campos: o que eles não tinham fica **vazio**, nunca `0` nem
  `false`. A tradução recuperada só tem a quantidade de avisos, sem os motivos, e não aparece em
  `kronos-avisos.csv` nem em `kronos-pendencias.csv`. A `obra` dela veio de outra execução do mesmo
  arquivo, e fica vazia quando não há outra ou quando elas discordam. `TESTE_AUTOMATICO` é operação recuperada com prova
  de que veio dos testes do próprio programa: deixe fora de qualquer estatística. Pode haver teste
  também entre as operações `FOTO_ANTIGA`, porque a maioria dos snapshots não guardou o bastante para
  saber. Para medir com rigor, use só `EXECUCAO`.
- `kronos-ocr.csv` é a **leitura de legendas em imagem**: legenda de Blu-ray (PGS) e de DVD (VobSub), que
  é desenho, virada texto por OCR. Uma linha por arquivo. `desfecho` é `CONCLUIDA`, `COM_PENDENCIA`
  (terminou, com falas esperando uma pessoa), `FALHOU` ou `NAO_ALCANCADA` (não convertido: a rodada
  parou antes, ou alguém já tinha editado aquela legenda). `causa` é o código do motivo quando não
  saiu legenda.
- `versao` é o commit do programa que produziu a linha (`-alterado` = tinha mudança local) e `rodada` é
  um pedido de quem opera: todas as linhas do mesmo lote têm o mesmo código. As duas ficam vazias nas
  linhas de antes de 28/12/2026. Para comparar versões, agrupe por `versao`.
- Em `kronos-ocr.csv`, **vazio não é zero**. Vazio quer dizer que ninguém mediu: arquivo que falhou
  antes de ser lido não tem `falas`, e as primeiras conversões, de 22/12/2026, não contavam
  `consertoApostrofo` e `consertoDigito`. `0` quer dizer que foi medido e não havia nenhum.
- `falasComDuvida` e `falasConsertadas` contam **falas**. As colunas `duvida…` e `conserto…` contam
  **motivos**, e uma fala pode ter mais de um: a soma delas não dá o número de falas.
- `kronos-ocr-revisoes.csv` tem uma linha por **revisão salva** dessas falas: quantas tiveram o texto
  mudado (`textoMudado`), foram confirmadas como estavam (`confirmadasSemMudar`) ou nem eram fala
  (`naoEramFala`). `idArquivo` a liga à conversão, e fica vazio quando não deu para ler o arquivo.

Abrindo no Excel: importe como UTF-8 / separado por vírgula em vez de dar duplo clique,
senão acento e título com vírgula saem errados.

### Formato Dos Dados

O dataset usa JSON próprio em UTF-8, com `versaoFormato` para evolução do schema.

#### `ambienteExecucao`

Metadados seguros do ambiente de execução para contextualizar benchmarks.

| Campo | Significado |
|-------|-------------|
| `cpu` | Nome público do processador |
| `gpuPrincipal` | GPU dedicada selecionada automaticamente na máquina atual |
| `gpusDetectadas` | Todas as GPUs reportadas pelo sistema operacional/driver atual |
| `ramTotalGb` | RAM física total arredondada em GB |
| `sistemaOperacional` / `arquitetura` | Plataforma de execução, sem usuário, hostname, caminhos, IPs ou IDs de dispositivo |
| `hardwareColetadoAutomaticamente` | Indica se os valores foram coletados automaticamente do sistema local |

#### `resumo`

Métricas agregadas.

| Campo | Significado |
|-------|-------------|
| `totalEpisodiosTraduzidos` | Episódios processados pelo pipeline de tradução LLM |
| `totalLinhasTraduzidas` | Falas de legenda traduzidas |
| `tempoMedioPorLinhaMs` | Latência média de tradução por fala |
| `totalFalasReaproveitadasDoCache` | Falas resolvidas pelo cache persistente sem nova chamada ao LLM |
| `alucinacoesLlmPrevenidas` | Respostas de LLM rejeitadas pelas guardas anti-alucinação |
| `respostasTraducaoRejeitadas` | Tentativas inválidas rejeitadas antes da persistência |
| `falhasTraducaoRecuperadas` | Falas recuperadas por tentativa posterior validada |
| `fallbacksTraducaoMantidos` | Falas distintas ainda pendentes após esgotar tentativas |
| `arquivosRenomeados` | Arquivos padronizados pelo módulo de renomeação |
| `totalOperacoesRegistradas` | Operações de pipeline registradas entre os módulos |

#### `traducoesLlm[]`

Métricas de tradução LLM por episódio.

| Campo | Significado |
|-------|-------------|
| `idArquivo` / `idMidia` | Códigos anônimos do arquivo de legenda e do vídeo de onde ele veio |
| `obra` / `temporada` / `episodio` / `faixa` | Obra, temporada, episódio e faixa |
| `modeloLlm` | Modelo local usado, conforme id reportado pelo LM Studio |
| `totalLinhas` / `falasTraduzidas` / `falasDoCache` | Volume e origem das traduções |
| `tempoTotalMs` | Duração total da tradução do episódio |
| `falasItalicoRemovido` | Falas de que a regra do itálico tirou a tag (null = não medido) |
| `falasItalicoPreservado` | Falas de que a regra SE ABSTEVE: o itálico vem do `Style:` do cabeçalho |
| `falasMolduraReancorada` | Falas em que o PIPELINE devolveu à borda a moldura de formatação que o modelo moveu (null = não medido) |
| `falasTagMeioReordenada` | Falas com tag no meio que voltaram em outra ordem, onde o re-ancoramento não alcança (null = não medido) |
| `falasNumeralCurtoLiberado` | Falas de letreiro pesado cujo texto visível é numeral inglês de três letras (one, two, six, ten), mandadas à tradução como exceção à regra do texto curto (null = não medido) |
| `falasLetreiroCurtoBloqueado` | Falas de letreiro pesado com até 3 caracteres visíveis que a regra do texto curto ainda mantém no idioma de origem (null = não medido) |
| `versao` / `rodada` | Commit do programa e pedido que produziram a linha (null = antes de 28/12/2026) |
| `quantidadeAvisos` | Contagem de avisos de qualidade, sem texto dos avisos |
| `registradoEm` | Timestamp UTC em ISO-8601 |

#### `operacoes[]`

Métricas genéricas por operação de pipeline: `tipo`, `tempoTotalMs`, `arquivosProcessados`, `itensDetectados`, `itensCorrigidos`, `registradoEm`. Esta lista só tem as últimas operações da máquina que publicou; os arquivos de `fatias/` têm todas, mais `medidas`, os contadores que cada tipo de operação informa.

Cobre remux, extração de legendas, revisões de lore/concordância, karaokê, renomeação de arquivos e auditorias.

### Privacidade E Anonimização

Este dataset não publica caminhos locais da máquina, nomes de usuário, hostnames, endereços IP, endereços MAC, números de série, identificadores de dispositivo, credenciais, tokens ou chaves de API.

Também não publica texto de legenda nem letra de música, nome de arquivo, pasta, grupo ou impressão
digital exata. Cada aviso vira um código de motivo e uma contagem. Os arquivos são identificados por
`idArquivo` e `idMidia`, códigos calculados com HMAC-SHA256 e uma chave que nunca sai das máquinas do
autor: dizem que duas linhas são do mesmo arquivo, e não qual arquivo é.

O que identifica uma linha é o título da obra, a temporada e o episódio, o id do modelo LLM local e o
processador, a GPU, a RAM e o sistema operacional, necessários para interpretar os tempos. Antes de
cada publicação, uma conferência automática lê todos os arquivos de `metrics/` e recusa publicar se
achar nome de arquivo, caminho, endereço, marcação de legenda ou impressão digital.

O formato 3 (28/12/2026) trouxe estas regras; os snapshots anteriores seguiam outras.

### Geração

O dataset é gerado pelo painel de Telemetria do KRONOS CORE através do botão **Publicar Dataset**. O KRONOS sanitiza a telemetria acumulada, escreve `metrics/kronos-telemetria-dataset.json`, commita o snapshot e faz push para este repositório.

### Licença

[Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](LICENSE): uso livre, inclusive comercial,
desde que você dê crédito ao autor, indique a licença e diga se alterou os dados. Crédito sugerido:

> KRONOS CORE Telemetry Dataset, de Paulo André Carminati, https://github.com/carmipa/kronos-anime-translation-telemetry-dataset, CC BY 4.0.

Cópias obtidas antes de 28/12/2026 continuam com a licença MIT que as acompanhava.
