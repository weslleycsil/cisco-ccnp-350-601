# DCCOR 350-601 — Redundância de gateway: HSRP e VRRP

> **Objetivo de estudo:** blueprint **1.1.d — FHRP**. A identificação **1.3** usada no acompanhamento pessoal corresponde à unidade de estudo, não ao objetivo 1.3 do exame.  
> **Referência principal:** *CCNP and CCIE Data Center Core DCCOR 350-601 Official Cert Guide*, 2ª edição, capítulo 1, páginas impressas 69–84.  
> **Base de elaboração:** anotações pessoais de First-Hop Redundancy Protocols, páginas 2–8.  
> **Estado editorial:** revisado pelo autor em **13/12/2026**. Exemplos não executados em laboratório.

## 1. Por que precisamos de redundância de primeiro salto?

Um host pode ter uma rede local funcionando e ainda perder o acesso a outras sub-redes se seu gateway falhar. Ter dois roteadores conectados à VLAN não resolve isso automaticamente: o host continua enviando os pacotes ao endereço configurado como gateway.

Os **First-Hop Redundancy Protocols (FHRPs)** permitem que equipamentos ofereçam uma identidade virtual de gateway. O host utiliza essa identidade, enquanto os participantes coordenam quem assume seu atendimento. O foco deste resumo é **HSRP** e **VRRP**.

Considere uma VLAN com estes endereços:

| Elemento | Endereço de exemplo |
| --- | --- |
| SVI do SW1 | `192.168.10.2/24` |
| SVI do SW2 | `192.168.10.3/24` |
| Gateway virtual | `192.168.10.1` |
| Host | `192.168.10.50/24`, gateway `192.168.10.1` |

Os switches mantêm seus endereços próprios. O endereço virtual representa o serviço redundante. Se houver uma troca de responsável, não é necessário reconfigurar o gateway nos hosts.

**Atenção:** redundância do gateway não garante conectividade completa até o destino. Rotas, uplinks, VLANs e caminhos de camada 2 também precisam estar operacionais. Uma transição pode causar perda temporária de pacotes; “transparente ao host” não significa perda zero.

## 2. HSRP: grupo, IP virtual e papéis

O **Hot Standby Router Protocol (HSRP)** é um protocolo Cisco. Um grupo representa um roteador virtual, com IP virtual e MAC virtual. Na operação convencional, os papéis são:

- **Active:** atende o gateway virtual, responde às solicitações ARP pelo endereço virtual e encaminha os pacotes enviados ao MAC virtual.
- **Standby:** acompanha o active e pode assumir sua função quando ele falha ou quando as condições configuradas determinam uma troca.
- **Outros participantes:** podem integrar o grupo sem ocupar esses dois papéis naquele momento.

Para alcançar outra sub-rede, o host consulta sua tabela de rotas e seleciona o gateway. Em IPv4, usa ARP para descobrir o MAC associado ao IP virtual. O quadro tem como destino esse **MAC virtual**, mas o pacote IP mantém o endereço do destino final. O active recebe o quadro e roteia o pacote.

Na troca de active, a identidade virtual permanece. A rede precisa ajustar o encaminhamento até o novo responsável; os hosts continuam usando o mesmo gateway.

### 2.1 Eleição, prioridade e preemption

Uma **prioridade maior** tem preferência para active; o padrão estudado no NX-OS é **100**. A prioridade expressa a preferência, mas não significa que um equipamento que retorna vá retirar automaticamente um active saudável.

A opção **`preempt`** permite assumir o papel de active quando o participante tem prioridade superior ao active atual. No contexto do livro, a preempção HSRP vem **desabilitada**. Pode-se aplicar um atraso para permitir que interfaces e roteamento se estabilizem antes da retomada.

Diferencie duas situações: assumir após a falha do active é failover; substituir um active ainda operacional por preferência de prioridade envolve preempção.

### 2.2 Mensagens e temporizadores

Os participantes trocam mensagens de controle. **Hello** anuncia estado e prioridade; **Coup** participa da tomada do papel active; **Resign** indica a renúncia ao papel.

Nas anotações, os valores usuais de HSRP são **hello de 3 segundos** e **hold de 10 segundos**. Hello é o intervalo entre anúncios; hold é o tempo de validade das informações recebidas, não uma pausa obrigatória adicional após cada hello. O comportamento real depende da configuração e dos mecanismos de detecção utilizados.

Reduzir temporizadores pode acelerar a detecção, mas exige avaliar estabilidade, capacidade e suporte da plataforma. Verifique os valores operacionais, em vez de assumir que todo grupo usa os padrões.

### 2.3 HSRPv1 e HSRPv2

| Característica IPv4 | HSRPv1 | HSRPv2 |
| --- | --- | --- |
| Grupos | 0–255 | 0–4095 |
| Multicast de controle | `224.0.0.2` | `224.0.0.102` |
| Transporte | UDP 1985 | UDP 1985 |
| Faixa de MAC virtual | `0000.0c07.ac00`–`0000.0c07.acff` | `0000.0c9f.f000`–`0000.0c9f.ffff` |

O NX-OS apresentado no livro usa versão 1 por padrão. As versões **não interoperam no mesmo grupo**; configure os participantes de maneira coerente. Alterar a versão reinicializa o grupo e muda sua identidade MAC virtual.

O HSRPv2 também é necessário para o uso de HSRP IPv6 tratado nas anotações. Isso não significa reutilizar ARP ou os endereços multicast IPv4 em IPv6.

## 3. Tracking: gateway vivo, saída indisponível

O active pode continuar enviando hellos pela VLAN mesmo após perder seu uplink para o restante da rede. Nesse caso, seus vizinhos ainda o consideram vivo, mas ele pode não oferecer uma saída útil.

O **tracking** associa o estado de uma interface ou objeto à prioridade HSRP. Exemplo conceitual:

- SW1 tem prioridade 110 e SW2 tem 100.
- Uma falha acompanhada reduz a prioridade do SW1 em 20, para 90.
- Com a preempção apropriada, o SW2, agora preferencial, pode assumir.

O decremento precisa ser suficiente para alterar a ordem desejada. Reduzir 110 para 105 não torna um participante de prioridade 100 preferível.

**Atenção:** acompanhar o estado físico de uma interface não detecta necessariamente uma falha remota. Escolha um objeto que represente a disponibilidade que se deseja proteger e confira as rotas alternativas existentes.

## 4. HSRP e STP: por que alinhar active e root?

Esta seção considera uma **topologia tradicional de camada 2**, com caminhos redundantes sujeitos ao STP, sem o encaminhamento especial de vPC.

### 4.1 Duas decisões independentes

| Protocolo | Decisão |
| --- | --- |
| **STP** | Define uma topologia L2 sem loops e quais portas encaminham ou ficam em estado alternativo/descartando |
| **HSRP** | Define qual participante atende o gateway virtual do grupo |

O STP não escolhe o active HSRP. O HSRP não escolhe a root bridge nem desbloqueia um uplink. Por isso, configurações independentes podem produzir um caminho funcional, mas desnecessariamente longo.

### 4.2 Lendo a imagem: papéis desalinhados

![Topologia com SW1 como root STP e SW2 como active HSRP para as VLANs 10 e 20](images/hsrp-stp-desalinhados.png)

*Diagrama Cisco fornecido pelo autor para ilustrar o desalinhamento entre os papéis STP e HSRP. Os rótulos superiores identificam SW1 à esquerda e SW2 à direita.*

Na topologia ilustrada, **SW1 é root STP** para as VLANs 10 e 20, enquanto **SW2 é active HSRP** dessas VLANs. Os bloqueios indicados fazem o caminho de camada 2 chegar ao lado do SW1 antes de alcançar o gateway no SW2.

Acompanhe o envio de um host para uma rede remota:

1. O host entrega o pacote num quadro destinado ao **MAC virtual HSRP**.
2. O switch de acesso encaminha o quadro pelo caminho L2 disponível. No exemplo, esse caminho leva ao SW1.
3. SW1 ser root STP não o torna responsável pelo gateway virtual: o active é SW2. Na operação convencional ilustrada, SW1 comuta o quadro até SW2 pelo enlace entre os switches de distribuição.
4. SW2 recebe o quadro destinado ao gateway virtual e roteia o pacote em direção ao core.

O caminho inclui, portanto, **acesso → SW1 → SW2 → core**. A travessia entre SW1 e SW2 acrescenta uso de banda e uma etapa ao encaminhamento.

**Atenção:** não é o STP que encaminha cada pacote “para a root”. O STP estabelece estados de portas; depois, os switches encaminham quadros conforme a tabela MAC e os caminhos permitidos. A passagem por SW1 decorre da topologia e dos estados mostrados no exemplo. A root não é um destino obrigatório de todo tráfego de toda rede.

### 4.3 O que melhora ao alinhar os papéis?

Se **SW1 também for active HSRP** da VLAN, ele pode receber e rotear o quadro diretamente no ponto ao qual o caminho L2 já o entregou. No cenário ilustrado, o caminho fica **acesso → SW1 → core**, evitando atravessar o enlace entre os switches de distribuição apenas para alcançar o active.

Por isso, a recomendação é manter **root STP e active HSRP no mesmo switch para cada VLAN**, com o segundo switch preparado como root secundária e standby.

Isso é uma recomendação de **eficiência do desenho**, não uma exigência para formar o grupo HSRP. Papéis desalinhados podem funcionar, mas produzem caminhos menos eficientes, dependendo da topologia. Em uma falha, também pode haver desalinhamento temporário enquanto os protocolos convergem.

### 4.4 Distribuir VLANs sem perder o alinhamento

Não é necessário concentrar todas as VLANs no mesmo equipamento:

| VLAN | Root STP / active HSRP preferidos | Root secundária / standby preferidos |
| --- | --- | --- |
| 10 | SW1 | SW2 |
| 20 | SW2 | SW1 |

Assim, os dois switches atendem tráfego em operação normal, mas cada VLAN mantém seu caminho L2 alinhado ao gateway. É uma distribuição **entre VLANs/grupos**, não balanceamento automático de um único grupo HSRP entre active e standby.

As prioridades trabalham em sentidos diferentes: **menor prioridade de bridge favorece root STP; maior prioridade HSRP favorece active**. Os números não precisam coincidir. Também não é obrigatório que o número do grupo seja igual ao número da VLAN; usar a mesma identificação facilita a operação.

Com MST, o alinhamento precisa considerar a instância que reúne as VLANs: a escolha de root ocorre por instância, exigindo coerência com os gateways das VLANs mapeadas.

## 5. HSRP com vPC: uma distinção importante

![HSRP com vPC: os dois peers encaminham localmente o tráfego da VLAN 3 em direção ao core](images/hsrp-vpc-encaminhamento-local.png)

*Diagrama Cisco fornecido pelo autor. As setas mostram que o tráfego pode seguir pelo peer que o recebeu em direção ao core. O símbolo sobre o caminho entre peers destaca que não é necessário atravessar o peer-link apenas para alcançar o active HSRP; não representa uma falha física do peer-link nem uma proibição de todo tráfego por ele.*

O livro, no capítulo 2, página impressa 131, descreve um comportamento específico: em um par vPC, **os dois peers podem encaminhar localmente tráfego destinado ao MAC virtual HSRP**, mesmo mantendo os papéis active e standby no protocolo.

Assim, não aplique diretamente o desenho tradicional da seção anterior ao par vPC. Um peer standby HSRP não precisa atravessar o peer-link apenas porque o outro peer é active. Os mecanismos de encaminhamento do vPC procuram evitar essa travessia desnecessária.

Isso não significa dois actives HSRP no mesmo grupo. Tampouco significa que vPC primary, HSRP active e root STP sejam o mesmo papel. Consulte o [resumo de vPC](../1.2/virtual-port-channels.md) para peer-gateway, peer-switch e a distinção entre canal L2 e roteamento nas SVIs.

## 6. VRRP: finalidade semelhante, eleição própria

O **Virtual Router Redundancy Protocol (VRRP)** é padronizado e também oferece um gateway virtual. O livro usa os termos **master** para o responsável e **backup** para os demais participantes.

O master envia advertisements. Se ele falhar, um backup assume conforme a eleição. A prioridade padrão dos backups é **100**; a maior prioridade é preferida e, no empate descrito no livro, o maior IP decide.

Uma diferença importante é o **IP address owner**: o endereço virtual pode coincidir com o endereço real de um participante. Esse proprietário usa prioridade **255** e tem tratamento especial para assumir o papel de master. Não confunda esse caso com um backup de prioridade configurada entre 1 e 254.

A **preempção VRRP vem habilitada** no contexto estudado, ao contrário do padrão HSRP. Tracking também pode alterar a prioridade para refletir a perda de uma saída importante.

### 6.1 Comunicação, temporizadores e versões

Para IPv4, o VRRP envia seus anúncios ao endereço multicast **`224.0.0.18`**, diretamente sobre IP, sem utilizar TCP ou UDP. O campo **Protocol** do cabeçalho IPv4 recebe o valor **112**, indicando que o conteúdo transportado é uma mensagem VRRP. **112 é um número de protocolo IP, não uma porta.**

Compare o encapsulamento das mensagens de controle:

| Protocolo | Encapsulamento | Identificação |
| --- | --- | --- |
| **HSRP** | IP → UDP → HSRP | O campo Protocol do IPv4 indica UDP (**17**); no cabeçalho UDP, a porta de destino é **1985** |
| **VRRP** | IP → VRRP | O campo Protocol do IPv4 indica VRRP (**112**); não há cabeçalho UDP nem porta TCP/UDP |

O endereço multicast informa **para onde o anúncio é enviado**. O número de protocolo IP informa **como interpretar o conteúdo do pacote IP**. Uma porta UDP, quando esse transporte é utilizado, identifica o serviço dentro do UDP.

O intervalo padrão de advertisement VRRP apresentado no livro é **1 segundo**.

As anotações resumem a detecção em aproximadamente 3 segundos, mas isso não deve ser interpretado como um hold fixo universal: o tempo de detecção VRRP considera o intervalo de anúncios e um componente associado à prioridade. Confira o temporizador efetivo na versão utilizada.

- **VRRPv2:** IPv4.
- **VRRPv3:** IPv4 e IPv6.

Os detalhes de comandos e recursos variam com versão e plataforma. Não transfira automaticamente autenticação, formato de configuração ou temporizadores de uma versão para outra.

## 7. Comparação para revisão

| Ponto | HSRP | VRRP |
| --- | --- | --- |
| Origem | Cisco | Padrão aberto |
| Responsável pelo gateway | Active | Master, na terminologia do livro |
| Reserva | Standby; outros participantes podem integrar o grupo | Backups |
| Prioridade padrão estudada | 100 | 100 para backups |
| Preempção padrão estudada | Desabilitada | Habilitada; proprietário do IP tem tratamento próprio |
| Comunicação de controle IPv4 | Multicast, UDP 1985 | Multicast, protocolo IP 112 |
| IP virtual igual ao IP real de participante | No modelo deste resumo, VIP distinto dos endereços reais | Permitido: IP address owner |
| Distribuição de carga convencional | Diferentes grupos/VLANs com actives diferentes | Diferentes grupos/VLANs com masters diferentes |

## 8. Exemplo autoral: HSRP alinhado ao STP

Exemplo de **NX-OS com SVIs**, VLAN 10, SW1 preferido como root e active. Pressupõe VLAN e trunks configurados, conectividade L2 entre participantes, modo STP compatível e rotas para os destinos. Não é uma configuração completa.

### SW1

```cisco
feature interface-vlan
feature hsrp
spanning-tree vlan 10 priority 4096

interface vlan 10
  ip address 192.168.10.2/24
  no shutdown
  hsrp version 2
  hsrp 10
    ip 192.168.10.1
    priority 110
    preempt
    no shutdown
```

### SW2

```cisco
feature interface-vlan
feature hsrp
spanning-tree vlan 10 priority 8192

interface vlan 10
  ip address 192.168.10.3/24
  no shutdown
  hsrp version 2
  hsrp 10
    ip 192.168.10.1
    priority 100
    preempt
    no shutdown
```

Os valores STP são preferências perante os demais participantes: outro switch com bridge ID preferível ainda pode vencer. Confira o resultado operacional. Os exemplos não incluem tracking; antes de implantá-lo, defina que falha acompanhar e como ela deve alterar a preferência pelo gateway.

## 9. Verificação e prática proposta

| Comando NX-OS | O que conferir |
| --- | --- |
| `show hsrp` | Grupo, versão, active/standby, VIP, prioridades e temporizadores |
| `show vrrp` | Estado, prioridade e configuração dos grupos VRRP |
| `show spanning-tree vlan 10` | Root efetiva e portas que encaminham na VLAN |
| `show interface vlan 10` | Estado da SVI |
| `show ip arp` | Resolução de endereços IPv4 |
| `show track` | Estado dos objetos acompanhados |
| `show ip route` | Caminhos de camada 3 disponíveis |

Roteiro autoral, ainda não executado:

1. Confirmar gateway virtual nos hosts e papéis nos dois switches.
2. Identificar root e caminhos STP antes de testar tráfego remoto.
3. Comparar um desenho desalinhado com um alinhado, observando o enlace entre os switches de distribuição.
4. Desligar o active num laboratório isolado e observar a troca de responsável, conectividade e perda transitória.
5. Restaurar o equipamento e comparar o retorno com e sem preempção.
6. Testar a falha do uplink mantendo a SVI ativa; depois avaliar tracking e o decremento adequado.

Um ping bem-sucedido não demonstra sozinho que o caminho esteja alinhado ou que todas as falhas estejam protegidas. Correlacione estados HSRP/VRRP, STP, rotas e contadores.

## 10. Checklist de revisão

- [ ] Distinguir IP real, IP virtual, MAC real e MAC virtual.
- [ ] Explicar failover e preempção como eventos diferentes.
- [ ] Comparar versões HSRP e seus identificadores IPv4.
- [ ] Explicar por que a perda de uplink pode exigir tracking.
- [ ] Descrever o caminho desalinhado da imagem, etapa por etapa.
- [ ] Explicar por que active HSRP e root STP devem ser alinhados por VLAN no desenho tradicional.
- [ ] Distinguir recomendação de eficiência e requisito de funcionamento.
- [ ] Distribuir VLANs entre switches mantendo o alinhamento.
- [ ] Separar o comportamento HSRP tradicional do encaminhamento local com vPC.
- [ ] Comparar eleição, proprietário do IP e preempção de VRRP.

## 11. Referências e escopo

- **Livro principal:** Somit Maloo, Iskren Nikolov e Firas Ahmed. *CCNP and CCIE Data Center Core DCCOR 350-601 Official Cert Guide*, 2ª edição, Cisco Press, ©2024, ISBN 978-0-13-822808-8. Capítulo 1, **Hot Standby Router Protocol**, **Virtual Router Redundancy Protocol**, prioridades, tracking, IPv6 e configuração/verificação: páginas impressas **69–84**, páginas **115–130 do PDF pessoal**. Capítulo 2, **vPC HSRP Gateway Considerations**, página impressa **131**, página **177 do PDF**.
- **Anotações pessoais:** *Implementing First-Hop Redundancy Protocols*, páginas **2–8**. Incluem a recomendação de alinhamento HSRP/STP e o comportamento com vPC.
- **Complemento de desenho:** [Cisco — Campus Network for High Availability Design Guide](https://www.cisco.com/en/US/docs/solutions/Enterprise/Campus/HA_campus_DG/hacampusdg.html): alinhamento entre HSRP e a root Rapid PVST+ no desenho tradicional.
- **Ilustração:** diagrama Cisco enviado pelo autor; a captura textual adicional foi usada como contexto para desenvolver a explicação, sem reproduzir o slide completo.

As explicações, tabelas e exemplos são autorais. Os PDFs pessoais permanecem fora do repositório público. Estudo concluído não implica resumo revisado, publicação ou laboratório realizado.
