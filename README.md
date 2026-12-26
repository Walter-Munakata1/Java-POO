# Programação Orientada a Objetos em Java

Este repositório reúne exercícios desenvolvidos durante os meus estudos de Análise e Desenvolvimento de Sistemas no SENAI, com o objetivo de consolidar os fundamentos da Programação Orientada a Objetos.

## Exercícios

### Herança: Gerenciador de Funcionários
Sistema em console que cadastra funcionários e gerentes, exibe seus dados e calcula a folha salarial.

- Hierarquia `Pessoa` → `Funcionarios` → `Gerente`
- Classe abstrata
- Sobrescrita de `mostrarDados` e `calcularSalario`
- Listas com `ArrayList`

### Encapsulamento: Conta Bancária
Menu em console para depositar, sacar e consultar saldo.

- Atributos privados com métodos de acesso
- Validação de depósitos e saques
- Interface `ControladorConta`

### Polimorfismo: Animais
Modelagem de diferentes animais que se locomovem, se alimentam e emitem sons de formas próprias.

- Classe abstrata `Animal`
- Subclasses `Mamifero`, `Reptil`, `Peixe` e `Ave`
- Sobrescrita de métodos, como o `locomover` de `Canguru`

## Como executar

1. Abra o projeto no IntelliJ IDEA.
2. Marque a pasta `src` como *Sources Root*.
3. Execute a classe `Main` do exercício desejado.

## Autor

Walter (Munakata)
