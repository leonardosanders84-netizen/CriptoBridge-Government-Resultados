# CriptoBridge Government · mTLS pós-quântico em laboratório
**Leonardo Sanders · FILE1–FILE5 · Kali Linux · TCP loopback**

**FILE5 · 1 GiB transferido com TLS 1.3 e autenticação mútua (mTLS).** Cliente e servidor autenticaram-se mutuamente com ML-DSA-65. Para estabelecer o segredo compartilhado, usaram ML-KEM-768 sem combinação híbrida.

O receptor confirmou 2.048 blocos de 512 KiB. As duas pontas concluíram 2.047 atualizações bilaterais das chaves de tráfego e encerraram a sessão TLS de forma ordenada. O arquivo recebido coincidiu com a origem na comparação byte a byte e no SHA-256.

## Evolução das transferências

| Ensaio | Bytes recebidos | KeyUpdates bilaterais | Comparação byte a byte |
|---|---:|---:|---|
| FILE1 | 23.087 | 0 | Idênticos |
| FILE2 | 1.048.577 | 2 | Idênticos |
| FILE3 | 10.485.760 | 19 | Idênticos |
| FILE4 | 104.857.600 | 199 | Idênticos |
| FILE5 | 1.073.741.824 | 2.047 | Idênticos |

FILE2 identifica a segunda carga, executada com o programa que ainda emitia o rótulo FILE1. Os ensaios usaram versões experimentais distintas e não constituem uma série de benchmarks diretamente comparáveis.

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

In a single Kali Linux VM, FILE5 transferred 1 GiB of synthetic data over a local TCP connection using TLS 1.3 with mutual authentication (mTLS). The handshake capture summary identified standalone ML-KEM-768 and TLS_AES_256_GCM_SHA384. The endpoints reported mutual ML-DSA-65 authentication, 2,047 bilateral traffic key updates and orderly shutdown. All 2,048 blocks were acknowledged. The received file matched the original byte for byte and by SHA-256. Measured goodput was 5.589 MiB/s over 183.211 seconds, including synchronization and acknowledgments.

These are project-reported laboratory results. Independent validation, production approval and a FIPS-approved GCM path have not been established.

---

**Escopo público** · Síntese dos resultados relatados pelo projeto, sem auditoria independente. A aprovação para produção permanece pendente. O uso de um caminho GCM aprovado segundo FIPS não foi demonstrado.

© 2026 Leonardo Sanders. Todos os direitos reservados. A publicação destes resultados não concede licença sobre o software proprietário.
