# Roteiro falado da apresentação

~10 min para a rede do grupo + ~5 min de interoperabilidade no fim da dupla.
Quatro pessoas: **todos falam**. Quem não fala numa parte, opera o teclado.

> Regra de ouro: **narre antes de digitar.** Diga o que vai acontecer, digite, e
> só então aponte o resultado. Quem digita calado deixa o professor lendo a tela
> sozinho — e lendo sozinho ele procura defeito.

---

## 0. Abertura — 30 s (Arthur)

Três frases, decoradas:

> "Implementamos um roteador de estado de enlace sobre UDP, inspirado no OSPF.
> Cada um de nós roda uma instância no próprio notebook, e as quatro formam uma
> rede virtual por cima do Wi-Fi.
> Cada roteador só enxerga os vizinhos diretos, anuncia esses enlaces para toda
> a rede, e com o mapa completo calcula sozinho a tabela com Dijkstra."

Não diga mais que isso. O resto é demonstração.

---

## 1. Topologia — 1 min (Samuel)

Mostre o desenho (impresso ou no quadro):

```
        1          2          3
  R1 ─────── R2 ─────── R3 ─────── R4
   │                                │
   └────────────── 10 ──────────────┘
  Arthur     Samuel     Lucas    Anthony
 10.7.1.1   10.7.2.1  10.7.3.1  10.7.4.1
```

O que falar — **o porquê dos custos, não os números**:

> "É um anel, com custos diferentes. O detalhe importante é o enlace R1-R4, de
> custo 10: de R1 até R4 o caminho pelo anel custa 1+2+3 = 6, e o direto custa
> 10. Então a rota escolhida é a longa — e é isso que vai fazer o ping com TTL
> crescente mostrar os três roteadores do caminho."

---

## 2. `vizinhos`, `lsdb`, `tabela` — 3 min (um comando por pessoa)

Rode nos quatro roteadores. Em cada comando, uma frase:

**`vizinhos`**
> "Aqui só aparecem os vizinhos **ativos** — os que estão de fato respondendo
> HELLO. O arquivo de configuração diz quem *poderia* ser vizinho; quem está
> vivo quem diz é o HELLO. E repare que cada endereço virtual está associado a
> um IP real e uma porta: essa associação veio do HELLO, e é ela que o
> encaminhamento usa na hora de enviar."

**`lsdb`**
> "Esta é a base de estados de enlace: o mapa completo da rede. Cada linha é o
> anúncio de um roteador dizendo quais enlaces ele enxerga. **Comparem com a
> dos outros três — é idêntica.** É justamente por ser idêntica que cada um
> pode calcular a rota sozinho, sem combinar nada com ninguém."

Esse é o momento mais importante da parte 2. Deixe o professor comparar.

**`tabela`**
> "E esta é a saída do Dijkstra rodando sobre aquela LSDB. Rede de destino,
> próximo salto e custo. Conferindo com o desenho: para chegar em 10.7.4.0/24 o
> custo é 6 e o próximo salto é o R2 — ou seja, pelo anel, não pelo enlace
> direto de custo 10."

---

## 3. `ping` com TTL crescente — 2 min (Lucas)

É o ponto alto. Narre **antes**:

> "Vou pingar o roteador mais distante com TTL 1. O pacote vai morrer no
> primeiro salto, e quem matar ele vai se identificar com um ICMP de tempo
> excedido. Aumentando o TTL de um em um, cada resposta revela o próximo
> roteador do caminho. É um traceroute."

```
ping 10.7.4.1 1     → tempo excedido de 10.7.2.1
ping 10.7.4.1 2     → tempo excedido de 10.7.3.1
ping 10.7.4.1 3     → resposta de eco de 10.7.4.1
```

Ao chegar no último:
> "Aqui ele respondeu eco em vez de tempo excedido, mesmo com TTL baixo, porque
> o destino é a rede **dele**. O TTL só é decrementado quando o pacote está de
> passagem; quando ele chega no dono da rede, é entregue."

Depois um ping normal:
> "Sem TTL, vai com 16, e temos o RTT."

---

## 4. `msg` e destino inalcançável — 1 min (Anthony)

```
msg 10.7.4.1 Oi pessoal
```
> "Atravessou os três saltos e apareceu na tela do Anthony."

```
ping 10.7.9.1
```
> "Rede que não existe. Ele consultou a tabela, não achou rota, e avisou o
> usuário **sem enviar nada** — não adianta jogar o pacote na rede para ele
> morrer adiante."

---

## 5. O professor derruba um roteador — 3 min (quem sobrar + Arthur)

Antes de derrubar:
> "Antes, olhem a rota atual para esta rede: próximo salto X, custo Y."

Ele derruba. **Agora vêm 20 segundos de silêncio — não fique mudo.** Use:

> "Agora vamos esperar até 20 segundos. Esse tempo é proposital: são quatro
> períodos de HELLO, que sai a cada 5 segundos. Como é UDP, pacote se perde, e
> se a gente declarasse o vizinho morto na primeira falha a rede ficaria
> oscilando rota o tempo todo. Então toleramos três HELLOs perdidos antes de
> declarar queda. Medimos isso: a detecção leva 20 segundos, e a inundação mais
> o recálculo levam menos de 1 segundo. Quem manda na convergência é o
> temporizador, não o algoritmo."

Quando aparecer, aponte **na ordem dos logs**:
> "Pronto: `VIZINHO INATIVO`. Em seguida ele gerou um LSP novo já sem esse
> vizinho, inundou, e a tabela foi recalculada — está aqui, `ROTA recalculada`."

```
tabela              → rota nova
ping <destino> 1, 2, ...  → caminho novo
```

**Se ele derrubar R1 ou R4** (as pontas), não há caminho novo. Diga com
firmeza, não como desculpa:
> "Este é uma ponta do anel — ninguém roteava **através** dele. Então não há
> rota alternativa a mostrar: o que acontece é a rede encolher. Vejam que ele
> sumiu da LSDB dos outros e que o ping para a rede dele agora dá destino
> inalcançável."

**Reinício** (ele vai mandar):
> "Repare que ele voltou em cerca de um segundo, não em trinta. Quando um
> vizinho fica ativo, nós mandamos a LSDB inteira para ele de uma vez, em vez
> de deixar ele esperar a renovação de 30 segundos de cada roteador."

E se perguntarem do LSP antigo ainda na base:
> "O LSP dele continua aqui até envelhecer, 90 segundos. Não removemos na hora
> em que o vizinho cai porque o roteador pode estar vivo — pode ter caído só o
> enlace conosco, e ele continuar alcançável por outro caminho."

---

## 6. Interoperabilidade — 5 min, no fim da dupla

Cada grupo acrescenta **uma linha** na configuração de um roteador.

> "Acrescentamos um enlace entre o nosso R_ e o roteador deles. Nenhuma outra
> mudança — mesmo binário, mesma configuração do resto."

Mostrar: `lsdb` com os roteadores do outro grupo, `tabela` com as redes deles,
`ping` com TTL crescente atravessando as duas redes, `msg`, e a reconvergência
quando o professor derrubar o enlace entre os grupos.

Se algo não funcionar, **diga onde está o problema em vez de mexer no escuro**:
é quase sempre o parser (campo a mais, campo vazio no fim do LSP, acento) ou o
custo configurado diferente nos dois lados.

---

## Checklist dos 5 minutos antes

- [ ] Os quatro notebooks no mesmo Wi-Fi, VPN desligada
- [ ] `ip addr` / `ifconfig` em cada um → IPs reais preenchidos nos `.conf`
- [ ] Firewall liberando UDP 6000 (testar **antes**, com um ping entre dois)
- [ ] Os quatro roteadores no ar, `vizinhos` mostrando 2 ativos em cada
- [ ] `lsdb` com 4 linhas em todos
- [ ] Desenho da topologia à mão/impresso
- [ ] Linha de interop já escrita e comentada na config
- [ ] Terminal em fonte grande

---

## Erros de apresentação que custam nota

1. **Digitar calado.** O professor avalia o que você diz, não o que a tela mostra.
2. **Ficar mudo nos 20 s de espera.** É o melhor momento para explicar o timer.
3. **Pedir desculpa por comportamento correto.** Ponta sem rota alternativa,
   LSP que fica 90 s na base, espera de 20 s — tudo isso é o projeto funcionando.
4. **Mexer na configuração no meio da demo.** Se quebrou, explique a hipótese.
5. **Uma pessoa só falando.** Todos precisam falar — é critério explícito.
