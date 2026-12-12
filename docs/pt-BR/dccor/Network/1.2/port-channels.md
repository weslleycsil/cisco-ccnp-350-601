# DCCOR 350-601 — Port Channels e LACP

> **Objetivo de estudo:** blueprint 1.2 — protocolos de switching; foco em agregação de links e LACP.  
> **Referência principal:** *CCNP and CCIE Data Center Core DCCOR 350-601 Official Cert Guide*, 2ª edição, capítulo 2, páginas impressas 117–122.  
> **Base de elaboração:** anotações pessoais de Port Channels, páginas 2–5, confrontadas com o livro.  
> **Convenção:** **[Complemento]** desenvolve conceitos além das anotações; **[Atenção]** destaca distinções ou limites importantes.

## 1. Qual problema o Port Channel resolve?

Considere dois switches ligados por dois cabos Ethernet. Se os links forem independentes e transportarem a mesma VLAN, o [Spanning Tree](spanning-tree.md) pode bloquear um dos caminhos para evitar um loop. Existe redundância física, mas parte da capacidade fica sem uso para o encaminhamento daquela instância STP.

Um **Port Channel** agrega interfaces físicas compatíveis numa interface lógica. O tráfego pode utilizar vários membros, enquanto os protocolos que operam sobre a interface enxergam uma ligação lógica.

```mermaid
flowchart LR
    A["Switch A"]
    B["Switch B"]

    subgraph PC["Port-Channel 10 — agregação lógica"]
        direction TB
        L1["Membro 1<br/>Ethernet1/1 ↔ Ethernet1/1"]
        L2["Membro 2<br/>Ethernet1/2 ↔ Ethernet1/2"]
    end

    A --- L1 --- B
    A --- L2 --- B
```

**Como ler:** cada caminho representa um cabo entre os switches, identificado pelas interfaces nas duas extremidades. Os dois membros formam uma interface lógica em cada switch; a caixa Port-Channel representa o agrupamento, não um equipamento intermediário.


As expressões *link aggregation* e *port aggregation* descrevem essa agregação. **EtherChannel** é a denominação Cisco para essa família de tecnologias; **Port Channel** também é o nome usado para a interface lógica no NX-OS.

### 1.1 Benefícios e limites

| Benefício | Efeito prático | Limite importante |
| --- | --- | --- |
| Capacidade agregada | Diferentes fluxos podem utilizar diferentes membros | Um fluxo normalmente utiliza um único membro |
| Redundância de links | O tráfego pode ser redistribuído após a perda de um membro | A capacidade disponível diminui e pode haver perda transitória de pacotes |
| Integração com STP | O canal é tratado como uma porta lógica | STP ainda pode bloquear o canal inteiro se a topologia exigir |
| Continuidade lógica | A falha de um cabo pode não derrubar a interface lógica | Depende dos membros restantes e dos requisitos de disponibilidade configurados |

**[Atenção]** Port Channel não desativa o STP nem torna qualquer topologia livre de loops. Os membros agregados encaminham conforme o estado do canal lógico na instância STP.

### 1.2 Dois equipamentos lógicos, não necessariamente dois switches

Um canal convencional liga dois sistemas lógicos: switch–switch, servidor–switch ou outro par de equipamentos que suporte agregação compatível.

Distribuir os cabos de um mesmo canal de servidor entre **dois switches independentes** exige uma tecnologia de agregação entre chassis, como **vPC**, no lado desses switches. Dois Nexus independentes não passam a formar um único parceiro de agregação apenas por receberem o mesmo número de `channel-group`.

O funcionamento detalhado de vPC será tratado separadamente. Um Port Channel comum continua sujeito à falha do equipamento ao qual todos os membros estão ligados.

## 2. Interfaces de camada 2 e de camada 3

**[Complemento do livro]** A interface lógica pode ter funções diferentes:

| Tipo | Característica | Exemplo de uso |
| --- | --- | --- |
| Camada 2 | Opera como switchport access ou trunk | Transportar VLANs entre switches |
| Camada 3 | Opera como interface roteada | Interligar equipamentos por uma rede IP |

No canal de camada 3, o endereço IP pertence à interface lógica. Não se atribui um endereço de enlace independente a cada membro como se fossem conexões roteadas separadas.

Cada interface física participa de apenas um canal de cada vez. A configuração precisa ser coerente com a função da interface lógica: não se mistura um membro roteado com um canal de camada 2.

## 3. Agregação estática e LACP

### 3.1 Modo estático — `on`

O modo `on` forma uma agregação estática, sem negociação LACP. Os dois lados precisam estar configurados de maneira compatível.

Isso não significa que desapareçam as verificações locais de compatibilidade do NX-OS. Significa que não existe a troca LACP com o parceiro para negociar a agregação. Um erro de cabeamento ou de configuração remota pode ter consequências que a configuração estática não detecta pela negociação.

**[Atenção]** Nas referências estudadas, o modo padrão ao criar a associação sem selecionar LACP é `on`. Nos exemplos, indique o modo explicitamente para deixar a intenção clara.

### 3.2 LACP — Link Aggregation Control Protocol

O **LACP** permite negociar a participação dos membros no canal por meio de mensagens de controle. Ele aparece associado ao IEEE **802.3ad** em referências históricas e ao IEEE **802.1AX** nas anotações.

No NX-OS, é necessário habilitar a funcionalidade com `feature lacp` para utilizar os modos de negociação. O NX-OS não utiliza **PAgP**, protocolo de agregação encontrado em outras famílias Cisco.

| Modo | Inicia negociação? | Responde ao parceiro? | Usa LACP? |
| --- | --- | --- | --- |
| `active` | Sim | Sim | Sim |
| `passive` | Não | Sim | Sim |
| `on` | Não | Não participa da negociação LACP | Não |

### 3.3 Compatibilidade dos modos

| Lado A | Lado B | Resultado esperado da agregação |
| --- | --- | --- |
| `active` | `active` | Pode formar canal LACP |
| `active` | `passive` | Pode formar canal LACP |
| `passive` | `active` | Pode formar canal LACP |
| `passive` | `passive` | Não inicia a negociação |
| `on` | `on` | Pode formar canal estático |
| `active` ou `passive` | `on` | Não forma uma agregação LACP compatível |

Os resultados positivos pressupõem cabeamento e parâmetros compatíveis. O modo, isoladamente, não comprova que o canal esteja operacional.

**[Atenção]** Uma incompatibilidade não garante que o link opere livremente como porta individual. No contexto Nexus 9000 documentado, a falta de PDUs LACP pode suspender membros. Confira o estado operacional, em vez de interpretar link físico ativo como canal formado.

## 4. Compatibilidade entre os membros

**[Complemento do livro]** Antes de agregar, o NX-OS verifica características das interfaces. Entre os pontos que precisam ser compatíveis estão:

- Função de camada 2 ou camada 3.
- Velocidade e duplex; os membros convencionais estudados operam em full-duplex e com velocidades compatíveis.
- Modo access ou trunk.
- VLAN de acesso, VLAN nativa e lista de VLANs permitidas, conforme a configuração.

O comando `show port-channel compatibility-parameters` ajuda a identificar os critérios exigidos pela plataforma.

Configurações comuns do canal devem ser mantidas na **interface Port-Channel**. Propriedades específicas do membro, como descrição e determinados parâmetros LACP, continuam relacionadas à interface física. Alterar um membro isoladamente não deve ser tratado como forma de atualizar o canal inteiro.

### 4.1 Quantos links podem participar?

As anotações salientam corretamente que o limite depende do hardware e do software. O livro menciona plataformas com agregações de 8 ou 16 membros; a documentação Nexus 9000 consultada apresenta canais com até 32 interfaces, conforme o contexto suportado.

**Não memorize um único número como regra para todo Nexus.** Confirme modelo, versão, limites da funcionalidade e a distinção entre membros ativos e de reserva. Um valor máximo documentado não significa que qualquer combinação de interfaces seja aceita.

## 5. Distribuição de tráfego por hashing

### 5.1 LACP negocia; o hashing escolhe o membro

LACP não distribui os pacotes escolhendo a interface menos ocupada a cada transmissão. A negociação define quais membros podem participar; a distribuição do tráfego utiliza um algoritmo de **hash**.

Conforme a plataforma, configuração e tipo de pacote, o cálculo pode considerar campos como:

- MAC de origem e destino.
- IP de origem e destino.
- Portas TCP/UDP de origem e destino.

Os campos disponíveis e o algoritmo efetivo precisam ser conferidos no equipamento.

### 5.2 Capacidade agregada não é velocidade de um fluxo

Considere um Port Channel com **dois links de 10 Gbps**:

- Vários fluxos podem aproveitar uma capacidade agregada nominal de até 20 Gbps em cada direção.
- Um fluxo, no comportamento convencional por hash, permanece associado a um membro e fica limitado à capacidade desse membro.
- Overhead, gargalos e distribuição desigual podem reduzir a vazão útil.

Manter pacotes do mesmo fluxo no mesmo caminho ajuda a preservar a ordem. Uma transferência única que não ultrapassa aproximadamente a capacidade de um membro não demonstra, por si só, falha do Port Channel.

### 5.3 Por que a distribuição pode ser desigual?

Se o hash considerar apenas MAC de destino e todos os clientes enviarem para o mesmo destino, os pacotes podem selecionar o mesmo membro. Critérios com maior variedade entre os fluxos podem melhorar a distribuição.

Mesmo assim, o hash não garante divisão igual: fluxos distintos podem selecionar o mesmo membro, e um fluxo volumoso pode carregar mais uma interface do que vários fluxos pequenos carregam outra.

Cada equipamento escolhe o membro na sua própria saída. Não se deve presumir que a ida e a volta usem o mesmo cabo.

## 6. Falha de um membro

O canal normalmente pode continuar operacional se restar pelo menos um membro efetivamente agregado. Uma interface apenas fisicamente ativa, mas suspensa ou fora do canal, não satisfaz essa condição.

**[Complemento]** Um requisito de quantidade mínima de membros pode fazer o canal cair mesmo com um link restante. Confira essa configuração ao analisar a disponibilidade.

Quando um membro falha, os fluxos afetados precisam utilizar os membros restantes. Isso reduz a capacidade e pode provocar perda transitória durante a adaptação. Não confunda resiliência com garantia de perda zero.

## 7. Exemplo de configuração — NX-OS

Exemplo autoral para dois switches com `Ethernet1/1` e `Ethernet1/2` disponíveis e ligados entre si. Ajuste VLANs, portas e sintaxe ao laboratório. As VLANs 10 e 20 devem existir nos dois lados.

### 7.1 Canal de camada 2 com LACP

Aplicar uma configuração equivalente em ambos os equipamentos:

```cisco
configure terminal
feature lacp

interface port-channel10
  description LACP-PARA-SWITCH-VIZINHO
  switchport
  switchport mode trunk
  switchport trunk allowed vlan 10,20
  no shutdown

interface ethernet1/1-2
  description MEMBRO-PO10
  switchport
  switchport mode trunk
  switchport trunk allowed vlan 10,20
  channel-group 10 mode active
  no shutdown
```

O exemplo usa `active` nos dois lados, combinação válida. Um dos lados pode ser `passive`, desde que o outro inicie a negociação. Em um trunk entre switches, não configure Edge apenas por estar usando Port Channel.

O número 10 identifica o canal local; esse número não precisa ser igual no parceiro para a negociação LACP, embora usar a mesma identificação facilite a operação. O parceiro lógico e os parâmetros da agregação precisam ser corretos.

### 7.2 Alternativa estática

Para um canal estático, a associação dos membros usa:

```cisco
channel-group 10 mode on
```

Esse trecho é uma alternativa ao modo LACP, não um comando a executar em seguida para converter um canal ativo. Planeje a remoção e recriação das associações conforme a versão, com as duas extremidades alinhadas.

## 8. Verificação e troubleshooting

| Comando | O que verificar |
| --- | --- |
| `show port-channel summary` | Estado lógico e participação efetiva de cada membro |
| `show port-channel compatibility-parameters` | Critérios de compatibilidade |
| `show interface port-channel10` | Estado, contadores e informações da interface lógica |
| `show interface ethernet1/1` | Estado físico, erros e contadores do membro |
| `show lacp neighbor` | Identidade do parceiro LACP nos links |
| `show lacp counters` | Troca de mensagens LACP |
| `show port-channel load-balance` | Critério de distribuição configurado |
| `show spanning-tree vlan 10` | Papel e estado do Port Channel na instância STP |
| `show running-config interface port-channel10` | Configuração lógica |
| `show logging logfile` | Eventos de incompatibilidade, suspensão ou falha |

Confirme a sintaxe na versão utilizada. Leia a legenda produzida por `show port-channel summary`: os indicadores de membro agregado, suspenso ou individual são mais úteis que verificar apenas se a porta física está `up`.

| Sintoma | Hipótese inicial | Como investigar |
| --- | --- | --- |
| Membros ativos fisicamente, canal não formado | `passive/passive`, LACP ausente ou parceiro incorreto | Modos, vizinhos, contadores e cabeamento |
| Um membro não participa | Incompatibilidade de parâmetros | Configurações lógica e física, critérios de compatibilidade |
| Quase todo tráfego num membro | Pouca diversidade dos campos do hash | Critério de distribuição e variedade dos fluxos |
| Canal cai após perda de um link | Nenhum membro agregado restante ou mínimo de membros | Estado dos sobreviventes e configuração do canal |
| Canal L2 aparece bloqueado | STP identificou outro caminho preferível | Topologia da VLAN e papel do canal |

## 9. Prática proposta

Roteiro autoral, ainda não executado:

1. Criar o canal LACP entre dois Nexus, começando com dois membros.
2. Confirmar que os dois estão agregados e que STP mostra a interface lógica.
3. Comparar `active/active` com `active/passive`.
4. Testar `passive/passive` num ambiente isolado e observar a ausência de negociação iniciada.
5. Restaurar uma combinação válida e desligar um membro; verificar canal, contadores e conectividade.
6. Comparar um fluxo com vários fluxos diferentes antes de concluir algo sobre o balanceamento.
7. Introduzir uma incompatibilidade de VLAN ou modo em laboratório e identificar o diagnóstico.

A imagem do CML pode não reproduzir capacidade, hashing e características de hardware de um Nexus físico. Use-a para validar configuração e estados suportados; não trate o resultado como teste de desempenho do equipamento real.

## 10. Checklist de revisão

- [ ] Explicar por que o STP enxerga o Port Channel como uma porta lógica.
- [ ] Diferenciar agregação comum e agregação entre chassis.
- [ ] Distinguir `active`, `passive` e `on`.
- [ ] Explicar por que `passive/passive` não inicia a negociação.
- [ ] Identificar a necessidade de `feature lacp` e a ausência de PAgP no NX-OS.
- [ ] Conferir compatibilidade e participação efetiva dos membros.
- [ ] Diferenciar capacidade agregada e capacidade de um fluxo.
- [ ] Explicar por que o hash pode distribuir tráfego de modo desigual.
- [ ] Verificar o impacto da perda de um membro.
- [ ] Interpretar os estados exibidos por `show port-channel summary`.

## 11. Referências e escopo

- **Anotações pessoais:** *Implement Datacenter Switching Protocols — Port Channels*, páginas 2–5. Agregação, relação com STP, benefícios, hashing, limites de membros e modos LACP.
- **Livro principal:** Somit Maloo, Iskren Nikolov e Firas Ahmed. *CCNP and CCIE Data Center Core DCCOR 350-601 Official Cert Guide*, 2ª edição, Cisco Press, ©2024, ISBN 978-0-13-822808-8. Capítulo 2, seções **Port Channels** e **Port Channel Load Balance**, páginas impressas **117–122**; páginas **163–168 do PDF pessoal**. A página 122 também introduz vPC.
- **Consulta de plataforma:** [Cisco Nexus 9000 NX-OS Interfaces Configuration Guide, Release 10.6(x) — Configuring Port Channels](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/106x/configuration/interfaces/cisco-nexus-9000-series-nx-os-interfaces-configuration-guide-release-106x/m_configuring_port_channels_93x.html).

Este texto é um resumo autoral. A referência de plataforma complementa os limites e comportamentos específicos que variam em relação ao contexto do livro. Exemplos de configuração e prática precisam ser validados na imagem e versão utilizadas; a elaboração deste resumo não representa prática concluída.
