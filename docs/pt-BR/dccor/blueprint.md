# Blueprint — DCCOR 350-601

## Referência oficial

**Versão de referência: v1.2. Consulta: 14/11/2026.**

- [Página oficial do exame](https://www.cisco.com/site/us/en/learn/training-certifications/exams/dccor.html).
- [Blueprint oficial v1.2 — PDF da Cisco](https://learningcontent.cisco.com/documents/marketing/exam-topics/350-601-DCCOR-v1.2.pdf).

Esta página oferece um mapa de consulta em português, com referências à numeração oficial. Para a redação integral, subitens e eventuais atualizações, consulte o PDF. O documento original permanece hospedado pela Cisco.

## Domínios e objetivos — mapa compacto

| Domínio | Peso | Referências e assuntos |
| --- | --- | --- |
| 1 — Redes | 25% | **1.1** OSPFv2/v3, MP-BGP, PIM, FHRP; **1.2** RSTP+, LACP, vPC; **1.3** VXLAN EVPN; **1.4** ACI: fabric, acesso, VMM; **1.5** fluxos unicast/multicast/broadcast; **1.6** nuvem/NIST; **1.7** atualizações/EPLD/patches; **1.8** configurações; **1.9** monitoramento/IA; **1.10** assurance/telemetria; **1.11** Nexus Dashboard. |
| 2 — Computação | 25% | **2.1** UCS rack; **2.2** chassis blade: inicialização, infraestrutura, rede, armazenamento, servidores; **2.3** UCS-X/IMM; **2.4** firmware/software; **2.5** backup/restore; **2.6** SPAN/Intersight. |
| 3 — Redes de armazenamento | 20% | **3.1** FC: inicialização, port-channels, FCID, CFS, zoning, FCNS, aliases, NPV/NPIV, VSAN; **3.2** NFS/iSCSI; **3.3** atualizações/EPLD; **3.4** monitoramento/IA. |
| 4 — Automação e inteligência artificial | 15% | **4.1** EEM, Scheduler, shells, NX-API/JSON/XML, Python local; **4.2** Ansible, Python, POAP, Nexus Dashboard, PowerShell, Terraform CLI, Intersight; **4.3** redes de alto desempenho para IA. |
| 5 — Segurança | 15% | **5.1** rede: AAA/RBAC, contratos/microsegmentação ACI, first-hop security, keychain, MACsec; **5.2** computação: AAA/RBAC; **5.3** armazenamento: AAA/RBAC, port security, fabric binding. |

Fonte dos pesos, códigos e assuntos: [blueprint oficial v1.2](https://learningcontent.cisco.com/documents/marketing/exam-topics/350-601-DCCOR-v1.2.pdf). Os objetivos são orientações e podem mudar; tópicos relacionados também podem aparecer no exame.

## Como interpretar os objetivos

O verbo utilizado no PDF ajuda a definir a profundidade do estudo. Como método de preparação deste projeto:

| Verbo | Evidência de aprendizado que procuraremos produzir |
| --- | --- |
| Descrever / explicar | Explicar com palavras próprias, comparar alternativas e justificar usos |
| Aplicar / implementar | Configurar um cenário, verificar o resultado e explicar as decisões |
| Analisar | Acompanhar o comportamento e interpretar saídas ou fluxos |
| Avaliar | Comparar opções e justificar a escolha conforme os requisitos |

Esses critérios são uma proposta de estudo, não uma descrição do formato ou das questões da prova. Uma aula assistida é um registro de estudo; uma configuração validada é outra evidência. A publicação do resumo continua separada das duas.

## Comparar com um curso

A sequência de um curso pode atravessar vários domínios. Não é necessário reorganizar o estudo a cada mudança de objetivo: use os códigos oficiais como etiquetas para relacionar as aulas aos assuntos.

1. Leia no PDF o objetivo e seus subitens antes de começar o tema.
2. Registre na referência pessoal qual aula trata daquele objetivo.
3. Anote o que foi efetivamente explicado ou praticado.
4. Marque como **a confirmar** o que não estiver evidente; um título semelhante não comprova cobertura completa.
5. Complete dúvidas com documentação e prática, vinculando o resumo autoral quando publicado.

| Situação da comparação | Significado |
| --- | --- |
| Correspondência provável | O tema da aula sugere relação; conteúdo e profundidade ainda precisam ser conferidos |
| Confirmado no estudo | Há anotação da aula e do que foi aprendido para aquele objetivo |
| Precisa complementar | Foi identificada uma parte do objetivo que exige outra referência ou prática |

A comparação detalhada com os módulos do Cisco U fica na referência pessoal, fora do repositório público. Aqui mantemos o mapa da prova e os links para materiais autorais.

## Cobertura deste repositório

Os [resumos de fundamentos](../revisao-ccna-dc/index.md) ajudam a construir a base, mas não comprovam cobertura dos objetivos profissionais. Os [estudos DCCOR](index.md) ainda estão em preparação; nenhum objetivo é marcado como coberto apenas pela existência de uma pasta ou arquivo.

Para registrar andamento, utilize o [acompanhamento](../progress.md). Para localizar materiais publicados, consulte o [índice por tecnologia](../tecnologias.md).
