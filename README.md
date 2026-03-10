# Desafio de Controle de Fluxo - Contador

Um programa Java que recebe dois números inteiros via terminal e realiza uma contagem iterativa imprimindo os números incrementados.

## 📋 Descrição do Desafio

O sistema recebe dois parâmetros via terminal que representam dois números inteiros. Com base nesses números, o programa calcula a quantidade de iterações (for) necessárias e imprime uma mensagem para cada número incrementado.

### 🎯 Objetivo

- Receber dois números inteiros como entrada
- Validar se o segundo parâmetro é maior que o primeiro
- Calcular a diferença entre eles para determinar o número de iterações
- Imprimir uma mensagem para cada iteração

## 📁 Estrutura do Projeto

```
desafio-controle-fluxo/
├── src/
│   ├── Contador.java                        # Classe principal com lógica de contagem
│   └── ParametrosInvalidosException.java    # Exceção customizada
├── bin/                                     # Diretório com arquivos compilados
└── README.md                                # Este arquivo
```

## 💻 Classes

### Contador.java
- **main()**: Lê dois inteiros via Scanner
- **contar()**: Valida os parâmetros e executa a contagem

### ParametrosInvalidosException.java
- Exceção customizada que estende `Exception`
- Lançada quando o primeiro parâmetro é maior que o segundo

## 🚀 Como Usar

### Compilação
```bash
javac -d bin src/*.java
```

### Execução
```bash
java -cp bin Contador
```

### Entrada
O programa solicitará dois números inteiros:
```
Digite o primeiro parâmetro
12
Digite o segundo parâmetro
30
```

### Saída
```
Imprimindo o número 1
Imprimindo o número 2
Imprimindo o número 3
...
Imprimindo o número 18
```

## ✅ Validações

- **Entrada válida**: Se o segundo parâmetro > primeiro parâmetro
  - ✓ Calcula a diferença
  - ✓ Executa o loop com sucesso

- **Entrada inválida**: Se o primeiro parâmetro ≥ segundo parâmetro
  - ✗ Lança `ParametrosInvalidosException`
  - ✗ Exibe mensagem: "O segundo parâmetro deve ser maior que o primeiro"

## 📊 Exemplos

### Exemplo 1 - Caso Válido
```
Entrada: 12 e 30
Diferença: 30 - 12 = 18 iterações
Saída: Imprimindo o número 1 até 18
```

### Exemplo 2 - Caso Inválido
```
Entrada: 30 e 12
Validação: 30 > 12 ❌
Exceção: "O segundo parâmetro deve ser maior que o primeiro"
```

## 🔧 Tecnologias

- **Linguagem**: Java
- **JDK**: 21.0.7
- **Conceitos**: 
  - Controle de fluxo (for)
  - Exceções customizadas
  - Try-catch
  - Scanner para entrada

## 📝 Pontos Principais

1. **Exceção Personalizada**: Implementação de exceção que estende `Exception`
2. **Tratamento de Erros**: Uso de try-catch para capturar exceções
3. **Lógica de Contagem**: Cálculo dinâmico do número de iterações
4. **Validação de Entrada**: Verificação antes da execução da lógica principal

## ✨ Status

✅ Código implementado e testado com sucesso
