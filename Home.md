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

<img width="461" alt="image" src="https://github.com/cnst01/OBRSolver2024/assets/47807955/95b8e479-d7e4-40ba-9089-f4401daafe76">

### Axis Correction
Com o intuito de resolver curvas acentuadas e garantir que o robô permaneça dentro do caminho, o Axis Correction tem a responsabilidade de utilizar do rastreio da linha de modo robusto. Dividindo entre o período de Corner e Suave, o Corner responsável por resolver as curvas e sair da zona mais hostil, enquanto o Suave tem a missão de recompor o alinhamento do robô novamente.


<img width="393" alt="image" src="https://github.com/cnst01/OBRSolver2024/assets/47807955/4652b606-8500-49e9-b414-fed7f3a9cc12">


### Intersection Solver
Na prova da OBR, existem além de linhas a seguir, intersecções a se resolver, para isso estão dispostas na arena quadrados verdes, que apontam a direção para qual o robô deve seguir. Para resolver essa tarefa fizemos uma função, seguindo a lógica proposta nesse diagrama.

<img width="292" alt="image" src="https://github.com/cnst01/OBRSolver2024/assets/47807955/e7bdcff8-7a3e-4463-bda9-c2bf82e945d1">

### Recovery Task
Como última alternativa, caso aconteçam inúmeros erros e o robô perca a linha de vez, criamos uma função que tenta utilizar os movimentos anteriores do robô, assim como previsões de possibilidades para tentar coloca-lo de volta no trajeto.

<img width="640" alt="image" src="https://github.com/cnst01/OBRSolver2024/assets/47807955/d9298cca-aaa3-4fa8-9925-b6c2abd5452a">

# Execution mode and calibrate mode
Para uma melhor performance do seguidor de linha do robô da Shift To The Future, optamos por fazer um sistema baseado em modos, onde há dois modos de funcionamento do nosso robô: 
## Calibrate mode 
De modo a pegar os valores corretos para uma exímia leitura do verde durante a realização da prova, no período de calibragem do robô, utilizamos de uma lógica relacionada a detecção de cor HSV(Hue Saturation Value) nos sensores esquerdo e direito para que seus valores de verde sejam atualizados. **Para ligar no modo calibragem, basta clicar no botão direito do Spike.**
### Modo de Calibragem Vermelho
Após setar o modo de calibragem clicando no botão direito, basta pressionar o botão esquerdo pra ativar a calibragem do vermelho
### Modo de Calibragem Verde
Após setar o modo de calibragem clicando no botão esquerdo, basta pressionar o botão direito pra ativar a calibragem do verde
## Execution mode
É basicamente o seguidor de linha, existe a opção de utilizar o seguidor de linha normal com os valores de verde calibrados(após utilizar o modo de calibragem) ou os valores de verde iniciais pré-setados, que dependendo do caso podem ser um pouco errôneos. **Para ligar no modo de execução, basta clicar no botão esquerdo do Spike.**

