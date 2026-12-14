# DCCOR 350-601 — Virtual Port Channels (vPC)

> **Objetivo de estudo:** blueprint 1.2 — protocolos de switching; foco em vPC.  
> **Referência principal:** *CCNP and CCIE Data Center Core DCCOR 350-601 Official Cert Guide*, 2ª edição, capítulo 2, páginas impressas 122–139.  
> **Base de elaboração:** anotações pessoais de Virtual Port Channels, páginas 2–11, confrontadas com o livro.  
> **Convenção:** **[Complemento do livro]** desenvolve conceitos além das anotações; **[Atenção]** destaca distinções importantes.

## 1. Qual problema o vPC resolve?

Um [Port Channel convencional](port-channels.md) agrega vários cabos, mas continua dependente dos sistemas aos quais seus membros estão conectados. Se todos os links de um servidor terminarem no mesmo switch, a perda desse switch interrompe a conexão, mesmo que os cabos estejam íntegros.

O **Virtual Port Channel (vPC)** permite distribuir uma agregação de camada 2 entre **dois switches Nexus**. Para o equipamento conectado, os links pertencem ao mesmo parceiro lógico de agregação. Esse equipamento pode ser um switch ou servidor com suporte à agregação compatível; não precisa executar vPC.

Com os dois caminhos operacionais, ambos podem encaminhar tráfego. Isso permite aproveitar os links do agregado e oferece redundância de equipamento, além da redundância de cabos. A distribuição continua sujeita ao hashing: um fluxo não passa a utilizar a soma das velocidades de todos os membros.

**[Atenção]** Os peers mantêm **planos de controle e gerenciamento independentes**. A expressão “um único switch lógico” descreve a apresentação ao parceiro de agregação; não significa uma configuração única, um único processo de roteamento ou um único plano de controle para os dois Nexus.

## 2. Componentes e topologia

![Componentes do vPC: peers, domínio, peer-link, keepalive, member ports e orphan port](images/vpc-componentes.png)

*Diagrama fornecido pelo autor nas anotações de estudo; terminologia e representação de componentes Cisco.*

**Como ler:** os dois switches centrais são os peers. O caminho superior pela rede de camada 3 representa o **keepalive**; a conexão entre os peers transporta controle e sincronização. Na parte inferior, o equipamento conectado aos dois peers utiliza um **Port Channel convencional** do seu ponto de vista. A **orphan port** atende uma conexão que não faz parte dessa agregação distribuída.

| Componente | Função |
| --- | --- |
| **vPC peers** | Os dois Nexus que oferecem a agregação distribuída |
| **vPC domain** | Agrupa o par e seus componentes; ambos usam o mesmo domain ID |
| **vPC peer-link** | Port Channel de camada 2 entre os peers; transporta sincronização, controle e tráfego de dados necessário |
| **vPC peer-keepalive** | Comunicação IP para verificar se o outro peer está vivo, importante para interpretar a perda do peer-link |
| **vPC member port** | Porta pertencente à parte local da agregação vPC, associada a um Port Channel com `vpc <id>` |
| **vPC** | A agregação lógica cujos links estão distribuídos pelos dois peers |
| **Orphan port / device** | Conexão/dispositivo em uma VLAN do vPC, ligado a apenas um peer por uma interface ou canal que não integra o vPC |

Um domínio contém dois peers. Cada Nexus participa de um domínio vPC; isso não limita o domínio a um único agregado: vários vPCs podem atender diferentes equipamentos.

O **domain ID**, o **vPC ID** e o **número local do Port Channel** têm funções distintas. Nos exemplos de configuração da seção 9, domínio 20 identifica o par, enquanto vPC 30 associa as duas partes da conexão ao dispositivo. O parceiro remoto mantém sua própria numeração local de Port Channel.

## 3. Peer-link e peer-keepalive

### 3.1 Peer-link: sincronização e tráfego entre peers

O peer-link é um Port Channel trunk central para a operação do domínio. O **Cisco Fabric Services over Ethernet (CFSoE)** transporta informações de controle e sincronização entre os peers, incluindo informações de encaminhamento MAC, IGMP snooping e verificações de consistência.

Ele também pode carregar tráfego de dados, como cópias de broadcast/multicast e tráfego destinado a dispositivos orphan. Se os peers oferecem serviços de camada 3, há ainda mensagens relacionadas a esses serviços.

**[Atenção]** Sincronizar estado e verificar consistência não significa copiar automaticamente toda a configuração. VLANs, trunks e demais parâmetros precisam ser configurados de maneira compatível nos dois Nexus.

As VLANs usadas pelos vPCs precisam existir em ambos os peers e estar permitidas nos trunks correspondentes, inclusive no peer-link. O livro recomenda redundância física no peer-link e, no contexto estudado, pelo menos dois links de 10 Gbps em módulos distintos, quando disponíveis. Dimensionamento, interfaces e limites efetivos dependem da plataforma.

### 3.2 Keepalive: verificar a disponibilidade do peer

O keepalive utiliza conectividade de **camada 3**, frequentemente por uma rede de gerenciamento ou VRF dedicada. Pode atravessar uma rede IP; não exige necessariamente um cabo direto entre os Nexus.

Sua função é verificar a disponibilidade do peer, especialmente quando o peer-link falha. **Não substitui o peer-link, não sincroniza as tabelas MAC e não transporta o tráfego dos usuários como caminho alternativo.**

O caminho IP do keepalive deve ser independente do peer-link. Se ambos dependerem da mesma conexão, uma única falha remove a comunicação principal e a forma de verificar se o outro equipamento continua vivo.

## 4. Primary, secondary e LACP

Os peers elegem os papéis **primary** e **secondary**. Na eleição, uma menor `role priority` tem preferência. A eleição é **não preemptiva**: o retorno de um equipamento com prioridade preferencial não implica que ele retome imediatamente o papel operacional de primary.

Esses papéis coordenam controle e comportamento diante de falhas. **Secondary não significa equipamento ocioso:** em condições normais, os dois peers encaminham tráfego pelos seus membros do vPC.

Para LACP, o par apresenta uma identidade comum de sistema ao equipamento conectado. É isso que permite reunir num mesmo agregado links que terminam em chassis diferentes. Apenas configurar o mesmo `channel-group` em dois Nexus independentes não produz esse resultado.

**[Atenção]** Prioridade de papel vPC, prioridade do sistema LACP e prioridade de bridge STP são parâmetros distintos. Ser vPC primary não torna automaticamente o equipamento root bridge nem HSRP active.

## 5. Encaminhamento e prevenção de loops

### 5.1 Preferência por saída local

Quando existe uma saída local apropriada e operacional, o peer procura encaminhar por ela, evitando atravessar desnecessariamente o peer-link. Assim, o peer-link não precisa transportar todo o tráfego de cada vPC.

**[Complemento do livro]** A prevenção de loops inclui uma restrição importante: em operação normal, um quadro recebido pelo peer-link **não é reenviado para um vPC que também tem o caminho correspondente disponível no outro peer**. Isso evita que cópias retornem à rede por outro membro da mesma topologia.

Considere um broadcast recebido pelo Nexus A: ele pode encaminhar uma cópia aos destinos locais e outra pelo peer-link. O Nexus B pode atender portas orphan locais, mas não deve reenviar uma cópia redundante pelos vPCs já atendidos pelo Nexus A.

Não transforme essa regra em “tráfego recebido pelo peer-link nunca sai por vPC”. Existem situações de falha de membros nas quais o encaminhamento pelo peer-link é necessário para alcançar um destino. O estado dos links faz parte da decisão.

### 5.2 O STP continua necessário

vPC permite utilizar os links do agregado sem que o STP bloqueie um deles apenas por terminarem em Nexus diferentes. Isso **não elimina o STP** nem protege qualquer ligação adicional contra loops.

Na operação básica descrita no livro, o primary participa do envio de BPDUs nas conexões vPC; o secondary coordena informações pelo peer-link. Portas fora do vPC continuam exigindo análise normal de STP.

O recurso opcional **peer-switch** permite apresentar o par como uma única raiz STP nas condições de topologia e configuração apropriadas, com ambos os peers gerando BPDUs. Deve ser configurado nos dois peers e acompanhado de prioridades STP coerentes. Ele não unifica seus planos de controle.

## 6. Consistência entre os peers

**[Complemento do livro]** Os dois Nexus precisam concordar sobre parâmetros que afetam a operação do vPC. Existem verificações globais, por interface e por VLAN.

| Categoria | Consequência geral da inconsistência |
| --- | --- |
| **Type 1** | Pode suspender o vPC ou os elementos afetados para evitar uma operação incompatível |
| **Type 2** | Gera indicação de inconsistência; não provoca a mesma suspensão automática da categoria Type 1 |

Entre os pontos a conferir estão modo de interface, trunk, VLANs permitidas, MTU e parâmetros STP. Uma divergência específica de VLAN pode afetar somente as VLANs envolvidas, enquanto uma incompatibilidade de âmbito mais amplo tem impacto maior.

A classificação exata de alguns parâmetros varia entre versões. Leia a saída das verificações no equipamento. **Type 2 não significa que a diferença seja inofensiva**: ainda pode afetar tráfego e precisa ser investigada.

## 7. Comportamento diante de falhas

| Situação | Interpretação e efeito esperado |
| --- | --- |
| Perda de um membro do agregado ao dispositivo | O tráfego pode continuar pelos membros restantes; há redução de capacidade e possível perda transitória |
| Perda de um peer | O dispositivo pode continuar conectado pelo peer sobrevivente, desde que os caminhos necessários permaneçam operacionais |
| Peer-link perdido, keepalive alcançável | O peer remoto está vivo; o secondary suspende seus membros vPC para evitar operação dual-active |
| Porta orphan ou peer que a atende indisponível | A conexão não ganha redundância de chassis por estar numa VLAN de vPC; o resultado depende de onde o dispositivo está conectado e dos caminhos restantes |

Suspender membros vPC não equivale a desligar todas as interfaces do secondary. Portas orphan precisam de análise própria: não presuma que sejam automaticamente suspensas junto com os vPCs.

**[Atenção]** O keepalive não é um mecanismo de consenso que resolve qualquer combinação de falhas. Perder a comunicação entre peers exige analisar a sequência dos eventos, a disponibilidade real de cada equipamento e os mecanismos de recuperação configurados. Evite resumir isso a “o primary sempre fica ativo e o secondary sempre desliga”.

## 8. Peer-gateway, peer-switch e sincronização ARP

São recursos com finalidades diferentes:

| Recurso | Problema que trata |
| --- | --- |
| **`peer-gateway`** | Permite encaminhamento local de camada 3 para quadros destinados ao MAC de gateway do outro peer, evitando travessia desnecessária pelo peer-link |
| **`peer-switch`** | Trata a apresentação e participação do par no STP |
| **`ip arp synchronize`** | Habilita sincronização de entradas ARP entre peers |

**[Complemento do livro]** No cenário de HSRP sobre vPC apresentado no capítulo, ambos os peers podem encaminhar localmente tráfego destinado ao MAC virtual, embora mantenham os papéis de controle HSRP. O papel HSRP e o papel vPC não são a mesma eleição. `peer-gateway` trata também o caso de quadros destinados ao MAC próprio do outro peer; não é sinônimo de HSRP active-active.

### 8.1 Existe vPC de camada 3?

**Não: o vPC é um Port Channel de camada 2. Um Port Channel roteado existe, mas não pode ser distribuído entre os dois Nexus como um vPC de camada 3.** O livro faz essa distinção explicitamente no capítulo 2, página impressa **134** (página **180 do PDF pessoal**).

| Situação | Onde fica a função de camada 3? | É vPC? |
| --- | --- | --- |
| **Port Channel L3 convencional** | Na interface `port-channel` roteada, com `no switchport` e endereço IP | Não; o canal termina em um sistema lógico em cada extremidade |
| **Port Channel L2 associado a vPC** | O canal é um `switchport` access ou trunk; não recebe endereço IP como interface roteada | Sim; os links podem terminar nos dois peers |
| **VLAN transportada por vPC, com gateway nos Nexus** | Nas SVIs (`interface vlan`), configuradas separadamente em cada peer | O transporte é vPC L2; o roteamento ocorre nas SVIs |

Por exemplo, um servidor pode enviar tráfego para outra sub-rede por um vPC trunk que transporta a VLAN 100. O servidor entrega o pacote IP num quadro Ethernet destinado ao MAC do gateway. O Nexus que recebe esse quadro pode encaminhá-lo em camada 3 pela sua SVI da VLAN 100, conforme a configuração de gateway. **Transportar um pacote que será roteado não transforma o canal de entrada em uma interface roteada.**

Assim, estas configurações representam funções diferentes:

```cisco
! Port Channel L3 convencional: exemplo isolado, sem vPC
interface port-channel40
  no switchport
  ip address 192.0.2.1/30

! Port Channel L2 associado ao vPC: nos peers
interface port-channel30
  switchport
  switchport mode trunk
  switchport trunk allowed vlan 100
  vpc 30
```

Os trechos são ilustrativos e não formam uma topologia completa. Não combine `no switchport`, endereço IP e `vpc 30` para tentar criar um canal roteado distribuído.

### 8.2 E a expressão “Layer 3 over vPC”?

**[Complemento de documentação oficial]** A Cisco usa essa expressão para cenários de roteamento sobre VLANs transportadas pelo vPC, inclusive adjacências com os peers em plataformas e versões compatíveis. O recurso `layer3 peer-router` atende determinados cenários desse tipo. Ele **não converte o Port Channel vPC em uma interface L3**: o canal continua L2, e o roteamento utiliza interfaces de camada 3, como SVIs.

O livro recomenda enlaces roteados separados para adjacências com roteadores e apresenta uma restrição geral de roteamento dinâmico com peers sobre vPC. Para uma implementação, essa restrição precisa ser confrontada com o suporte da plataforma e versão: a documentação Cisco descreve cenários suportados com recursos específicos. Para este resumo, a distinção essencial é **Port Channel L3 convencional ≠ roteamento sobre um vPC L2**.

O keepalive também utilizar IP e os peers possuírem recursos como HSRP e peer-gateway não alteram a natureza L2 do vPC.

## 9. Configuração e verificação — pontos de referência

A sequência de estudo é: habilitar funcionalidades, criar o domínio, estabelecer keepalive IP, configurar o peer-link e associar os canais dos dispositivos aos respectivos vPC IDs.

Trechos autorais de referência para NX-OS; **não constituem uma configuração completa nem um laboratório executado**. Pressupõem VLANs existentes, conectividade de gerenciamento e membros físicos dos canais já configurados de forma compatível.

### 9.1 Domínio e keepalive

No Nexus A, com endereço de gerenciamento `192.0.2.1`:

```cisco
feature vpc
feature lacp
vpc domain 20
  role priority 100
  peer-keepalive destination 192.0.2.2 source 192.0.2.1 vrf management
```

No Nexus B, com endereço de gerenciamento `192.0.2.2`:

```cisco
feature vpc
feature lacp
vpc domain 20
  role priority 200
  peer-keepalive destination 192.0.2.1 source 192.0.2.2 vrf management
```

Os endereços são exemplos. A VRF indicada precisa oferecer conectividade IP entre origem e destino, sem depender do peer-link.

### 9.2 Função dos canais

Configuração lógica equivalente nos dois peers:

```cisco
interface port-channel10
  description PEER-LINK
  switchport
  switchport mode trunk
  switchport trunk allowed vlan 100,200
  vpc peer-link
  no shutdown

interface port-channel30
  description VPC-PARA-DISPOSITIVO
  switchport
  switchport mode trunk
  switchport trunk allowed vlan 100,200
  vpc 30
  no shutdown
```

O `port-channel10` é a conexão entre os Nexus. O `port-channel30` atende o dispositivo, e o comando `vpc 30` associa suas partes nos dois peers. Os membros físicos ainda precisam ser associados aos canais com configuração compatível; consulte o exemplo de [Port Channels e LACP](port-channels.md#7-exemplo-de-configuracao-nx-os).

### 9.3 O que verificar

| Comando | Verificação |
| --- | --- |
| `show vpc brief` | Adjacência entre peers, consistência, peer-link e estado dos vPCs |
| `show vpc role` | Papel operacional e identidade do domínio |
| `show vpc peer-keepalive` | Estado e parâmetros da comunicação keepalive |
| `show vpc consistency-parameters global` | Compatibilidade de parâmetros globais |
| `show vpc consistency-parameters interface port-channel30` | Compatibilidade do canal associado ao vPC |
| `show port-channel summary` | Canais e participação dos membros físicos |
| `show lacp neighbor` | Identidade do parceiro de agregação |
| `show spanning-tree vlan 100` | Root, papéis e estados STP da VLAN |
| `show running-config vpc` | Configuração do domínio |

Confira a sintaxe na versão utilizada. Link físico `up` não comprova adjacência vPC formada, consistência bem-sucedida ou membros agregados.

## 10. Checklist de revisão

- [ ] Explicar a diferença entre Port Channel comum e vPC.
- [ ] Explicar por que os Nexus continuam com planos de controle independentes.
- [ ] Identificar domínio, peers, peer-link, keepalive, membros e orphan ports.
- [ ] Diferenciar domain ID, vPC ID e número de Port Channel.
- [ ] Distinguir sincronização pelo peer-link e verificação de disponibilidade pelo keepalive.
- [ ] Explicar por que primary e secondary podem encaminhar simultaneamente.
- [ ] Relacionar encaminhamento local e prevenção de duplicação pelo peer-link.
- [ ] Distinguir Type 1 e Type 2 e verificar o âmbito da inconsistência.
- [ ] Explicar a suspensão no secondary quando o peer-link falha e o outro peer continua vivo.
- [ ] Diferenciar peer-gateway, peer-switch e sincronização ARP.
- [ ] Distinguir Port Channel L3, vPC L2 e roteamento por SVIs sobre VLANs do vPC.

## 11. Referências e escopo

- **Livro principal:** Somit Maloo, Iskren Nikolov e Firas Ahmed. *CCNP and CCIE Data Center Core DCCOR 350-601 Official Cert Guide*, 2ª edição, Cisco Press, ©2024, ISBN 978-0-13-822808-8. Capítulo 2: **Virtual Port Channel**, componentes, papéis, consistência, loop avoidance, interação com HSRP, peer-gateway e comandos. Páginas impressas **122–139**, correspondentes às páginas **168–185 do PDF pessoal**.
- **Anotações pessoais:** *Implement Datacenter Switching Protocols — Virtual Port Channels*, páginas **2–11**: benefícios, componentes, CFSoE, papéis, keepalive e recursos opcionais.

- **Consulta de plataforma — camada 3:** [Cisco — Understand Virtual Port Channel (vPC) Enhancements](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/nx-os-software/217274-understand-virtual-port-channel-vpc-en.html), seção *Routing/Layer 3 over vPC (Layer3 Peer Router)*. Complementa a restrição geral do livro sem alterar a definição de vPC como canal L2.

Texto, tabelas e exemplos são autorais. O diagrama de componentes foi fornecido pelo autor para ilustrar este resumo. Os PDFs pessoais não integram a publicação. Resumo revisado pelo autor em **13/12/2026**; sua elaboração não representa prática concluída.
