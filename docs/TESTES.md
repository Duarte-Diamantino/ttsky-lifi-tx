# Guia de testes do transmissor LiFi (Tiny Tapeout)

Este guia explica **todos os testes** deste projeto, **offline** (no teu PC) e **online** (GitHub,
Wokwi, visualizador 3D), e o que cada um prova. Está escrito para ser explicado a quem está a
começar (1.º ano), por isso cada passo diz **o quê**, **como** e **porquê**.

---

## 0. A ideia em 1 minuto

Um chip **não se pode corrigir depois de fabricado**. Se houver um erro, só se descobre meses
depois, quando o chip chega, e já não há volta a dar. Por isso, em hardware, testa-se **tudo antes**
e de várias maneiras diferentes, cada uma a apanhar um tipo de erro diferente.

A sequência deste projeto é uma escada. Cada degrau só faz sentido se o anterior passou:

```
 1. Lint                 o código está bem escrito?              (offline)
 2. Testes unitários     cada peça faz o que deve?               (offline)
 3. Teste de sistema     o transmissor inteiro funciona?         (offline + online)
 4. Síntese              cabe no chip? quantas portas?           (offline + online)
 5. Teste pós-síntese    depois de "traduzido" ainda funciona?   (offline + online)
 6. Layout (GDS)         as peças cabem e ligam-se no silício?   (online)
 7. Regras da fábrica    o desenho é fabricável? (DRC, LVS)      (online)
 8. Timing               os sinais chegam a tempo?               (online)
 9. Chip real            funciona na placa?                      (depois do fabrico)
```

### Glossário mínimo

| Termo | Explicação simples |
|---|---|
| **Verilog / RTL** | Linguagem que **descreve um circuito** (não é um programa que corre linha a linha: tudo funciona ao mesmo tempo, como fios e portas reais) |
| **Testbench** | Um "exame automático": um circuito de teste que dá estímulos ao nosso circuito e **confere as respostas**. Acaba em `PASS` ou `FAIL` |
| **Simulação** | Correr o circuito no computador, ciclo de relógio a ciclo de relógio, antes de ele existir |
| **Forma de onda (VCD)** | O "filme" da simulação: cada sinal ao longo do tempo. Vê-se no GTKWave |
| **cocotb** | Testes escritos em **Python** que controlam a simulação. É o formato usado pelo Tiny Tapeout |
| **Síntese** | Tradução automática do Verilog para **portas lógicas reais** da fábrica (AND, flip-flops...). Ferramenta: Yosys |
| **Netlist** | O resultado da síntese: a lista de portas e de como estão ligadas |
| **Place & route** | Arrumar as portas dentro do retângulo do chip e desenhar os fios entre elas |
| **GDS** | O ficheiro final com o desenho de todas as camadas: é isto que vai para a fábrica |
| **DRC** | *Design Rule Check*: o desenho respeita as regras da fábrica (larguras, distâncias)? |
| **LVS** | *Layout vs Schematic*: o desenho corresponde mesmo ao circuito que queríamos? |
| **Timing / folga (slack)** | Quanto tempo "sobra" para o sinal chegar antes do próximo flanco de relógio. Positivo = bom |
| **Tile** | O "lote" de área que se compra no chip Tiny Tapeout: ~161 × 112 µm |

---

## 1. O circuito em 30 segundos (para dar contexto)

O chip recebe **bytes** (8 bits) e transforma-os num sinal para um **LED**, que pisca de forma a
transmitir os dados por luz (LiFi). Há três maneiras de piscar (modulações):

| Modo | Como representa os bits |
|---|---|
| **OOK** | LED aceso = 1, apagado = 0 |
| **Manchester** | cada bit tem uma transição a meio: 1 = apagado→aceso, 0 = aceso→apagado |
| **4-PPM** | cada 2 bits escolhem **um** de 4 instantes para um impulso de luz |

Os dados vão em **tramas**: preâmbulo (`1010...` para o recetor sincronizar) → SFD (`10101011`,
marca o início) → bytes, cada um seguido de 2 bits de controlo (`10` = há mais, `01` = último) →
pausa com o LED apagado. Há 8 velocidades e um *handshake* (`LOAD`, `READY`, `BUSY`, `DONE`, `ERR`)
para um microcontrolador ir entregando os bytes. Detalhes em [DESIGN.md](DESIGN.md).

---

## 2. Testes offline (no teu PC)

### 2.1 Preparação (só uma vez)

Tudo corre no Linux do **WSL2** (Windows 11). Instalação completa em [WSL2.md](WSL2.md). Em resumo,
num terminal Ubuntu:

```bash
cd /mnt/c/Users/<utilizador>/Desktop/ttsky-lifi-tx
bash tools/install_tools_wsl.sh     # descarrega Yosys, Icarus, GTKWave, Verilator, cocotb (~0,75 GB)
```

Depois, **em cada terminal novo**:

```bash
cd /mnt/c/Users/<utilizador>/Desktop/ttsky-lifi-tx
cadenv                              # ativa as ferramentas (= source ~/oss-cad-suite/environment)
```

Também dá para correr tudo a partir da PowerShell, sem abrir o Ubuntu:

```powershell
wsl -d Ubuntu-22.04 --cd /mnt/c/Users/<utilizador>/Desktop/ttsky-lifi-tx -e bash -c "source ~/oss-cad-suite/environment; make unit"
```

### 2.2 Resumo dos testes offline

| Comando | O que testa | Tempo | Resultado esperado |
|---|---|---:|---|
| `make lint` | erros de escrita no Verilog | < 1 s | sem avisos |
| `make unit` | moduladores e divisor de relógio, isoladamente | ~1 s | `PASS (76 verificacoes)` e `PASS` |
| `make sim-fast` | transmissor completo (sem as 3 velocidades mais lentas) | ~7 s | `tb_lifi_tx: PASS` |
| `make sim` | transmissor completo, todas as velocidades | ~25 s | `tb_lifi_tx: PASS` |
| `make waves` | gera formas de onda de demonstração | ~2 s | ficheiros em `waves/` |
| `make synth-sky130` | síntese com as portas da fábrica SKY130 + área | ~6 s | `2611 um^2`, `CABE num tile 1x1` |
| `make gl-sky130` | teste de sistema **sobre o circuito sintetizado** | ~15 s | `tb_lifi_tx: PASS` |
| `make wokwi` | versão Wokwi simplificada = Verilog? | < 1 s | `PASS (192 verificacoes)` |
| `make cocotb` | os testes Python que o GitHub também corre | ~4 s | `TESTS=5 PASS=5 FAIL=0` |
| `make mutation` | **testa os testes**: injeta 14 bugs | ~20 s | `todas as mutacoes detetadas` |
| `make all` | tudo acima menos `cocotb` e `mutation` | ~1 min | tudo `PASS` |

Cada teste termina com **`PASS`** ou **`FAIL`**. Se falhar, o `make` pára e devolve um código de erro,
por isso nunca há dúvida.

### 2.3 Cada teste em detalhe

#### `make lint`: o "corretor ortográfico"

- **Ferramenta:** Verilator com todos os avisos ligados (`-Wall`).
- **Apanha:** fios declarados e nunca usados, ligações com larguras diferentes (ligar 8 bits a 4),
  sinais sem valor, erros de escrita.
- **Para explicar:** é como o corretor do Word. Não diz se o texto faz sentido, mas apanha os erros
  óbvios antes de perder tempo com o resto.

#### `make unit`: testes unitários (cada peça sozinha)

Dois testbenches:

1. **`sim/tb_modulators.v`** testa os três moduladores (OOK, Manchester, 4-PPM) e o seletor de modo.
   Compara a saída com **tabelas escritas à mão**, independentes do código do circuito, para todas
   as combinações de 2 bits e todos os instantes: **76 verificações**.
2. **`sim/tb_timebase.v`** testa o divisor de relógio nas **8 velocidades**. Para cada uma confirma
   que cada "slot" dura exatamente `2 × 4^SPEED` ciclos (2, 8, 32... 32 768) e que os símbolos têm
   4 slots.

- **Para explicar:** antes de montar um carro, testa-se cada peça na bancada (o motor, os travões).
  Se a peça já está mal, não vale a pena montar o carro.
- **Porque é que as tabelas são "à mão":** se o teste usasse a mesma fórmula do circuito, um erro na
  fórmula passaria nos dois. Usar uma referência independente é uma regra de ouro.

#### `make sim` / `make sim-fast`: teste de sistema (o transmissor inteiro)

**`sim/tb_lifi_tx.v`** é o teste mais importante. Tem três partes:

1. Um **"anfitrião"** que faz de microcontrolador: entrega bytes pelo protocolo `LOAD`/`READY`.
2. Um **recetor de referência** que **só olha para o LED**, tal como um recetor ótico real: procura o
   preâmbulo, deteta o SFD, descodifica os bytes e os bits de controlo e confirma o fim da trama.
   Verifica também que **cada slot dura exatamente o número certo de ciclos**.
3. Verificações de todos os outros pinos: `BUSY`, `READY`, `DONE`, `ERR`, `SYNC`, `BIT_CLK`,
   `TX_BIT`, `LED_N`.

Cenários cobertos:

| Fase | O que se prova |
|---|---|
| Reset | depois do reset, o LED está apagado e os pinos no estado seguro |
| 1 | OOK com 1 bit |
| 2 | bytes completos |
| 3 | Manchester |
| 4 | 4-PPM |
| 5 | as 8 velocidades |
| 6 | enquadramento: preâmbulo, SFD, controlo, pausa |
| 7 | mudança de modo entre tramas |
| 8 | casos de erro: byte entregue com o registo cheio, modo reservado (`11`) |
| extra | reset a meio de uma trama; os **256 valores** possíveis de um byte em cada modo; teste aleatório |

- `make sim-fast` salta as velocidades 5–7 (muito lentas de simular). `make sim` faz tudo.
- Teste aleatório com outra "semente": `vvp -n build/tb_lifi_tx.vvp +seed=1234`.
- **Para explicar:** os testes unitários verificam as peças. Este verifica se o carro anda, trava e
  vira, com um "passageiro" (o recetor) que só sabe o que vê pela janela (o LED).

#### `make waves` + GTKWave: ver o circuito a funcionar

```bash
make waves
gtkwave waves/ppm.vcd waves/demo.gtkw        # ou ook.vcd / manchester.vcd
```

Mostra uma trama de 2 bytes (`0x1B` e `0xE4`, que juntos têm os quatro pares de bits `00 01 10 11`).
No Windows 11 o GTKWave abre como uma janela normal. Sem instalar nada, também se pode abrir o
`.vcd` no site https://surfer-project.org.

O que mostrar aos alunos:

- **LED**: o sinal transmitido. Compara OOK, Manchester e PPM para os mesmos dados.
- **SYNC**: sobe durante o preâmbulo e o SFD.
- **BIT_CLK**: marca a primeira metade de cada bit.
- **`dut.u_core.u_fsm.state`**: a máquina de estados (0 repouso, 1 preâmbulo, 2 SFD, 3 dados,
  4 controlo, 5 pausa). Ver a trama "andar" de estado em estado ajuda muito a perceber.

#### `make synth-sky130`: síntese (quanto ocupa)

- **Ferramenta:** Yosys, com a biblioteca de portas da fábrica SKY130 (`sky130_fd_sc_hd`).
- **Resultado:** **314 portas**, das quais **66 flip-flops**, **2 611 µm²**, ~16 % de um tile 1x1.
- **Para explicar:** o Verilog é uma "receita". A síntese transforma-a nas peças concretas que a
  fábrica sabe fazer, e conta quantas são e quanto espaço ocupam.
- **Atenção:** este número é uma estimativa **antes** de arrumar as peças. O valor real vem do
  GitHub (secção 3.1) e é maior, porque o layout acrescenta peças.

#### `make gl-sky130`: teste depois da síntese (*gate-level*)

- Corre **o mesmo teste de sistema** (`tb_lifi_tx.v`), mas sobre a **netlist** sintetizada, em vez
  do Verilog original. (`make gl` faz o mesmo com portas genéricas.)
- **Porquê:** prova que a tradução automática não alterou o comportamento. Há construções em
  Verilog que se comportam de forma diferente na simulação e no hardware real, e este teste
  apanha-as.
- **Para explicar:** depois de traduzir um texto, alguém lê a tradução para confirmar que diz o
  mesmo que o original.

#### `make wokwi` / `make wokwi-export`: a versão gráfica

- Converte o desenho do Wokwi (`wokwi/diagram.json`) em Verilog e compara-o com os moduladores do
  projeto em **4 modos × 4 pares de bits × 12 slots = 192 verificações**.
- `make wokwi-export` faz o mesmo com o Verilog **exportado pelo próprio site Wokwi**.
- **Para explicar:** prova que o desenho com portas (que os alunos conseguem ver e perceber) é
  equivalente ao código.

#### `make cocotb`: os testes do Tiny Tapeout (em Python)

`test/test.py`, os mesmos que o GitHub corre automaticamente. Também tem um recetor em Python que
só olha para o LED.

| Teste | O que verifica |
|---|---|
| `test_reset_e_pinos` | estado depois do reset; quais pinos são entradas e quais saídas |
| `test_modulacoes` | 3 bytes numa trama, em OOK, Manchester e 4-PPM, descodificados só pelo LED |
| `test_velocidades` | velocidades 0–2: a trama dura exatamente `(14 + 5 × n.º bytes) × 4 × slot` ciclos |
| `test_ocupado_overrun_e_reservado` | um byte entregue com o registo cheio, ou no modo `11`, é rejeitado (`ERR`) sem perder dados |
| `test_last_divide_tramas` | o pino `LAST` fecha a trama e o byte seguinte abre uma nova |

- **Para explicar:** o testbench Verilog é o exame completo. O cocotb é um exame mais curto, mas no
  formato oficial que o Tiny Tapeout exige e que corre também sobre o chip final (secção 3.1).

#### `make mutation`: testar os testes

- Faz uma **cópia** do circuito, introduz **um bug de propósito** e confirma que o teste de sistema
  **falha**. Repete para **14 bugs** diferentes, por exemplo: Manchester invertido, PPM no slot
  errado, preâmbulo curto, bits trocados (MSB/LSB), LED aceso durante a pausa, aceitar o modo
  reservado.
- Se algum bug **não** for detetado, o teste tem uma lacuna. Resultado atual: **14/14 detetados**.
- **Para explicar:** como saber se um alarme funciona? Abre-se a porta de propósito e vê-se se toca.
  Um teste que nunca falha pode simplesmente não estar a testar nada.

### 2.4 Demonstração para a aula: "parte o circuito"

Uma maneira muito visual de mostrar para que servem os testes:

1. Abre `src/lifi_modulators.v` e procura a linha do Manchester:
   `assign out = ~(b ^ slot[0]);`
2. Apaga o `~` (inverte o Manchester) e guarda.
3. Corre `make unit`. Aparecem linhas como `ERRO modo=1 dibit=00 slot=0: obtido 0 esperado 1` e o
   `make` pára com erro: o teste aponta exatamente o modo, os bits e o instante que estão errados.
4. Desfaz a alteração com `git checkout src/lifi_modulators.v` e corre `make unit` outra vez: **`PASS`**.

---

## 3. Testes online

### 3.1 GitHub Actions: corre sozinho a cada `git push`

Repositório: https://github.com/Duarte-Diamantino/ttsky-lifi-tx (separador **Actions**).

Cada vez que se envia uma alteração, o GitHub corre três *workflows* em computadores dele, de graça
(o repositório é público):

| Workflow | Trabalho | O que faz | Equivalente offline |
|---|---|---|---|
| **test** | `test` | corre os 5 testes cocotb sobre o Verilog | `make cocotb` |
| **docs** | `docs` | confirma que `info.yaml` e `docs/info.md` estão completos e gera a **folha de dados em PDF** (artefacto "PDF") | — |
| **gds** | `gds` | síntese + place & route + GDS com o fluxo oficial (LibreLane); mede área e timing | `make synth-sky130` (só a síntese) |
| | `precheck` | verificações finais do Tiny Tapeout: regras da fábrica (DRC) com duas ferramentas, pinos no sítio certo, camadas proibidas, tamanho do tile | — |
| | `gl_test` | corre os testes cocotb **sobre o circuito final do layout** | `make gl-sky130` (aproximado) |
| | `viewer` | publica o visualizador 3D no GitHub Pages | — |
| **fpga** | `fpga` | (opcional, só manual) gera um ficheiro para testar numa FPGA | — |

**Como ver os resultados:**

1. Separador **Actions** → clica no *run* mais recente (círculo verde ✅ ou cruz vermelha ❌).
2. Na página **Summary** do workflow `gds` aparecem tabelas com a área, o número de células e os
   avisos. Em baixo há os **artefactos** para descarregar: `tt_submission` (o GDS), `GDS_logs`
   (todos os relatórios), `gds_render` (imagem do chip).
3. Clica num trabalho (ex.: `gl_test`) para ver o registo passo a passo.

**Como voltar a correr:** faz um novo `git push`, ou em **Actions** escolhe o workflow →
**Run workflow**; num *run* que falhou há o botão **Re-run jobs**.

> Os ❌ do commit **"Initial commit"** são normais: é o template vazio, antes de o código ser
> copiado. Só interessa o *run* do commit mais recente.

#### Resultados reais do layout (run de 23/11/2026)

| Medida | Valor | Como explicar |
|---|---|---|
| Tamanho do tile | 161 × 111,52 µm = **17 955 µm²** | menos de 0,02 mm² |
| Células depois do layout | **637** | eram 314 na síntese: o layout junta *tap cells* (ligam o substrato), *buffers* (reforçam sinais) e a **árvore de relógio** |
| Área das células | **4 737 µm²** | maior que a estimativa da síntese (2 611 µm²), pelas mesmas razões |
| Ocupação | **28,7 %** | sobra muito espaço; o fluxo costuma fechar até ~60 % |
| Período de relógio usado na verificação | 20 ns (50 MHz) | o projeto pede 10 MHz (`info.yaml`), ainda mais folgado |
| Folga de *setup*, pior caso | **+10,37 ns** (canto lento: 100 °C, 1,60 V) | o sinal chega com 10 ns de avanço mesmo no chip mais lento e quente |
| Folga de *hold*, pior caso | **+0,11 ns** (canto rápido: −40 °C, 1,95 V) | os sinais não mudam cedo demais; positivo = bom |
| Violações de timing | **0** | |
| Erros DRC / LVS / antena | **0 / 0 / 0** | fabricável, e o desenho é igual ao circuito |

**Setup e hold para caloiros:** um flip-flop é como uma fotografia tirada a cada flanco de relógio.
- **Setup**: o sinal tem de estar **pronto um pouco antes** do clique (senão sai tremido). Folga
  positiva = chegou a tempo.
- **Hold**: o sinal tem de ficar **parado um pouco depois** do clique. Folga positiva = não mexeu
  cedo demais.
- **Cantos (*corners*)**: a fábrica não faz chips todos iguais e a temperatura e a tensão variam.
  Por isso o timing é verificado no caso mais lento (setup) e no mais rápido (hold).

### 3.2 Visualizador 3D

https://duarte-diamantino.github.io/ttsky-lifi-tx/

Mostra o layout real em 3D: as **células** (as portas lógicas) em baixo e as **camadas de metal**
(os fios) por cima. Bom para mostrar aos alunos que "o código virou um desenho físico". Dá para
rodar, fazer zoom e esconder camadas.

### 3.3 Wokwi: a versão gráfica no browser

https://wokwi.com/projects/481391130244247553

É **só o modulador** (15 portas: 2 flip-flops, 3 inversores, 1 XOR, 1 NOR, 3 XNOR, 1 AND e 4 mux), sem
bytes nem trama. Os pares de bits introduzem-se à mão. Não precisa de instalar nada nem de conta.

1. Carrega no ▶ (simular).
2. Põe o interruptor deslizante em **Step** e usa o botão **Step** (tecla `s`): cada toque = 1 slot.
3. DIP 1 e DIP 2 = os 2 bits a enviar (b0 e b1). DIP 3 e DIP 4 = modo:

| DIP 3 | DIP 4 | Modo | LED nos 4 slots, para `00` / `01` / `10` / `11` |
|---|---|---|---|
| off | off | OOK | `0000` / `0011` / `1100` / `1111` |
| on | off | Manchester | `1010` / `1001` / `0110` / `0101` |
| off | on | 4-PPM | `1000` / `0100` / `0010` / `0001` |
| on | on | reservado | LED apagado |

> A legenda dentro do diagrama diz "SW3,SW4 = 01 MAN, 10 PPM". Lida da esquerda para a direita
> engana: é **só o DIP 3** que dá Manchester e **só o DIP 4** que dá PPM, como na tabela acima.

- O analisador lógico do Wokwi grava as 8 saídas. Ao parar a simulação descarrega
  `lifi-wokwi.vcd`, que se abre no GTKWave.
- Ótimo para começar a aula: os alunos **veem** as portas e o LED a piscar antes de verem código.

### 3.4 No chip real (depois do fabrico)

Quando o chip chegar (meses depois do fecho do shuttle), testa-se na **placa de demonstração** do
Tiny Tapeout: o microcontrolador da placa (RP2040) seleciona o projeto, entrega os bytes pelos
pinos `LOAD`/`DATA` e um LED ou recetor ótico verifica a transmissão. É o último degrau da escada.

---

## 4. Sugestão de aula (≈ 60 min)

| Tempo | Atividade | Mensagem |
|---:|---|---|
| 10 min | Wokwi: modulador com o botão Step, nos 3 modos | "um circuito são portas e fios a trabalhar ao mesmo tempo" |
| 10 min | GTKWave: trama completa em `ppm.vcd`, estado da FSM | "a simulação é o filme do circuito" |
| 10 min | `make unit` e `make sim-fast` → `PASS` | "o teste é um exame automático" |
| 10 min | "Parte o circuito" (secção 2.4) → `FAIL` → desfazer | "os testes apanham os erros antes da fábrica" |
| 10 min | GitHub Actions: tabelas de área e timing | "o computador da nuvem faz o chip por nós" |
| 10 min | Visualizador 3D | "o código virou um desenho em silício" |

### Perguntas que costumam aparecer

- **"Porque é que não se testa só no fim?"** Porque um erro encontrado no fim (no chip) já não se
  corrige. Quanto mais cedo, mais barato.
- **"Se a simulação passa, o chip funciona?"** Quase sempre, mas não é garantido. Por isso há os
  testes pós-síntese, o DRC, o LVS e o timing: cada um cobre um risco diferente.
- **"Porque é que a área aumentou depois do layout?"** O layout acrescenta células que não estão no
  código: alimentação, reforço de sinais e distribuição do relógio.
- **"Verilog é programação?"** Parece, mas não. Um programa executa instruções uma a uma. O Verilog
  descreve peças que funcionam **todas ao mesmo tempo**.
