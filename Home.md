Welcome to the atividade-imc4 wiki!
Objetivo

O projeto atividade-imc4 tem como objetivo implementar um programa simples em Java que calcule o IMC (Índice de Massa Corporal) de uma pessoa e apresente sua classificação de acordo com os padrões da OMS.

Estrutura do Projeto

Classe CalculoIMC

main(String[] args) → ponto de entrada do programa.

lerValor(Scanner sc, String mensagem) → método para ler e validar entradas do usuário.

calcularIMC(double peso, double altura) → método para calcular o IMC.

classificarIMC(double imc) → método que retorna a classificação do IMC.

 Instalação e Execução

Clone o repositório:

git clone https://github.com/seu-usuario/atividade-imc4.git

Compile o código:

javac CalculoIMC.java

Execute o programa:

java CalculoIMC

Exemplo de Uso
Entrada:
Digite seu peso (kg): 70
Digite sua altura (m): 1.75

Saída:
Seu IMC é: 22.86
Classificação: Peso normal

 Classificação do IMC (OMS)

Abaixo de 18.5 → Abaixo do peso

18.5 a 24.9 → Peso normal

25.0 a 29.9 → Sobrepeso

30.0 ou mais → Obesidade

Status do Projeto

 Versão inicial concluída.
 Possíveis melhorias futuras:

Criar interface gráfica (Swing ou JavaFX).

Adicionar testes unitários (JUnit).

Salvar resultados em arquivo.

 Autoria

Projeto desenvolvido como parte da disciplina Gerência de Configuração.
[atividade-imc4_documentacao.pdf](https://github.com/user-attachments/files/22391397/atividade-imc4_documentacao.pdf)
