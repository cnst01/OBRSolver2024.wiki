# Execution mode and calibrate mode
Para uma melhor performance do seguidor de linha do robô da Shift To The Future, optamos por fazer um sistema baseado em modos, onde há dois modos de funcionamento do nosso robô: 
### Calibrate mode 
De modo a pegar os valores corretos para uma exímia leitura do verde durante a realização da prova, no período de calibragem do robô, utilizamos de uma lógica relacionada a detecção de cor HSV(Hue Saturation Value) nos sensores esquerdo e direito para que seus valores de verde sejam atualizados. **Para ligar no modo calibragem, basta clicar no botão esquerdo do Spike.**
### Execution mode
É basicamente o seguidor de linha, existe a opção de utilizar o seguidor de linha normal com os valores de verde calibrados(após utilizar o modo de calibragem) ou os valores de verde iniciais pré-setados, que dependendo do caso podem ser um pouco errôneos. **Para ligar no modo de execução, basta clicar no botão direito do Spike.**
