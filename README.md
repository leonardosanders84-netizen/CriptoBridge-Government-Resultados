# CriptoBridge Government · Transferência de arquivos com mTLS pós-quântico

**Leonardo Sanders · Brasil · Resultados de laboratório em Kali Linux**

## Atualização · TCP129

**Um servidor experimental, dois clientes e uma interrupção controlada.** O controlador interrompeu o primeiro cliente após a recepção de 256 MiB e antes da 16ª confirmação. O servidor liberou os 34 contextos da sessão interrompida. Após uma pausa coordenada, a segunda sessão completou 1 GiB no mesmo processo, com igualdade byte a byte e SHA-256. O primeiro arquivo foi classificado como parcial.

| Resultado | Observação |
|---|---|
| TCP126 | Uma transferência de 1 GiB com 63 pares de atualização de chaves. |
| TCP127 | Dois processos servidores independentes transferiram 1 GiB cada, com 64 pontos de sincronização. |
| TCP128 | Execução bloqueada na admissão após erro do provedor. A causa raiz segue aberta. |
| TCP128-R1 | Inicialização sequencial com autotestes preservados. Em seguida, duas transferências simultâneas de 1 GiB no mesmo processo. Vazão agregada de 93,50 MiB/s em uma janela de 2.016 MiB. |
| TCP129 | 68 entradas anteriores preservadas, 96 novas admissões e 48 pares de atualização de chaves após o corte. Liberação de 164/164 contextos. |

**Documentação dos ensaios**

- [Histórico Windows, Linux e TCP até 82](resultados/historico.md) — inclui etapas com documentação parcial.
- [TCP83 a TCP129, bloqueios e revisões](resultados/TCP83-129.md) — memória, persistência, interoperabilidade, concorrência e desconexão.
- [Índice de 53 relatórios privados em CSV](resultados/relatorios.csv) — identificadores SHA-256 registrados nos históricos e nas saídas de laboratório. O índice inclui execuções bloqueadas. Não representa 53 aprovações.

As medições recentes ocorreram em loopback, com dados sintéticos e um adaptador experimental. Os indicadores EVP observados não estabelecem certificação FIPS ou aprovação de produção. A conferência independente dos hashes exige os relatórios originais. Os executáveis, as credenciais, os registros brutos e o código proprietário permanecem privados.

## Marcos anteriores

O CriptoBridge Government transferiu **4 GiB + 1 byte** em cinco sessões TLS 1.3 com autenticação mútua. O receptor reuniu os segmentos e confirmou os 4.294.967.297 bytes. O arquivo recebido coincidiu com o original byte a byte e pelo SHA-256.

Em um ensaio separado, **um único processo servidor Rust concluiu 61 sessões sequenciais em 600,51 segundos**. O executor confirmou 61 arquivos e registrou 122 atualizações bilaterais de chaves.

[Transferências](#transferências-de-arquivos) · [Servidor persistente](#servidor-persistente) · [Recuperação](#recuperação-e-histórico) · [Ensaios de integração](#ensaios-de-integração) · [English summary](#english-summary)

## Perfil e alcance

| Função | Configuração relatada |
|---|---|
| Estabelecimento do segredo | ML-KEM-768 sem grupo híbrido |
| Autenticação mútua | ML-DSA-65 no cliente e no servidor, com certificados temporários de laboratório |
| Proteção dos dados | TLS 1.3 com TLS_AES_256_GCM_SHA384 |
| Transporte | TCP local na série de arquivos e nos lotes 1 e 2. Sockets Unix privados nos lotes 3 e 4 R1 |

As medições de transferência abaixo ocorreram em uma única máquina virtual. A expressão “sem grupo híbrido” descreve o estabelecimento do segredo. O TLS usa AES-256-GCM para cifrar os dados. Os resultados documentam marcos do projeto. A prioridade nacional desta demonstração permanece em aberto.

## Transferências de arquivos

| Ensaio | Bytes recebidos | KeyUpdates bilaterais | Comparação byte a byte |
|---|---:|---:|---|
| FILE1 | 23.087 | 0 | Idênticos |
| FILE2 | 1.048.577 | 2 | Idênticos |
| FILE3 | 10.485.760 | 19 | Idênticos |
| FILE4 | 104.857.600 | 199 | Idênticos |
| FILE5 | 1.073.741.824 | 2.047 | Idênticos |
| FILE6 | 1.073.741.825 | 2.047 | Idênticos |
| FILE6-B | 4.294.967.297 | 8.188 | Idênticos |

FILE2 identifica a segunda carga, executada com o programa que ainda emitia o rótulo FILE1. Os ensaios usaram versões experimentais distintas e não constituem uma série de benchmarks diretamente comparáveis.

**FILE6-C** aparece como referência de integridade nos ensaios posteriores. A carga de 10 GiB fica fora da tabela de transferências confirmadas até a conferência do relatório completo dessa execução.

### FILE6-B · Um byte além de 4 GiB

O primeiro ensaio segmentado enviou 1 GiB e mais um byte em duas sessões. O FILE6-B estendeu o teste a quatro segmentos de 1 GiB e um segmento final de um byte. Esse último segmento verificou a continuidade da escrita a partir do deslocamento 4.294.967.296.

| Indicador | FILE6-B |
|---|---:|
| Sessões mTLS | 5 |
| Confirmações de recebimento | 8.193 |
| Reservas registradas | 16.396 |
| Tempo total do trabalho | 1.357,842 s |

O executor examinou até 64 quadros por sessão. O resumo das cinco negociações registrou ML-KEM-768 e TLS_AES_256_GCM_SHA384. O histórico de reservas ficou restrito ao trabalho. A retomada após interrupção foi avaliada separadamente.

**SHA-256 da origem e do destino**  
`e658f20f3a5ee077b38f12558e749f56e333dd6b2c9341dea106b1bffca8a9ff`

## Servidor persistente

O Lote 3 iniciou processos separados. Para o Lote 4 R1, o projeto manteve o mesmo processo Rust durante 61 transferências sequenciais e criou uma nova thread de trabalho para cada sessão. O controlador mediu os recursos após o término de cada thread.

| Indicador | Lote 4 R1 |
|---|---:|
| Duração observada | 600,510 s |
| Tempo de CPU do servidor | 14,801 s |
| Sessões mTLS e arquivos idênticos | 61/61 |
| Atualizações bilaterais de chaves | 122/122 |
| Encerramentos de threads confirmados pelo servidor | 61/61 |
| Memória residente após a primeira e a última sessão | 12.196 → 12.200 KiB |
| Maior amostra após uma sessão | 12.200 KiB |
| Pico durante a vida do processo | 32.060 KiB |
| Descritores abertos na primeira e na última amostra | 64 → 4 |
| Descritores descontados os canais futuros, início e fim | 4 → 4 |
| Threads observadas após cada encerramento, máximo | 1 |
| Histórico local | 557 anteriores + 488 novas reservas = 1.045 |

Os canais foram preparados antecipadamente. A contagem bruta de descritores caiu conforme o servidor os consumiu. A contagem ajustada teve máximo de quatro. A memória residente aumentou 4 KiB entre a primeira e a última amostra. A janela de dez minutos limita qualquer conclusão sobre vazamentos de longo prazo.

**Histórico da correção.** A primeira execução do Lote 4 terminou incompleta por timeout de prontidão. O log anterior continha o sinal esperado seguido por 12 linhas. A revisão R1 passou a ler cada linha separadamente e reutilizou os três binários conferidos por SHA-256. O resultado acima pertence à R1.

### Baterias automatizadas

| Bateria | Resultado e limite da evidência |
|---|---|
| Lote 1 | Uma transferência de 1.048.579 bytes, 47 duplicatas recusadas e 55 reservas ao final. Em uma cópia privada, o SQLite aceitou um de dois escritores concorrentes. O executor simulou 11 decisões negativas de admissão. Nove relatórios anteriores foram conferidos por hash, sem reexecução. |
| Lote 2 | Dois processos servidores simultâneos, três pontos de sincronização, dois arquivos idênticos e quatro atualizações bilaterais. O teste de limite do SQLite preservou o registro anterior. Quatro interrupções de escrita não publicaram arquivos parciais. O controlador aguardou a confirmação repetida do host antes da entrega. Histórico de 55 para 71. |
| Lote 3 | 31 rodadas em 300,86 s, até duas sessões simultâneas em processos separados. Foram 61 arquivos idênticos, 121 atualizações bilaterais e 486 contextos liberados. O histórico local passou de 71 para 557. |
| Lote 4 R1 | Um processo persistente, uma sessão por vez, com 1.045 reservas na cópia local. A referência externa permaneceu em 71 nos lotes 3 e 4 R1. |

<details>
<summary>Os dez controles do Lote 3</summary>

| Controle | Observação |
|---|---|
| RES-01 | Progressão de uma para duas sessões simultâneas |
| RES-02 | 31 ciclos concluídos em processos separados |
| RES-03 | 31 amostras do controlador e pico de 37.584 KiB por processo servidor na série |
| RES-04 | Contenção de escrita com preservação das 71 linhas |
| RES-05 | Escrita confirmada e banco reaberto após desbloqueio |
| RES-06 | OpenSSL offline aceitou dois controles e rejeitou três usos de certificado por nome ou finalidade |
| RES-07 | O executor recusou 30 admissões excedentes antes de abrir conexão |
| RES-08 | O SQLite descartou uma transação interrompida antes da confirmação |
| RES-09 | As 61 comparações de conteúdo e as 291 referências de integridade conferiram |
| RES-10 | O executor gerou relatório e resumo estruturado |

</details>

## Recuperação e histórico

| Ensaio | Resultado observado |
|---|---|
| FILE7 | Após interrupção forçada do receptor, o controlador descartou 1 MiB parcial e retomou do limite confirmado de 2 MiB. O arquivo final de 4.194.305 bytes coincidiu com a origem. |
| FILE8 | O controlador reiniciou com o supervisor ativo. Recuperou 17 reservas e ignorou um ponto de retomada sem confirmação. O arquivo final coincidiu com a origem. |
| FILE9 | Após reiniciar a VM Kali, o teste conferiu os arquivos salvos e retomou a transferência com nova PKI temporária. O histórico chegou a 31 reservas. |
| FILE10 | Validação offline de retomada com um controle válido e 14 recusas esperadas. Nenhuma tentativa negativa iniciou transferência. |
| FILE11 | Uma referência externa permitiu recusar o estado reconstruído de 17 reservas diante do estado de 31. O controle com a referência antiga teria autorizado a retomada. |
| FILE12 | Três casos negativos sem envio. Um novo trabalho mTLS entregou 1.048.577 bytes idênticos e ampliou o histórico local de 31 para 39. |
| FILE13 | O gravador do host saiu antes da confirmação. A recuperação confirmou a referência 39 e preservou a 31. |
| FILE14 | O sistema recusou 39 duplicatas e entregou 1.048.578 bytes idênticos. O histórico local passou de 39 para 47. |
| FILE15 | Outra interrupção antes da confirmação resultou na recuperação da referência 47 com preservação das referências 31 e 39. |

A referência externa ajuda a identificar divergências nos cenários ensaiados. Os testes não demonstram armazenamento monotônico confiável, proteção completa contra restauração de snapshots, resistência a queda de energia ou prevenção durável de reutilização de chaves.

## Ensaios de integração

<details>
<summary>Resultados da série R24.10-J a R24.10-AG</summary>

| Etapa | Resultado de laboratório |
|---|---|
| J | Seis registros sintéticos, com verificações de sequência, limite de uso e recusa de entradas inválidas. Sem mTLS nessa etapa. |
| K | Duas sessões mTLS com PKI temporária, atualização bilateral e encerramento. |
| L | Quatro sessões concluídas em dois processos sucessivos após saída limpa. |
| M e M1 | M ficou incompleto por falta de confirmação da leitura interrompida. M1 confirmou a interrupção e duas sessões após relançamento pelo controlador. |
| N | Dois processos concorrentes, quatro sessões mTLS e quatro pontos de sobreposição. |
| O | Duas threads no mesmo processo e quatro sessões mTLS com padrões distintos de dados. |
| P | Operações por thread sem titularidade e usos após liberação recusados nos controles previstos. |
| Q | Liberação de contextos ao término da thread proprietária por retorno e saída explícita. |
| R | Operações Rust fora da thread proprietária recusadas. Liberação adiada até a saída da proprietária. |
| S | Dois contextos pendentes liberados pela proprietária antes da saída. |
| T | 510 identificadores distintos e 478 reciclagens de posições em ensaio sintético. |
| U | Oito sessões mTLS e 16 reutilizações de posições verificadas. |
| V e W | Despertar cooperativo, limpeza durante espera por entrada e saída e continuidade em fluxo local sintético. |
| X | Seis sessões mTLS pausadas e retomadas com liberação de 12 contextos auxiliares. |
| Y | Dois cenários sintéticos de cancelamento cooperativo, com preservação dos dados pendentes. |
| Z | A sessão sobrevivente continuou após cancelamento da outra. A sessão cancelada terminou sem aviso TLS de fechamento. |
| AA | Em pausa controlada, o fechamento TLS bilateral precedeu o cancelamento. A outra sessão continuou. |
| AB | Reservas sintéticas reabertas entre processos, com recusa de duplicatas e um único aceite entre dois concorrentes. |
| AC | Quatro sessões mTLS em dois processos sucessivos. O histórico preservou as dez primeiras reservas e chegou a 20. |
| AD | Após reiniciar a VM, a verificação em cópia recusou 20 duplicatas. |
| AE | Nove controles de referência, com sete recusas esperadas e dois avanços em cópias privadas. |
| AF | Referência externa manual para 21 reservas. Estado anterior e duplicata recusados, controle novo aceito sem confirmar avanço. |
| AG | Recuperação da referência 22 após saída do gravador antes da confirmação. Estado anterior e duplicata recusados. |

</details>

### Identificadores de evidência

Os hashes abaixo identificam relatórios privados informados pelo projeto. A verificação independente do conteúdo exige acesso aos respectivos originais.

| Relatório | SHA-256 |
|---|---|
| FILE6-B | `bacf462f6cabe2a75d6d071b023aa027dfd8490c8867d416e4c9bc83098dbece` |
| FILE9 após reinício | `6140d7f6c785b4d172a2070801c722592d8f72ac66cac6f380cc80aef7036efd` |
| Lote 1 | `70ec419ec693b570edb4829bdf72e46a0b6dbaeb88842ceee256dddca367475b` |
| Lote 2 | `6dc77d13566d49c707e551d91a16fed0611399c9ee4e3c2130faaa3863be5d9d` |
| Lote 3 | `d856b8ebf6070e14a6f96fa0d4608bab681dc7ee7c5c6e01b12bd421520709fd` |
| Lote 4 R1 | `c1232c277b9185f628cb179f4669eb0f31bd88f0d93e699baad22fc734a61eab` |

## FILE5 · O que foi medido

| Indicador | Resultado |
|---|---:|
| Tempo da sessão, incluindo autenticação, confirmações, sincronizações e encerramento | 183,211 s |
| Vazão útil média da sessão | 5,589 MiB/s |
| Tempo total do ensaio | 295,856 s |
| Confirmações de recebimento | 2.048/2.048 |
| Sincronizações de arquivo reportadas | 2.048/2.048 |
| Atualizações bilaterais das chaves de tráfego | 2.047/2.047 |
| Contextos liberados | 4.098/4.098 |

| Processo | Tempo de CPU | CPU média em relação a um núcleo | Pico de memória residente |
|---|---:|---:|---:|
| Cliente | 5,290 s | 2,89% | 23,88 MiB |
| Servidor | 16,559 s | 9,04% | 23,88 MiB |

A vazão corresponde a 1.024 MiB divididos por 183,211385 segundos. Os picos de memória são individuais. A execução ocorreu dentro de uma única máquina virtual, com dados sintéticos. O resultado não mede capacidade máxima, desempenho entre máquinas ou comportamento em uma rede de longa distância.

## FILE5 · Evidências da negociação mTLS

O resumo da captura, restrito aos 64 primeiros quadros, identificou o ClientHello no quadro 4 e o ServerHello no quadro 6. O grupo oferecido e selecionado foi ML-KEM-768 (0x0201), sem combinação híbrida. A sessão negociou TLS 1.3 e TLS_AES_256_GCM_SHA384 (0x1302).

Os registros dos participantes informaram autenticação mútua com ML-DSA-65 e contabilizaram os KeyUpdates. Essas contagens representam atualizações de chaves de tráfego na sessão, não novas negociações ML-KEM. Os dois quadros iniciais, isoladamente, não comprovam a autenticação bilateral nem as atualizações posteriores.

| Referência FILE5 | SHA-256 informado |
|---|---|
| Carga sintética, origem e destino | `1e92818ca54597e249c7df2b49da50fcad5fa1e979ff795b650abee7d7a5fe10` |
| Captura privada | `1c10b1e3456c53c4d0440d6970e9d677d84b34b8c5e25cc53c66302aaea19a3e` |
| Relatório original privado | `6b33ae420b7fb436f9f29b5c8161d6e3eb469641bee614dbe04957a3a10e3078` |

## English summary

In TCP129, one experimental server process handled two authenticated clients on IPv4 loopback. The controller stopped one client after the server received 256 MiB. Following a coordinated pause for cleanup, the other client completed its 1 GiB transfer with 48 further key update exchanges. The interrupted file was verified as a partial prefix only. [Test results and limitations](resultados/TCP83-129.md) are available in Portuguese.

FILE6-B transferred a 4 GiB + 1 byte file across five local TCP sessions using TLS 1.3, standalone ML-KEM-768 and mutual ML-DSA-65 authentication. The reassembled file matched the original byte for byte and by SHA-256. In a separate run over private Unix sockets, a single Rust server process completed 61 sequential mTLS transfers and 122 bilateral key updates in 600.51 seconds, with a fresh worker thread for each session.

In a single Kali Linux VM, FILE5 transferred 1 GiB of synthetic data over a local TCP connection using TLS 1.3 with mutual authentication (mTLS). The handshake capture summary identified standalone ML-KEM-768 and TLS_AES_256_GCM_SHA384. The endpoints reported mutual ML-DSA-65 authentication, 2,047 bilateral traffic key updates and orderly shutdown. All 2,048 blocks were acknowledged. The received file matched the original byte for byte and by SHA-256. Measured goodput was 5.589 MiB/s over 183.211 seconds, including synchronization and acknowledgments.

These are project-reported laboratory results. Independent validation, production approval and a FIPS-approved GCM path have not been established.

---

**Escopo público** · Síntese dos resultados relatados pelo projeto, sem auditoria independente. A aprovação para produção permanece pendente. A série não estabelece capacidade máxima de um serviço TCP público nem resistência a DDoS. O uso de um caminho GCM aprovado segundo FIPS não foi demonstrado.

© 2026 Leonardo Sanders. Todos os direitos reservados. A publicação destes resultados não concede licença sobre o software proprietário.
