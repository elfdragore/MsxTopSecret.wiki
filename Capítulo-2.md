## SLOTS E CARTUCHOS

A CPU Z80A, que é usada nos micros MSX, é capaz de endereçar
diretamente apenas 64 Kbytes de memória. Nos micros MSX, entretanto,
usando a técnica de slots e páginas, o Z80A pode acessar até 1 megabyte
de memória, de forma não linear[1][1]

#### SLOTS
Há dois tipos de slots: os slots primários e os slots secundários.
Os slots primários são em número de quatro e estão conectados diretamente
à CPU. Cada slot é dividido em quatro partes de 16 Kbytes, perfazendo
64 Kbytes, denominadas “páginas”. Uma página de mesmo número
ocupa sempre o mesmo espaço de endereçamento da CPU, e por
isso apenas quatro páginas de número diferente podem ficar ativas ao
mesmo tempo, ainda que em slots diferentes. A ilustração abaixo mostra
como os slots e páginas são organizados.


| Faixa de Endereços | Página  | Slot 0 | Slot 1 | Slot 2 | Slot 3 |
|--------------------|---------|--------|--------|--------|--------|
| de 0000H até 3FFFH | 0       | P0  S0 | P0  S1 | P0  S2 | P0  S3 |
| de 4000H até 7FFFH | 1       | P1  S0 | P1  S1 | P1  S2 | P1  S3 |
| de 8000H até BFFFH | 2       | P2  S0 | P2  S1 | P2  S2 | P2  S3 |
| de C000H até FFFFH | 3       | P3  S0 | P3  S1 | P3  S2 | P3  S3 |

Cada slot primário pode suportar até quatro slots secundários. A
escolha das páginas continua sendo possível da mesma forma que nos
slots primários: apenas quatro páginas podem ficar ativas ao mesmo
tempo, ainda que em slots primários e secundários diferentes.

Na página seguinte está ilustrado como ficam estruturados os slots
primários e secundários. Podem haver 16 slots no máximo, dos quais
usualmente 8 são reservados para a expansão do sistema e os outros 8
ficam disponíveis para o usuário.


[1]: É necessário um certo cuidado para não confundir a técnica de slots com a expansão
de memória “Memory Mapper” que utiliza outro artifício para que cada slot possa acessar
efetivamente até 4 megabytes não lineares. A introdução da nova CPU R800, de 16 bits, nos
modelos MSX turbo R, não altera a técnica de slots e páginas.
