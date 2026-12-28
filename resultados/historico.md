# Histórico de qualificação e série TCP até a etapa 82

[Início](../README.md) · [TCP83 a TCP129](TCP83-129.md) · [Identificadores de relatórios](relatorios.csv)

Resultados de laboratório comunicados pelo projeto. A documentação reúne gerações diferentes do software. Uma verificação de uma versão só vale para o artefato, ambiente e caminho descritos. Os números TCP são identificadores de etapas, não uma contagem de testes aprovados.

**Como ler as tabelas** — “Relato” indica um resultado registrado pelo projeto. “Revisão” identifica análise de documentação ou artefatos. “Escopo” descreve o objetivo de um roteiro cujo desfecho individual não foi recuperado. “Lacuna” sinaliza documentação insuficiente. As sínteses históricas não substituem uma auditoria independente.

## Histórico anterior e trilhas paralelas

| Série | Registro de laboratório |
|---|---|
| CBP1, CBPS4 e CBPD1 | Proteção de arquivos e diretórios. O relato de portabilidade para Windows 7 x64 refere-se somente à primeira geração CBP1. |
| R0 Windows | 38/38 verificações relatadas, incluindo TLS 1.3, rejeição de repetição, canonicalização e comunicação local. |
| Criptografia nativa e qualidade | Integração ML-KEM-768, ML-DSA-65 e SHA-3. Execução de vetores conhecidos e análise de memória com sanitizadores. Uma revisão isolada tratou incompatibilidade de tipos observada pelo UBSan. A cobertura de linhas de ML-DSA-65 registrada nessa fase foi 2.127/2.377 (89,48%). |
| REPAIR22–23, DIAG10–11 e VM160W–163W | Fontes, vetores, caminhos de execução e callbacks. Uma correlação histórica observou 44 de 52 pontos de instrumentação e 16/16 leituras de callbacks. O conjunto não comprova execução em tempo constante. |
| LAB48, LAB54 e LAB55 | Análise de binários Windows, ABI e recuperação da pilha. LAB54 conferiu 277 entradas e 554 consultas. LAB55 incluiu um ensaio sintético delimitado ao registro 62. A cobertura de recuperação de exceções permaneceu parcial. |
| PREPROD03–04 | Reconstruções isoladas, comparação de objetos e dependências, análise do ambiente de execução. A união de duas listas de dependências teve 183/183 hashes reconferidos. As revisões não fecharam toda a proveniência histórica. |
| PREPROD05A–Q | Preparação de uma compilação isolada e revisão dos insumos. |
| PREPROD05R–V | Compilação Nuitka e manifestos. A primeira inspeção encontrou proteção de fluxo de controle incompleta. O primeiro rebuild e a primeira recuperação falharam. A segunda recuperação produziu o candidato com proteção observada e manifesto de 23 arquivos. |
| PREPROD05W–Z | Inicialização, configuração sintética, ausência ou alteração de componentes, 6/6 APIs nativas e teste TLS 1.3 com resposta HTTP e fechamento TLS. |
| PREPROD06A–C | Regressão HTTP, 12/12 requisições concorrentes bem-sucedidas no cenário positivo, recuperação de conexão, assinatura ML-DSA-65 e recusa de configuração nativa inválida. |
| PREPROD06D–L | Reconciliação de 17 fontes, distribuição e ferramentas. Revisão de metadados e dependências, três pacotes conferidos, inspeções CMake e binários nativos. A etapa 06L preservou evidência de origem com alcance limitado. |
| PREPROD07–09 e P5 | Histórico parcial de qualificação Windows. Há resultados registrados em 09K/09L e 09M P1D/P1E. P1F registrou falha de importação. Não se atribui aprovação a toda a série. |
| Rust no Windows | 14/14 casos de aplicação na etapa 2. Etapa 3 com encapsulamento e recuperação de segredo, assinatura, verificação e recusa de assinatura adulterada. Compilações isoladas posteriores e testes da ponte nativa. |
| R14N16 e K5-C5 a C8 | Alinhamento de dependências, resolução offline, inspeção de cabeçalhos e bibliotecas e revisão estática da configuração do provedor. A resolução do carregador e a configuração em disco não comprovam o provedor efetivamente usado em cada operação. |
| 01M3-R11 e R12A | Leitura de informações de depuração LLVM/DWARF e compatibilidade inicial com GDB. Equivalência de cada referência individual ainda sem comprovação. |
| 01E, 01F e R7 | Em ensaios entre Windows e Kali, geração e validação de credenciais, sessão TLS 1.3 com ML-KEM-768 e ML-DSA-65, troca de dados e fechamento. Essa topologia difere do loopback dos TCP125–129. |
| R24.10, FILE e lotes 1–4 | [Integração J–AG](../README.md#ensaios-de-integração), [arquivos](../README.md#transferências-de-arquivos), [retomada](../README.md#recuperação-e-histórico) e [servidor persistente](../README.md#servidor-persistente). Os resultados detalhados permanecem no histórico original. |

## Sessões e credenciais

| Etapa TCP | Evidência | Conteúdo |
|---|---|---|
| 01 | Relato R7 | Negociação mTLS, dados de aplicação e encerramento. Identificador histórico associado ao teste R7. |
| 02–14 | Lacuna | Sem correspondência individual segura entre numeração e saídas recuperadas. O ensaio de 15 minutos não comprova a existência de 14 etapas anteriores. |
| 15 | Relato | Em 15 minutos, 61/61 sessões mTLS, 122/122 atualizações de chaves e 61/61 comparações de conteúdo. |
| 16 | Escopo | Recuperação após ociosidade. |
| 17 | Relato | 121 sessões, 242 atualizações de chave, 121 comparações e três recuperações após ociosidade em 3.600,667 s. |
| 18 | Relato | Quatro sessões no mesmo processo, oito atualizações, quatro sobreposições e continuidade das duas sessões sobreviventes. |
| 19 | Escopo | Identidades distintas e autorização da aplicação. |
| 20 | Escopo | Recusas de certificados de cliente enquanto outra sessão permanece ativa. |
| 21–22 | Relato | Revogação por lista assinada (CRL) em novas conexões, seguida de recarga durante a operação. |
| 23–27 | Relato de série | Reinício do publicador, interrupção de processos auxiliares, registro da transição, referência em memória e recuperação do supervisor. As contagens dos históricos locais de cada ensaio não se somam. |
| 28 | Relato | A comparação offline com uma referência externa recusou o estado anterior e preservou os registros. |
| 29, 30 e 30-R1 | Escopo | Separação entre cópia antiga e estado corrente, decisão de admissão e referência externa. |
| 31, 32 e 32-R1 | Escopo | Atualização das listas, reinício do serviço de teste e recusa de uma lista antiga na inicialização. |

## Persistência, política e proveniência

| Etapa TCP | Evidência | Conteúdo |
|---|---|---|
| 33–35 | Relato de série | Revogação, interrupção do processo antes da confirmação, reenvio e retomada a partir de dados confirmados. |
| 36–38 | Relato de série | Gravação atômica do estado, recuperação de confirmação e reinício do supervisor. |
| 39, R1 e R2 | Relato R2 | Reinicialização limpa da VM, restauração e nova sessão mTLS. Resultado atribuído à R2. |
| 40 | Relato | Interrupção da máquina virtual QEMU e recuperação offline do estado em ext4. |
| 41 | Relato | Interrupção do convidado durante o mTLS com o host ativo. Retomada a partir de 524.288 bytes confirmados e integridade final. A perda de alimentação do host ficou fora do ensaio. |
| 42 | Revisão | O módulo de referência não expôs o serviço experimental K. Sem medida do indicador por operação. |
| 43, R1 e R2 | Relato R2 | Trechos Rust com adaptador simulado e consulta real de propriedades. |
| 44 | Relato | Módulo V4 e adaptador real em executor separado. Recusa inicial, dois registros por sentido no controle e um por sentido na transição. Sem handshake. |
| 45 e R1, 46–47 | Revisão | Inventário e definição da referência experimental. Distinção entre o servidor dos testes 39-R2 e 41 e o executor de registros do 44. |
| 48–51 | Escopo | Revisão estática de fontes, APIs, declarações de conformidade e compatibilidade de provedores. |
| 52–53 | Revisão | Conferência de observações históricas e ausência dos métodos de consulta de contexto na extensão examinada. |
| 54–55 | Relato | Inventário em execução e separação de consultas por propriedade. A disponibilidade de metadados do GCM padrão não indica o resultado de uma operação da extensão. |
| 56–57 | Relato | No controle GCM com IV interno, indicadores de envio e recepção iguais a 1. Com IV externo, envio 0 e recepção 1. Sem medição direta da V4. |

## Tratamento de erros e memória

| Etapa TCP | Evidência | Conteúdo |
|---|---|---|
| 58–59 | Relato | Controle de entrega no envio e sete falhas sintéticas com recusa terminal. |
| 60–61 | Relato | Canal local com 21 bytes entregues no controle e zero no caso bloqueado. Tratamento terminal dos erros de escrita ensaiados. |
| 62–63 | Relato | Recusa de resultado positivo obsoleto e de confirmação inicial ausente. |
| 64–67 | Escopo | Bloqueio de saída, recusa antes da inicialização, cópia instrumentada e regressão de registros válidos. |
| 68–69 | Relato | Inventário ELF e dois controles de buffers sintéticos. |
| 70–71 | Revisão | Inspeção ELF do servidor experimental e marcadores estáticos. Sem conclusão sobre limpeza em execução. |
| 72–73 | Escopo | Contraste de carregamento e permissões em cópias privadas. Execução individual não confirmada. |
| 74–75 | Relato | Nova ligação experimental com resolução imediata e RELRO. Posições examinadas em modo somente leitura no carregador local. |
| 76–77 | Relato | Cópia e candidato verificados. Quatro lotes com 256/256 comparações de envio e 256/256 de recepção, total de 1.069.727 bytes de carga. |
| 78 | Relato | mTLS, interrupção, retomada e igualdade byte a byte. 48/48 posições verificadas como somente leitura. |
| 79–80 | Relato | Limpeza de buffers em cópia instrumentada, 8/8 observações, e regressão com 256 registros. |
| 81–82 | Relato | Retomada mTLS, revogação e integridade com o candidato de limpeza antecipada. Dez controles externos relatados na etapa 82. |

[Continuar para TCP83–129](TCP83-129.md) · [Voltar ao repositório](../README.md)

© 2026 Leonardo Sanders. Resultados de laboratório. Aprovação para produção pendente.
