# Capítulo 1

#### INTRODUÇÃO AO SISTEMA

O sistema MSX foi criado em 1.983 e anunciado oficialmente no
dia 27 de junho desse mesmo ano pela Microsoft, detentora do padrão
na época. O MSX foi criado com arquitetura aberta, podendo qualquer
empresa fabricá-lo sem ter que pagar “royalties”.
As especificações previam que todos os micros MSX seriam compatíveis
em pontos estratégicos, e que todas as versões que viessem a
ser criadas posteriormente manteriam a compatibilidade com o padrão
original.

Atualmente, já existe a quarta versão, o MSX turbo R, e na prática
a compatibilidade tem se mantido. De fato, sempre há pequenas alterações
em função do desenvolvimento tecnológico ou da não utilização
de determinados recursos pelos programadores e pelos usuários em
geral. Assim, do MSX1 para o MSX2, a expansão de memória em slots,
de manuseio complicado, foi substituída por uma expansão chamada
“Memory Mapper” ou “Memória Mapeada”. Seu VDP (processador de
vídeo) também foi substituído por outro bem mais poderoso, além de ter
vários periféricos opcionais padronizados, como o MSX Audio, por
exemplo. Do MSX2 para o MSX2+ a RAM principal passou a ser
constituída pelos primeiros 64 Kbytes da Memória Mapeada, economizando
com isso um slot, além de ter algumas funções do VDP alteradas.
Já do MSX2+ para o MSX turbo R as mudanças foram mais radicais:
eliminou-se a interface de cassete, que tornara-se totalmente obsoleta e
introduziu-se uma nova CPU de 16 bits, a R800, totalmente compatível
com o Z80, porém incrivelmente mais rápida que este.

Assim, apesar dessas pequenas alterações que teoricamente destruiriam
a compatibilidade, na prática o MSX turbo R é compatível com
todos os modelos anteriores. Na tabela abaixo estão ilustradas as principais
características e diferenças entre os quatro modelos MSX que existem
atualmente.


|                |MSX 1      |MSX 2                    |MSX 2+                       |MSX TURBO R             
|----------------|-----------|-------------------------|-----------------------------|------------------------
|CPU             |Z80 3,58MHz|Z80 3,58MHz              |Z80 3,58MHz                  |Z80 3,58MHz R800 7,16MHz
|RAM mínima      |8 Kbytes   |64 Kbytes                |64 Kbytes                    |256 Kbytes
|RAM máxima      |1 Mbyte *  |64 Mbytes *              |64 Mbytes *                  |64 Mbytes *
|VRAM            |16 Kbytes  |64/128 Kb                |128 Kbytes                   |128 Kbytes
|VDP             |TMS9918    |V9938                    |V9958                        |V9958
|ROM Standard    |32K Main   |32K Main 16K SubROM      |32K Main 32K SubROM 16K DOS1 |32K Main 48K SubROM 16K DOS1 48K DOS2 
|Interface CAS   |Standard   |Standard                 |Standard                     |Não
|Interf. Impress.|Opcional   |Standard                 |Standard                     |Standard
|Slots Externos  |1 ou 2     |2                        |2                            |2
|PSG             |Standard   |Standard                 |Standard                     |Standard
|MSX Audio       |Não        |Opcional                 |Opcional                     |Opcional
|FM Sound        |Não        |Opcional                 |Standard                     |Standard
|PCM             |Não        |Não                      |Não                          |Standard
|Disk Drive      |Opcional   |Opcional                 |Standard 3½ DD               |Standard 3½ DD
|MSX Basic       |Versão 1.0 |Versão 2.0               |Versão 3.0                   |Versão 4.0
|MSX-DOS         |Versão 1.0 |Versão 1.0, 2.0 opcional |Versão 1.0, 2.0 opcional     |Versão 1.0, 2.0 standard


     * A RAM máxima refere-se ao máximo teórico que poderia ser conectado à CPU. De fato, no caso do MSX1, só podem ser conectados em cada slot apenas 64K de RAM e como há 16 slots ao todo, isso resulta no máximo teórico de 1 Mbyte. No caso do MSX2 em diante, até 4 Mbytes podem ser conectados em cada slot, através de uma expansão chamada Memória Mapeada, resultando num máximo teórico de 64 Mbytes. Entretanto, a maioria dos softwares que reconhecem a Mapper conseguirão usar apenas 4 Mbytes (256 páginas lógicas), embora alguns deles reconheçam a Mapper em slots diferentes.


#### 1 - ARQUITETURA INTERNA

No MSX1, existem 4 chips centrais que desempenham funções
específicas no micro. Esses chips são designados pelas siglas CPU, VDP,
PSG e PPI. Como cada um, à exceção da PPI, possui certa capacidade
de processamento, diz-se que o MSX possui multiprocessamento, teoria
muitas vezes contestada.

#### A CPU

A CPU (Center Procedure Unit - Unidade Central de Processamento)
é a responsável pela execução dos programas. O chip usado é o veterano
Z80A, da Zilog, com um clock de 3,58 MHz. A capacidade de processamento desse chip, entretanto, se mostrou insuficiente. Por isso, apareceram
MSX turbinados a 7 MHz e a partir do MSX2+ não havia mais a exigência
clock fixo de 3,58 MHz nas especificações básicas. Posteriormente foi
desenhada uma CPU específica para o MSX, a R800, de 16 bits, que era
bem mais rápida que o Z80A e que foi usada nos modelos MSX turbo R.

###### WAIT STATES

No MSX, é gerado um wait state durante a execução do ciclo M1.
Assim, se uma instrução do Z80 tiver 2 ciclos M, serão gerados 2 wait
states durante a execução da mesma.

#### O VDP

O VDP (Video Display Processor - Processador de Apresentação
de Vídeo) é o chip responsável pelo processamento de vídeo. Ele está
detalhadamente descrito no capítulo 5 (O vídeo e o VDP). O VDP usado
no MSX1 é o TMS9918A, da Texas Instruments, que foi logo substituído
pelo V9938, específico para o MSX2, bem mais poderoso. Depois veio o
V9958, com algumas funções adicionais. Mas o V9958 mostrou-se muito
lento e limitado, e houve uma tentativa de uso do V9990, bem mais
rápido, mas não foi muito bem aceito pelos usuários, possivelmente por
não ser totalmente compatível com o V9958.

#### O PSG

O PSG (Programmable Sound Generator - Gerador de Sons Programável)
é o chip responsável pela geração de sons. Ele também controla
as portas de joystick. O chip usado é o AY-3-8910A, da General Instruments.
Por ser extremamente limitado, logo surgiram alternativas. A
primeira foi o MSX-Audio, que não se popularizou. Depois veio o OPLL,
este sim bastante popular, com muitos softwares. No mesmo caminho
surgiu o SCC e depois o PCM nos modelos MSX turbo R. Um cartucho
de som, o Moonsound, utilizava o OPL4, um chip muito avançado com
qualidade de som igual à dos CD´s, mas obteve aceitação bastante reduzida.
Uma alternativa bastante barata foi o Covox, que é ligado à porta
de impressora. Todos esses geradores estão descritos detalhadamente
no capítulo 6 (Geradores de áudio).

#### A PPI

A PPI (Peripheral Programmable Interface - Interface de Períféricos
Programável) é a “pedra de toque” do MSX. É ela que faz o MSX ser tão
flexível. Suas duas principais tarefas são o controle de teclado e a seleção
de slots e páginas de memória. O chip responsável, o 8255A da Intel, foi
mantido até o modelo MSX turbo R. Apesar de ter sido embutida no MSX
Engine nos modelos mais recentes, seu funcionamento é idêntico ao MSX1.
No capítulo 2 pode ser visto como funciona o sistema de slots e páginas.
