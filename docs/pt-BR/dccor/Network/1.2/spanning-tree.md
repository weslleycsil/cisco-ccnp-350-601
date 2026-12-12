# DCCOR 350-601 — Spanning Tree Protocol (STP)

> **Objetivo de estudo:** blueprint 1.2 — protocolos de switching; este resumo trata da parte de Spanning Tree. LACP e vPC exigem estudo separado.  
> **Referência principal:** *CCNP and CCIE Data Center Core DCCOR 350-601 Official Cert Guide*, 2ª edição, capítulo 2, páginas impressas 93–108.  
> **Base de revisão:** anotações pessoais de STP, páginas 2–11, confrontadas com o livro.  
> **Convenção:** **[Complemento]** desenvolve conceitos além das anotações; **[Atenção]** destaca distinções importantes.

## 1. Visão geral

O **Spanning Tree Protocol (STP)** evita loops de camada 2 em topologias Ethernet com caminhos redundantes. Para isso, os switches trocam **Bridge Protocol Data Units (BPDUs)**, elegem uma **Root Bridge** e determinam quais portas podem encaminhar tráfego sem criar ciclos.

As anotações pessoais concentram-se nas variantes rápidas do STP em Nexus e nos mecanismos de proteção: **Edge Port, BPDU Guard, BPDU Filter, Root Guard, Loop Guard, Bridge Assurance e UDLD**.

**[Complemento]** O STP não substitui um bom desenho de topologia: protege a rede quando existem caminhos de camada 2 redundantes, mas depende da troca correta de BPDUs e da configuração apropriada das portas.

### 1.1 Eleição da root e escolha dos caminhos

**[Complemento do livro]** A topologia é construída por instância STP. Em Rapid PVST+, cada VLAN tem sua própria eleição e árvore.

1. A **Root Bridge** é o switch com o menor Bridge ID. A comparação considera a prioridade e a extensão de sistema; em caso de igualdade, o menor endereço MAC desempata.
2. Cada switch que não é root escolhe uma **Root Port**, seu melhor caminho até a root, considerando o custo acumulado anunciado e o custo local.
3. Cada segmento tem uma **Designated Port**, escolhida pela melhor informação de caminho para a root anunciada naquele segmento.
4. Caminhos redundantes que criariam um ciclo ficam sem encaminhar tráfego de usuário naquela instância.

Uma prioridade numericamente menor tem preferência. Com a extensão de sistema, a prioridade exibida inclui a identificação da VLAN: uma prioridade configurada de `4096` na VLAN 10 pode aparecer como `4106`. A configuração da prioridade da bridge usa múltiplos de 4096.

**[Atenção]** A eleição da root não depende da velocidade dos links. O custo é usado na escolha dos caminhos depois de identificar a root. Também não se deve resumir todo desempate a “menor porta local”: a informação recebida na BPDU e a identificação do emissor participam da decisão.

### 1.2 Papel, estado e tipo de porta são conceitos diferentes

| Conceito | Exemplos | O que representa |
| --- | --- | --- |
| Papel (*role*) | Root, Designated, Alternate, Backup | A função da porta na árvore de uma instância |
| Estado (*state*) | Discarding, Learning, Forwarding | O que a porta pode fazer com os quadros |
| Tipo NX-OS | Edge, Network, Normal | O comportamento administrativo adequado ao dispositivo conectado |

No RSTP, **Discarding** não encaminha quadros de usuário nem aprende seus endereços MAC; **Learning** aprende MACs, mas ainda não encaminha esses quadros; **Forwarding** aprende e encaminha. Saídas do NX-OS podem apresentar `BLK`/Blocking para portas sem encaminhamento e identificar portas desabilitadas separadamente.

A **Alternate Port** oferece outro caminho para a root. A **Backup Port** é uma redundância para uma Designated Port no mesmo segmento compartilhado; não é sinônimo de qualquer segundo uplink. Uma porta bloqueada pelo STP não está necessariamente em `err-disabled`: ela continua participando do controle STP conforme seu papel e os mecanismos habilitados.

## 2. RSTP, PVST+ e Rapid PVST+

### 2.1 RSTP — Rapid Spanning Tree Protocol

- O **RSTP (IEEE 802.1w)** introduz mecanismos de convergência mais rápida do que o STP clássico (IEEE 802.1D).
- As anotações salientam a **interoperabilidade** com switches que utilizam STP não rápido.
- Quando um equipamento com RSTP encontra BPDUs legadas numa porta, pode operar nessa ligação em modo compatível com o STP clássico.

**[Atenção]** A compatibilidade com 802.1D não significa que toda a rede mantenha os tempos de convergência rápida: o segmento que interopera com STP legado fica sujeito às limitações desse protocolo.

### 2.2 PVST+ — Per-VLAN Spanning Tree Plus

- Mantém **uma instância de Spanning Tree por VLAN**.
- As anotações associam o PVST+ ao STP clássico 802.1D.

### 2.3 Rapid PVST+

- Combina a lógica **por VLAN** do PVST+ com a **convergência rápida** do RSTP.
- É apresentado nas anotações como o **modo STP padrão dos switches Cisco Nexus** abordados no curso.
- Permite topologias STP distintas para VLANs diferentes, incluindo diferentes Root Bridges.

### 2.4 Por que a convergência é rápida

**[Complemento do livro]** Em links ponto a ponto, o mecanismo **proposal/agreement** permite negociar uma transição rápida e sincronizar a topologia antes de encaminhar. Uma porta Alternate pode substituir o caminho perdido, e portas Edge entram diretamente em Forwarding.

Isso não significa convergência instantânea em qualquer cenário: enlaces compartilhados, equipamentos legados e o modo de detecção da falha afetam o resultado. Portas full-duplex são normalmente consideradas ponto a ponto; half-duplex, compartilhadas.

Mudanças de topologia exigem atualizar o aprendizado MAC nas portas afetadas da instância. Uma porta que continua operacionalmente Edge não gera uma mudança de topologia apenas por subir ou descer. **Isso não significa que ela nunca envie BPDUs**: Edge não equivale a BPDU Filter.

### 2.5 Rapid PVST+ versus MST

| Característica | Rapid PVST+ | MST |
|---|---|---|
| Organização | Uma instância por VLAN | VLANs associadas a instâncias MST |
| Convergência | Baseada em RSTP | Baseada em RSTP |
| Utilização | Controle independente por VLAN | Redução do número de instâncias em ambientes com muitas VLANs |

As anotações indicam que os Nexus suportam **Rapid PVST+ e MST**, mas **não executam ambos como modo STP global simultaneamente**.

**[Complemento]** A escolha depende da escala e dos requisitos de interoperabilidade da rede.

## 3. Tipos de portas STP no NX-OS

### 3.1 Edge Port (antigo PortFast)

A porta **Edge** destina-se normalmente a um dispositivo final, como PC ou servidor.

- Entra rapidamente em **Forwarding**, sem aguardar a convergência tradicional.
- Pode ser configurada em interface **access** ou **trunk**.
- **Não desativa o STP:** BPDUs continuam a ser relevantes para a proteção da topologia.
- Se receber uma BPDU e não houver BPDU Guard a desativá-la, a porta deixa de funcionar operacionalmente como Edge e passa ao comportamento STP normal.

```text
Nexus ── Ethernet1/10 (Edge) ── Servidor
```

**[Atenção]** Configurar uma ligação entre switches como Edge pode criar riscos, sobretudo se forem adicionados mecanismos que impeçam a receção de BPDUs.

**[Complemento]** O tipo **normal** é o padrão no contexto NX-OS do livro. O tipo **network** destina-se a ligações entre switches e permite Bridge Assurance, quando habilitado globalmente. Configurar `network` numa porta de host pode bloquear o tráfego pela ausência das BPDUs esperadas.

Para um host que transporta várias VLANs, o NX-OS possui a configuração `spanning-tree port type edge trunk`. Ela se aplica a um trunk para um dispositivo final adequado, não a um uplink convencional entre switches.

## 4. Extensões e mecanismos de proteção

### 4.1 BPDU Guard

**Objetivo:** proteger uma porta que **não deveria receber BPDUs**, como uma Edge ligada a um dispositivo final.

- Se a porta protegida receber uma BPDU, entra em **err-disabled**.
- A recuperação pode exigir intervenção administrativa ou ocorrer por um mecanismo de **errdisable recovery**, se configurado.
- Pode ser habilitado globalmente para portas Edge operacionais ou individualmente.
- As anotações registam que o **BPDU Guard global vem desativado por padrão**.

```text
Nexus ── Edge + BPDU Guard ── PC
                 │
                 └─ Se receber BPDU → err-disabled
```

**Ponto de prova:** **Edge não implica BPDU Guard ativo**.

### 4.2 BPDU Filter

**Objetivo:** controlar a troca de BPDUs. BPDU Filter **não é apenas um filtro de recebimento**: ele também atua no **envio**. Seu comportamento depende de ser configurado globalmente ou explicitamente na interface.

Sem o filtro, portas Edge também podem enviar BPDUs. Configurar Edge não equivale a suprimir essas mensagens.

| Escopo | Envio de BPDUs | Recebimento de BPDUs | Reação ao chegar uma BPDU |
| --- | --- | --- | --- |
| **Global, aplicado a interfaces operacionalmente Edge** | **Filtra o envio regular** enquanto a porta permanece operacionalmente Edge | **Não impede o recebimento**; a BPDU continua sendo considerada pelo STP | A porta perde o status operacional Edge, deixa de aplicar o filtro e retoma o comportamento STP normal, inclusive o envio de BPDUs |
| **Explícito por interface** | **Impede o envio** | **Ignora as BPDUs recebidas**, impedindo seu processamento pelo STP | **Não retira o filtro nem provoca a passagem de Edge para STP normal em resposta à BPDU**; a filtragem continua ativa |

#### Global: filtra o envio, mas mantém o recebimento

Com `spanning-tree port type edge bpdufilter default`, o filtro suprime a **transmissão regular** de BPDUs nas interfaces operacionalmente Edge, sem impedir que recebam BPDUs.

Se chegar uma BPDU, ela é processada: a interface deixa de ser operacionalmente Edge e o filtro global deixa de se aplicar. A porta volta ao comportamento STP normal. Essa mudança operacional **não remove o comando Edge da configuração**.

#### Por interface: filtra nos dois sentidos, sem retorno automático

Com `spanning-tree bpdufilter enable`, o filtro é **bidirecional**: a interface **não envia BPDUs e ignora as que chegam**, independentemente do tipo de porta.

Se estiver configurada como Edge, **não muda para STP normal ao receber uma BPDU**, pois a mensagem é ignorada. Ao contrário do filtro global, não existe essa retirada automática do filtro como resposta à recepção.

**[Atenção]** “Impedir o recebimento”, neste contexto, significa **ignorar a BPDU recebida, sem processá-la no STP**; não significa impedir que o sinal ou o quadro chegue fisicamente à interface. Essa supressão nos dois sentidos pode impedir a detecção de caminhos redundantes e provocar loops de camada 2.

**Para memorizar:** global = **filtra envio regular, permite receber e reagir**; explícito por interface = **filtra envio e recebimento, sem retornar automaticamente ao STP normal**.

### 4.3 Root Guard

**Objetivo:** impedir que uma porta passe a ser caminho para uma Root Bridge inesperada.

- Se receber uma **BPDU superior** que levaria à alteração indesejada da eleição de root, entra em estado **root-inconsistent**.
- Enquanto estiver nesse estado, não encaminha tráfego.
- Quando deixam de chegar as BPDUs superiores, pode voltar automaticamente ao funcionamento normal.

**Exemplo:** proteger uma ligação de distribuição/acesso contra um switch não autorizado que anuncia prioridade STP mais baixa.

### 4.4 Links unidirecionais e perda de BPDUs

As anotações explicam que uma ligação aparentemente ativa pode deixar de transportar tráfego numa das direções. Se BPDUs deixarem de chegar a uma porta que dependia delas para permanecer bloqueada, a topologia pode tornar-se vulnerável a loops.

São estudados três mecanismos relacionados:

1. **Loop Guard**
2. **Bridge Assurance**
3. **UDLD (Unidirectional Link Detection)**

### 4.5 Loop Guard

**Objetivo:** evitar que uma porta STP que depende da receção de BPDUs passe indevidamente a encaminhar tráfego quando essas BPDUs desaparecem.

- Protege especialmente portas com papel **Root** ou **Alternate**, que dependem das BPDUs recebidas para manter a decisão de topologia. Quando deixam de recebê-las nas condições monitoradas, a instância afetada pode entrar em **loop-inconsistent**.
- A porta permanece bloqueada até as BPDUs voltarem.
- As anotações indicam que a configuração global do Loop Guard é **desativada por padrão**.

**[Atenção]** Root Guard e Loop Guard não devem ser configurados simultaneamente na mesma interface: o primeiro mantém a porta como Designated, enquanto o segundo protege papéis que dependem de BPDUs recebidas. Loop Guard não é um detetor genérico de ausência de BPDUs em qualquer porta ativa; aplica-se aos papéis/condições STP em que a perda de BPDUs poderia provocar uma transição perigosa para Forwarding.

### 4.6 Bridge Assurance

**Objetivo:** verificar continuamente a participação STP de ambas as extremidades de uma ligação entre switches.

- Aplicável a **Rapid PVST+ e MST**.
- Utilizado em **portas STP do tipo network**, em ligações ponto a ponto.
- Ambas as extremidades devem suportar e utilizar Bridge Assurance, com portas do tipo `network` e configuração compatível.
- Com Bridge Assurance, os dispositivos trocam BPDUs independentemente do papel STP; a ausência de BPDUs esperadas pode bloquear a porta.
- As anotações registam que, no contexto NX-OS estudado, o **Bridge Assurance está ativo por padrão** e só pode ser desativado globalmente.

**Orientação das anotações pessoais:** utilizar **Bridge Assurance em vez de Loop Guard** nas ligações apropriadas; não utilizar os dois mecanismos simultaneamente na mesma ligação.

**[Atenção]** Ligar uma porta `network` com Bridge Assurance a um equipamento que não o suporta ou não o utiliza pode provocar bloqueio da ligação.

### 4.7 UDLD — Unidirectional Link Detection

**Objetivo:** identificar falhas de comunicação **unidirecional** num enlace.

- Utiliza mensagens UDLD para verificar a comunicação entre as duas extremidades.
- Se o enlace não passar nas verificações esperadas, pode ser sinalizado como unidirecional.
- Conforme o modo de operação, o UDLD pode colocar a interface em **err-disabled**.
- Requer suporte adequado nas duas extremidades.
- A funcionalidade UDLD está globalmente desabilitada no contexto do livro. Os padrões por interface dependem do meio físico; por isso, “desativado por padrão” não deve ser interpretado como uma regra única para todas as portas após habilitar a funcionalidade.

**[Complemento]** No modo **normal**, uma falha comprovadamente unidirecional pode desabilitar a porta; uma perda de vizinhança sem confirmação pode deixar a condição indeterminada. O modo **agressivo** acrescenta tentativas de restabelecer a comunicação quando o vizinho deixa de responder e pode desabilitar a interface após essas tentativas falharem. É necessário distinguir “não ouvi um vizinho” de “comprovei comunicação em apenas um sentido”.

**[Atenção — precisão técnica]** UDLD opera como mecanismo de deteção de vizinhança em camada 2, complementando as indicações de estado físico da camada 1. Nem toda ausência de resposta implica necessariamente `err-disabled` em todos os modos; o comportamento depende do modo configurado.

**Orientação das anotações pessoais:** combinar **UDLD e Bridge Assurance** em ligações entre switches, quando suportados.

## 5. Comparativo das proteções

| Recurso | Problema que procura evitar | Reação típica |
|---|---|---|
| **Edge** | Atraso desnecessário de convergência em portas de hosts | Entra rapidamente em Forwarding |
| **BPDU Guard** | Switch inesperado numa porta Edge | `err-disabled` ao receber BPDU |
| **BPDU Filter** | Troca de BPDUs onde ela precisa ser suprimida | Filtra BPDUs; **pode aumentar o risco de loop** |
| **Root Guard** | Root Bridge inesperada | `root-inconsistent` |
| **Loop Guard** | Perda de BPDUs que permitiria encaminhamento indevido | `loop-inconsistent` |
| **Bridge Assurance** | Falha de participação STP em enlace entre switches | Bloqueio por inconsistência de Bridge Assurance |
| **UDLD** | Comunicação unidirecional | Detecção e, conforme o modo, desativação da interface |

## 6. Comandos úteis — Cisco NX-OS

> **[Complemento prático]** Os comandos abaixo são uma referência para laboratório, não uma transcrição das anotações manuscritas. A disponibilidade e a sintaxe devem ser confirmadas para a versão/plataforma NX-OS em utilização.

### 6.1 Configuração

**Ativar Rapid PVST+:**

```cisco
configure terminal
spanning-tree mode rapid-pvst
```

**[Atenção]** Esse é o modo padrão no contexto do livro. Mudar o modo global reinicia as instâncias STP e pode interromper o tráfego; confirme o modo atual antes de alterar.

**Definir a Root Bridge de uma VLAN:**

```cisco
spanning-tree vlan 10 root primary
! Alternativa com prioridade explícita (múltiplos de 4096):
spanning-tree vlan 20 priority 4096
```

**Configurar uma porta de host com Edge e BPDU Guard:**

```cisco
interface ethernet1/10
  description HOST
  switchport
  switchport mode access
  spanning-tree port type edge
  spanning-tree bpduguard enable
```

**Ativar BPDU Guard globalmente nas portas Edge operacionais:**

```cisco
spanning-tree port type edge bpduguard default
```

**BPDU Filter global — somente com justificativa:**

```cisco
spanning-tree port type edge bpdufilter default
```

**BPDU Filter explícito na interface — evitar sem necessidade específica:**

```cisco
interface ethernet1/10
  spanning-tree bpdufilter enable
```

**Porta trunk para um host que precisa de várias VLANs:**

```cisco
interface ethernet1/11
  description HOST-TRUNK
  switchport
  switchport mode trunk
  spanning-tree port type edge trunk
  spanning-tree bpduguard enable
```

**Porta entre switches, adequada para Bridge Assurance quando suportado:**

```cisco
interface ethernet1/1
  description UPLINK-SWITCH
  switchport
  switchport mode trunk
  spanning-tree port type network
```

**Root Guard em porta apropriada:**

```cisco
interface ethernet1/20
  spanning-tree guard root
```

**Loop Guard global (alternativa de proteção conforme a topologia):**

```cisco
spanning-tree loopguard default
```

**UDLD — exemplo de modo agressivo:**

```cisco
configure terminal
feature udld
interface ethernet1/1
  udld enable
  udld aggressive
```

Exemplo por interface para uma porta compatível, baseado no guia de interfaces Nexus 9000. Ajuste o escopo ao meio físico e à versão: a configuração global de modo agressivo e os padrões de habilitação de fibra e cobre não são intercambiáveis.

**[Atenção]** A configuração de UDLD varia com o tipo de interface e plataforma. Não aplicar cegamente em produção.

### 6.2 Verificação

| Comando | Para que serve |
|---|---|
| `show spanning-tree` | Visualizar instâncias, papéis e estados STP |
| `show spanning-tree vlan 10` | Verificar a topologia da VLAN 10 |
| `show spanning-tree root` | Identificar as Root Bridges |
| `show spanning-tree summary` | Resumo operacional do STP |
| `show running-config spanning-tree` | Conferir as opções STP configuradas |
| `show spanning-tree pathcost method` | Identificar o método de custo em uso |
| `show spanning-tree interface ethernet1/1 detail` | Examinar STP numa interface |
| `show spanning-tree inconsistentports` | Identificar portas bloqueadas por inconsistências |
| `show interface ethernet1/1` | Verificar estado e contadores da interface |
| `show udld ethernet1/1` | Verificar UDLD na interface, quando suportado |
| `show logging logfile` | Consultar eventos e mensagens de diagnóstico |

### 6.3 Troubleshooting: o que procurar

| Sintoma | Hipótese | Verificações iniciais |
|---|---|---|
| Porta de servidor em `err-disabled` | BPDU Guard recebeu BPDU | `show interface`, logs, configuração Edge/Guard |
| Porta em `root-inconsistent` | Root Guard recebeu BPDU superior | `show spanning-tree inconsistentports`, verificar root anunciada |
| Porta em `loop-inconsistent` | Loop Guard deixou de receber BPDUs | Estado STP, vizinho, integridade do enlace |
| Uplink bloqueado inesperadamente | Bridge Assurance incompatível/ausente no outro extremo | Tipo de porta STP, estado do vizinho, BPDUs |
| Interface desativada por UDLD | Suspeita de enlace unidirecional | Estado UDLD, fibra/transceiver, logs |
| Instabilidade ou MAC flapping | Possível loop de camada 2 | Topologia, STP por VLAN, BPDU Filter, logs |

## 7. Cenários de laboratório

### Laboratório A — Edge e BPDU Guard

**Objetivo:** verificar que uma porta Edge não implica automaticamente BPDU Guard.

1. Configurar uma porta Edge para um host.
2. Verificar o estado STP.
3. Habilitar BPDU Guard.
4. Num ambiente isolado, ligar um switch que envie BPDUs.
5. Confirmar a transição para `err-disabled` e analisar os logs.

### Laboratório B — Root Guard

**Objetivo:** impedir que um switch de acesso assuma o papel de Root Bridge.

1. Definir a root esperada para a VLAN 10.
2. Habilitar Root Guard na porta apropriada.
3. Fazer o switch vizinho anunciar uma prioridade superior na eleição (valor numérico menor).
4. Observar `root-inconsistent` e a recuperação após corrigir a prioridade.

### Laboratório C — Loop Guard, Bridge Assurance e UDLD

**Objetivo:** comparar o problema que cada mecanismo resolve.

1. Montar dois ou três switches em laboratório isolado.
2. Observar papéis STP e fluxo de BPDUs.
3. Estudar um cenário de perda de BPDUs, sem provocar loops na rede doméstica.
4. Verificar o efeito do tipo de porta `network` e dos requisitos de Bridge Assurance.
5. Comparar o papel do UDLD na deteção de ligações unidirecionais.

**[Atenção]** A simulação de falhas unidirecionais e de alguns estados STP depende das funcionalidades suportadas pela imagem NX-OS no CML; certos testes podem exigir equipamentos físicos ou uma abordagem demonstrativa.

## 8. Checklist de revisão

- [ ] Explicar a diferença entre STP clássico, RSTP, PVST+ e Rapid PVST+.
- [ ] Explicar por que Rapid PVST+ mantém uma instância por VLAN.
- [ ] Distinguir eleição da root e escolha do caminho até ela.
- [ ] Diferenciar papel, estado e tipo de porta.
- [ ] Explicar proposal/agreement e o papel de uma Alternate Port.
- [ ] Identificar o comportamento de uma porta Edge quando recebe uma BPDU.
- [ ] Diferenciar **BPDU Guard** de **BPDU Filter**.
- [ ] Explicar por que o BPDU Filter por interface pode causar loops.
- [ ] Explicar o estado `root-inconsistent`.
- [ ] Explicar o estado `loop-inconsistent`.
- [ ] Identificar os requisitos de Bridge Assurance.
- [ ] Diferenciar Bridge Assurance, Loop Guard e UDLD.
- [ ] Executar os principais comandos de verificação e interpretar os resultados.

## 9. Fontes e escopo

**Assuntos conferidos nas anotações pessoais:**

- **Páginas 2–3:** RSTP, PVST+, Rapid PVST+, MST e interoperabilidade.
- **Páginas 4–5:** extensões STP e Edge Port.
- **Páginas 5–7:** BPDU Guard, BPDU Filter e Root Guard.
- **Páginas 7–9:** enlaces unidirecionais, Loop Guard e Bridge Assurance.
- **Páginas 10–11:** Bridge Assurance e UDLD, incluindo a recomendação de utilização conjunta.

**Referência principal:** Somit Maloo, Iskren Nikolov e Firas Ahmed. *CCNP and CCIE Data Center Core DCCOR 350-601 Official Cert Guide*, 2ª edição, Cisco Press, ©2024, ISBN 978-0-13-822808-8. Capítulo 2: STP Topology, STP Port Types, STP Extensions, Rapid PVST+, Rapid PVST+ Ports e Spanning Tree Configurations and Verifications, páginas impressas **93–108** (páginas **139–154 do PDF pessoal**).

**Consulta complementar de comandos:** [Cisco Nexus 9000 NX-OS Interfaces Configuration Guide, Release 10.6(x) — Basic Interface Parameters / UDLD](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/106x/configuration/interfaces/cisco-nexus-9000-series-nx-os-interfaces-configuration-guide-release-106x/m_configuring_basic_interface_parameters_93x.html).

> **Nota editorial:** resumo autoral revisado a partir das anotações pessoais e do livro. Os exemplos de configuração e laboratórios não foram executados nesta revisão. Sintaxe, padrões e disponibilidade de recursos devem ser conferidos na plataforma e versão utilizadas; nenhuma conclusão de prática é inferida desta revisão textual.
