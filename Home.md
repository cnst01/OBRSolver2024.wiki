Welcome to the OBRSolver2024 wiki!

# OBR Solver 2024 SttF
Para a temporada 2024 a equipe Shift to the Future do Colégio Marista São Francisco optou por trabalhar em diferentes frentes, abordando a prova da OBR com cautela e redundância.

***
## Seguidor de Linha

Para entender e estabelecer a lógica necessária no desafio, levando em consideração as possibilidades de equipamento e tempo, criamos um diagrama da programação do seguidor de linha de maneira geral que desenvolveremos para a competição.
     
![line_follower](https://github.com/cnst01/OBRSolver2024/assets/47807955/b2b0978d-2991-497f-bc54-4950b1055ddb)

Dentro da estrutura criada estão incluidos: 
* sistema de logging;
* múltiplos sistemas de rastreio da linha;
* observador de intersection.

***
### Proportional Align
Buscando fazer rastreio suave, mantendo o robô estável enquanto faz um trajeto mais retilínio, ou com curvas mais abertas, o proportional align como o nome sugere, utiliza a proporção da refração do sensor para gerir os motores.

![proportional-align](https://github.com/cnst01/OBRSolver2024/assets/47807955/5033c180-2ce2-48d7-8275-dc41e3ad969b)

### Axis Correction
Com o intuito de resolver curvas acentuadas e garantir que o robô permaneça dentro do caminho, o Axis Correction tem a responsabilidade de utilizar do rastreio da linha de modo robusto. Dividindo entre o período de Corner e Suave, o Corner responsável por resolver as curvas e sair da zona mais hostil, enquanto o Suave tem a missão de recompor o alinhamento do robô novamente.


![Axis_Correction](https://github.com/cnst01/OBRSolver2024/assets/47807955/722bc852-849e-4aba-85b6-f9cce646b91b)



