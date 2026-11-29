# Guia de defesa — perguntas reais da banca

Perguntas que o professor **efetivamente fez** a outro grupo, repassadas por um
colega. Cada resposta está ancorada em `arquivo:linha` do código atual.

> Treine responder **falando**, não lendo. A banca pergunta *por que*, não
> *em que linha* — o arquivo:linha é só para você apontar depois de explicar.

---

## 1. "Como está a topologia?"

Anel de quatro, com custos diferentes:

```
        1          2          3
  R1 ─────── R2 ─────── R3 ─────── R4
   │                                │
   └────────────── 10 ──────────────┘
  Arthur     Samuel     Lucas    Anthony
 10.7.1.1   10.7.2.1  10.7.3.1  10.7.4.1
```

**O ponto a explicar, não só desenhar:** de R1 até R4 o anel custa 1+2+3 = **6**,
e o enlace direto custa **10**. Então a rota escolhida é a *longa* — é isso que
faz o `ping` com TTL crescente revelar R2, R3 e R4, um por incremento. Se o
caminho curto fosse o direto, a demonstração não mostraria nada.

Todos têm exatamente **2 vizinhos**. Mas R2 e R3 são **roteadores de trânsito**
(estão no caminho de outros), enquanto R1 e R4 são pontas. Num anel de quatro
isso é inevitável: para R1 ser trânsito entre R2 e R4 seria preciso
`c(R2R1)+c(R1R4) < c(R2R3)+c(R3R4)`; para R3 ser, o inverso. Os dois não podem
valer ao mesmo tempo.

---

## 2. "Derrube um roteador"

Ele vai pedir. O que mostrar, nesta ordem:

1. `tabela` antes, apontando a rota que vai mudar.
2. Derrubar (`sair` ou Ctrl-C).
3. **Esperar os 20 s** — e usar o silêncio para explicar que é `4 × HELLO`, e
   que a espera existe para tolerar até 3 HELLOs perdidos sem declarar queda,
   porque UDP perde pacote e oscilar rota é pior que demorar.
4. Log: `VIZINHO ... INATIVO` → `LSP gerado proprio` → `ROTA tabela recalculada`.
5. `tabela` de novo, e `ping` com TTL crescente mostrando o **caminho novo**.
6. Reiniciar o roteador derrubado: ele volta em ~1 s porque o vizinho manda a
   LSDB inteira (sincronização), em vez de esperar os 30 s da renovação.

**Se ele derrubar R1 ou R4** (as pontas), não há rerroteamento: a rede só
encolhe. Diga isso com segurança — "este é ponta, ninguém roteava por ele; o
que acontece é a LSDB encolher e o `ping` para a rede dele dar destino
inalcançável" — e mostre isso. É resposta correta, não desculpa.

**Números medidos** (`evidencias/resumo_experimentos.md`): detecção 20,05 s;
inundação + recálculo 0,67 s; envelhecimento do LSP aos 90 s.

---

## 3. "O que acontece quando chega um ping?"

Percorra o caminho do pacote no código:

| Passo | Onde |
| --- | --- |
| `recvfrom` desbloqueia na thread de recepção | `roteador.py:66` |
| Origem está na lista de vizinhos? Senão, descarta | `roteador.py:72` |
| Decodifica e faz parse; `None` = malformado, descarta | `roteador.py:76-77` |
| Pega o lock e despacha por tipo | `roteador.py:82-87` |
| ICMP cai no encaminhador | `encaminhamento.py:60` |

Aí o encaminhador decide **uma pergunta só**: o destino é da minha rede?

**É minha rede** (`_e_para_mim`, `encaminhamento.py:132`) → entrega local
(`:84`). Se for tipo 8, respondo tipo 0 (`:90-92`). Dois detalhes que ele pode
cutucar:
- **A origem da resposta é quem foi pingado**, isto é, o campo *destino* do
  pedido — não o meu endereço. Se pingarem `10.7.1.50`, a resposta sai de
  `10.7.1.50`, porque o roteador representa toda a sua /24.
- O `id` é copiado do pedido, que é como a origem casa resposta com pedido e
  calcula o RTT.

**Não é minha rede** → só agora o TTL é decrementado (`:65`):
- TTL chegou a 0 → descarta e gera **ICMP 11** (`:66-69`)
- sem rota na tabela → descarta e gera **ICMP 3** (`:72-75`)
- senão → encaminha ao próximo salto com o TTL novo (`:78-82`)

**A armadilha que ele adora:** o TTL **só** decrementa no encaminhamento.
Pacote destinado à minha própria rede é entregue mesmo com TTL 1 — e é
exatamente por isso que `ping <longe> 1`, `2`, `3` revela um roteador por
incremento em vez de morrer sempre no primeiro.

E: **nunca se gera erro em resposta a erro** (`:108-112`). Antes de criar um
tipo 11 ou 3, verifico se o pacote que causou já é tipo 11 ou 3. Evita
tempestade, e é a regra do ICMP real.

---

## 4. "O que você faria para atualizar as tabelas mais rápido?"

É a pergunta de projeto. **Comece pelo diagnóstico, com os nossos números:**

> Convergência = detecção + inundação + recálculo.
> Medimos: **detecção 20,05 s**, **inundação + recálculo 0,67 s**.
> A detecção é 97% do tempo. Mexer no resto não adianta nada.

Só depois, as opções:

**1. Baixar os temporizadores do HELLO** (`constantes.py:1-2`). É o único lugar
que importa. HELLO de 1 s com timeout de 4 s levaria a convergência de ~20 s
para ~4 s. **O custo:** 5× mais tráfego de HELLO, e muito mais chance de falso
positivo numa rede com perda — um vizinho declarado morto por engano gera LSP,
inundação e recálculo em toda a rede, e volta logo depois (*flapping*). A
relação `timeout = 4 × hello` é o que compra a tolerância a 3 perdas.

**2. Aviso de saída explícito.** Hoje a saída é silenciosa. Dava para, no
comando `sair`, mandar um último LSP com lista de vizinhos vazia — os vizinhos
convergiriam na hora, sem esperar os 20 s. Resolve a queda *planejada*; não
resolve o cabo arrancado, que é o caso que o timer existe para cobrir.

**3. No mundo real: BFD** (Bidirectional Forwarding Detection) ou *fast hello*
do OSPF — detecção sub-segundo num mecanismo separado e mais leve que o hello
do protocolo de roteamento.

**O que NÃO adianta:** otimizar o Dijkstra. Ele roda em microssegundos numa
rede de 4 a 5 nós, e já é disparado **imediatamente** a cada mudança da LSDB
(`roteador.py:48`), não em intervalo. E o LSP também já sai na hora da mudança
(`roteador.py:43-45`), sem esperar os 30 s da renovação.

---

## 5. "Como está sendo o socket?"

```python
self.sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)   # roteador.py:30
self.sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
self.sock.bind(("0.0.0.0", self.cfg.porta))
```

Três decisões, cada uma com motivo:

- **Um socket só, para enviar e receber.** Exigência do enunciado, e tem razão
  de ser: assim a porta UDP de *origem* dos pacotes que saem é a própria porta
  do roteador, e o vizinho consegue me identificar pelo par (IP, porta). Se eu
  usasse um socket efêmero para enviar, o vizinho veria uma porta aleatória e
  não me reconheceria — o filtro de origem dele me descartaria.
- **`SO_REUSEADDR`**: permite reiniciar o roteador sem esperar o socket
  liberar. O professor vai mandar reiniciar.
- **`bind` em `0.0.0.0`**: escuta em todas as interfaces. O notebook tem Wi-Fi,
  talvez VPN, talvez Docker; e o IP muda por DHCP.

UDP, não TCP, porque é o enunciado — mas a consequência é o protocolo inteiro:
sem conexão, a única evidência de que o vizinho está vivo é ele continuar
falando, e daí vem o HELLO.

---

## 6. "Como recebe algo do socket? Como trata?"

Thread dedicada, `roteador.py:63`. Cinco passos, dois deles de defesa:

1. **`recvfrom`** bloqueia até chegar pacote (`:66`). Buffer de 4096.
2. **Filtro de origem** (`:72`): o par (IP, porta) precisa estar na lista de
   vizinhos configurados, montada em `:34`. Qualquer outro é descartado com log.
   É regra do enunciado.
3. **Decodifica** (`:76`) com `errors="replace"`: byte fora do ASCII vira
   U+FFFD em vez de levantar `UnicodeDecodeError`. Sem isso, um acento vindo da
   implementação do outro grupo mataria a thread de recepção e o roteador
   ficaria de pé, mudo.
4. **Parse** (`:77`): devolve `None` para malformado — tipo desconhecido, número
   errado de campos, valor não-numérico. O contrato do módulo `pacotes` é
   **nunca levantar exceção**; quem chama só testa `None`.
5. **Pega o lock e despacha por tipo** (`:82-87`): HELLO → vizinhança,
   LSP → LSDB, DADOS/ICMP → encaminhador.

**O `try/except` em volta do laço inteiro** (`:83-85`) é proposital: a thread de
recepção não pode morrer nunca. Se morresse, o processo continuaria vivo e o
roteador ficaria surdo — o pior modo de falha possível numa apresentação.

**Concorrência:** três threads (recepção, temporizadores, CLI) e **um lock
global** (`RLock`, `:27`) protegendo vizinhança, LSDB e tabela. Um lock só
porque a rede é minúscula e corrida é o bug mais caro possível aqui.

---

## 7. "Como sabe que vai descartar um LSP?"

`lsdb.py:42-51`. Duas regras, nessa ordem:

```python
if lsp.origem == self.cfg.endereco:        # :43
    descarta        # meu próprio LSP voltando pela inundação

atual = self.base.get(lsp.origem)
if atual is not None and lsp.seq <= atual.lsp.seq:   # :48
    descarta        # cópia que deu a volta, ou LSP antigo
```

**A pergunta de segundo nível: por que `<=` e não `<`?**
Porque sequência *igual* é justamente a cópia que deu a volta pelo anel. Se eu
aceitasse o igual, eu reenviaria o mesmo LSP de novo, e ele circularia para
sempre. **Esse teste é o freio da inundação** — cada roteador repassa cada LSP
novo exatamente uma vez.

**Prova nos nossos dados** (`evidencias/resumo_experimentos.md`):
- Queda do R4 → sobra o triângulo R1-R2-R3, que **tem ciclo** →
  **6 cópias descartadas**.
- Queda do R3 → sobra R1-R2-R4-R5 **em linha, sem ciclo** →
  **0 cópias descartadas**.

Dizer isso é a melhor resposta possível: mostra que você entende que o descarte
depende de haver ciclo na topologia, não de acaso.

Complemento: ao repassar LSP de outro, **a sequência não muda** — ela pertence
a quem gerou. Mexer nela quebraria a detecção de cópia na rede inteira.

---

## 8. "Mostre as funcionalidades"

Os cinco comandos, nesta ordem (é a do enunciado):

| Comando | O que dizer enquanto mostra |
| --- | --- |
| `vizinhos` | só os **ativos**, com IP real e porta — a tradução que o encaminhamento usa |
| `lsdb` | o mapa completo; é **igual** nos quatro roteadores, e é por isso que o cálculo pode ser local |
| `tabela` | saída do Dijkstra: rede, próximo salto, custo — confere com o desenho |
| `ping <destino> [TTL]` | TTL 1, 2, 3 revelando o caminho; depois um ping normal com RTT |
| `msg <destino> <texto>` | atravessa a rede e aparece no destino |

Fecha com `ping` para rede inexistente → **destino inalcançável**, informado ao
usuário **sem enviar nada** (consulta a tabela antes de originar).

---

## Perguntas de segundo nível que costumam vir em seguida

- **"Por que o número de sequência começa no Unix time e não em 1?"** Para um
  roteador reiniciado gerar números maiores que os que os outros já guardam.
  Começando do zero, seus LSPs novos seriam descartados como antigos pela regra
  do `<=`, e ele ficaria invisível até envelhecer — 90 s. (`lsdb.py:27-28`)
- **"Por que TTL, se todos calculam sobre o mesmo mapa?"** Porque "o mesmo mapa"
  é mentira durante alguns segundos. A convergiu, B ainda não; A desvia por B,
  B devolve para A. O TTL mata o laço em 16 saltos.
- **"E se um LSP se perder?"** UDP não confirma nem retransmite. A LSDB fica
  divergente até a **renovação de 30 s** — e a **sincronização** cobre o caso do
  vizinho novo. São os dois únicos mecanismos de recuperação.
- **"Onde está a exclusão mútua?"** `roteador.py:27`, e os `with self.lock` em
  `:82`, `:100` e nos comandos da CLI.
- **"Como o endereço virtual vira IP real?"** Pelo HELLO: ele chega de um par
  (IP, porta) dizendo "sou 10.7.2.1", e a vizinhança guarda essa associação
  (`vizinhos.py:34`, consultada em `vizinhos.py:63`).
- **"Por que exigir que os dois lados anunciem o enlace?"** Durante a
  convergência é normal um lado já ter atualizado e o outro não. Usar a aresta
  nesse intervalo rotearia por um enlace que o outro lado já abandonou.

---

# Banco ampliado — por área

As oito perguntas acima foram feitas a **um** grupo. Podem vir outras. Este
banco cobre a superfície inteira, organizado pelos critérios de avaliação.
Respostas curtas de propósito: é para decorar a **forma**, não para ler.

## Vizinhança (critério 1, 5%)

**"Como você sabe que um vizinho caiu, se UDP não tem conexão?"**
Não existe "cair a conexão" em UDP. A única evidência de que alguém está vivo é
ele continuar falando. Por isso o HELLO periódico: o silêncio é o sinal.

**"Por que 20 s e não 10 ou 30?"**
20 = 4 × 5. Tolera até 3 HELLOs perdidos. Menos que isso e a rede oscila rota
com qualquer perda de pacote; muito mais e a convergência fica lenta à toa.

**"Você manda HELLO para vizinho que está inativo?"**
Mando, para todos os configurados. É exatamente assim que um vizinho que voltou
é redescoberto — se eu só mandasse para os ativos, ninguém nunca voltaria.

**"Um vizinho configurado mas desligado aparece no seu LSP?"**
Não. Só vizinho **ativo** entra no LSP. O arquivo diz quem poderia ser vizinho;
o LSP anuncia quem de fato está.

**"Por que o HELLO carrega o endereço virtual?"**
Para associar o endereço virtual ao par (IP real, porta) de onde ele veio. É a
tradução que o encaminhamento usa: a tabela diz "mande para 10.7.2.1", e o
`sendto` precisa de IP e porta.

## LSPs e inundação (critério 2, 20%)

**"O que é a LSDB? É igual em todos os roteadores?"**
É a base de estados de enlace: o conjunto dos anúncios de todos. Sim, é igual —
e é por isso que cada um pode calcular a rota sozinho.

**"Por que não altera a sequência ao repassar LSP de outro?"**
O número pertence a quem gerou. Alterar quebraria a detecção de cópia na rede
inteira.

**"Por que não reenviar para quem mandou?"**
Ele acabou de me mandar, já tem. Corta o eco imediato e reduz o tráfego.

**"Por que mandar a LSDB inteira para um vizinho novo?"**
Senão ele só conheceria cada roteador quando a renovação daquele roteador
chegasse — até 30 s por roteador. Com a sincronização, ele converge em ~1 s.

**"E se um LSP se perder? Não tem confirmação."**
A LSDB fica divergente até a **renovação de 30 s** daquele roteador. Não há ACK
nem retransmissão — a renovação periódica e a sincronização com vizinho novo
são os dois únicos mecanismos de recuperação.

**"Por que o LSP de um roteador morto fica 90 s na base? Por que não remover
quando o vizinho cai?"**
Porque cair o **enlace comigo** não significa que o **roteador** morreu. Ele
pode continuar vivo e alcançável por outro caminho. Eu removo ele do *meu* LSP
(era meu enlace), mas o LSP *dele* só sai quando para de ser renovado.

**"Quantos LSPs circulam quando um vizinho cai?"**
Medimos 18 pacotes na janela de reconvergência. Em vetor distância seriam mais
rodadas e com risco de *count-to-infinity*, porque lá cada um propaga conclusão,
não observação.

## Tabela de roteamento (critério 3, 15%)

As nove perguntas do Dijkstra estão no README, seção "Banco de perguntas".
Acrescente estas:

**"Por que a tabela indexa por rede e não por roteador?"**
Porque cada roteador responde por uma /24 inteira. Não há host real: 10.7.1.1 e
10.7.1.50 são ambos atendidos pelo roteador 10.7.1.1.

**"Quando a tabela é recalculada?"**
Sempre que a LSDB muda — LSP novo aceito, LSP envelhecido, vizinho entrando ou
saindo. Nunca em intervalo fixo.

## Encaminhamento (critério 4, 10%)

**"Onde o TTL é decrementado? Por que não aqui também?"**
Só no caminho de encaminhamento. Pacote destinado à minha própria rede é
entregue sem decremento, mesmo com TTL 1.

**"E se o próximo salto cair entre o cálculo da tabela e o envio?"**
O envio falha de forma controlada: se o próximo salto não está mais ativo, o
pacote é descartado com log, em vez de estourar. A tabela se corrige no próximo
recálculo.

**"Por que consultar a tabela antes de originar um pacote?"**
Para informar destino inalcançável ao usuário **sem colocar o pacote na rede**.
Não adianta enviar para ele morrer no caminho.

## ICMP (critério 5, 15%)

**"Por que a origem da resposta de eco é o destino do pedido?"**
Porque quem foi pingado é aquele endereço. Se pingarem 10.7.1.50, a resposta sai
de 10.7.1.50 — o roteador representa toda a /24.

**"Como casa resposta com pedido?"**
Pelo `id`, escolhido pela origem. A resposta e as mensagens de erro copiam o id
do pacote que as provocou. É com ele que calculo o RTT e dou timeout em 2 s.

**"Ping com TTL 1 para um vizinho direto — o que acontece?"**
Responde eco normalmente. O destino é a rede dele, então ele entrega sem
decrementar. TTL 1 só mata pacote que está de **passagem**.

**"Por que nunca gerar erro em resposta a erro?"**
Para evitar tempestade: um ICMP 11 que se perde ou que não tem rota geraria
outro erro, e assim por diante. É a regra do ICMP real.

## Robustez e observabilidade (critério 6, 5%)

**"O que acontece com um pacote malformado?"**
É descartado com log, sem derrubar o roteador. O parser nunca levanta exceção:
devolve `None`, e `None` significa descarta.

**"E um pacote de origem desconhecida?"**
Descartado antes do parse. Só aceito de pares (IP, porta) que estão na minha
lista de vizinhos.

**"Por que ASCII?"**
Exigência do enunciado, e é o que torna a interoperabilidade possível: o
Wireshark mostra tudo legível, e não há ambiguidade de codificação entre
implementações.

## Concorrência

**"Quantas threads? Por quê?"**
Três: recepção (bloqueia no `recvfrom`), temporizadores (tick de 1 s) e CLI
(bloqueia no `input`). Cada uma bloqueia em algo diferente; com uma só, um
bloqueio pararia o roteador inteiro.

**"Onde está a exclusão mútua?"**
Um `RLock` global protegendo vizinhança, LSDB e tabela. Um lock só porque a rede
é minúscula e o custo de uma corrida é muito maior que o de contenção.

## Perguntas de projeto ("o que você faria se...")

É a categoria da pergunta 4. Não tem resposta no código — tem que raciocinar.

**"E se a rede tivesse 100 roteadores?"**
A inundação cresce com o número de enlaces e a LSDB com o de roteadores; o
Dijkstra continua barato. O OSPF resolve isso dividindo em **áreas**, para que
um LSP não precise atravessar a rede inteira.

**"E se um custo fosse negativo?"**
Dijkstra deixa de valer — a garantia de que a distância é definitiva ao sair da
fila depende de custos não-negativos. Precisaria de Bellman-Ford.

**"Como usar dois caminhos de mesmo custo ao mesmo tempo?"**
Guardar vários próximos saltos por destino em vez de um, e distribuir — é o que
se chama ECMP. Hoje nós desempatamos pelo menor endereço, de propósito, para a
saída ser determinística e bater com a conta do relatório.

**"Como detectar um roteador que mente no LSP?"**
Não dá, no nosso modelo — estado de enlace confia em quem anuncia. Mitigação
parcial: exigir bidirecionalidade, que é o que fazemos (um enlace só entra no
grafo se os dois lados o anunciarem). Autenticação de LSP seria o passo
seguinte, e o OSPF tem isso.

**"Por que não TCP?"**
Exigência do enunciado — mas faz sentido: seriam N conexões para manter,
handshake a cada vizinho, e ainda assim seria preciso um HELLO, porque conexão
aberta não prova que o processo do outro lado está funcionando.

## Interoperabilidade (critério 7, 10%)

**"O que poderia dar errado com a implementação do outro grupo?"**
Três coisas, nessa ordem de probabilidade: o LSP de lista vazia
(`LSP:10.7.1.1:123:`), que em algumas linguagens é parseado com um campo a
menos; codificação não-ASCII; e custo configurado diferente nos dois lados do
enlace entre os grupos.
