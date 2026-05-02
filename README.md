# Gerador de Senhas — JavaScript

Um gerador de senhas aleatórias simples desenvolvido em JavaScript puro, criado como projeto de estudo de lógica de programação.

---

## Sobre o Projeto

Este script gera automaticamente uma senha aleatória com:

- Tamanho entre **8 e 12 caracteres**
- Combinação de **letras minúsculas**, **letras maiúsculas**, **números** e **caracteres especiais**

---

##  Como Executar

### Pré-requisitos

- [Node.js](https://nodejs.org/) instalado na máquina

### Rodando o script

```bash
node gerador_senhas
```

### Exemplo de saída

```
Tamanho da senha: 10
Senha gerada: aT3#kR7!Xq
```

---

## Como Funciona

### Conjuntos de caracteres

O script define 4 grupos de caracteres que serão usados na composição da senha:

```js
const letra = 'a b c d e f g h i j k l m n o p q r s t u v w x y z';
const numero = '0 1 2 3 4 5 6 7 8 9';
const letraMaiuscula = letra.toUpperCase();
const caracteresEspeciais = '! @ # $ % ^ & * ( ) _ + ~ ` | [ ] : ; ? > < , . / - =';
```

---

### `tamanhoSenhaAleatoria()`

Gera um número aleatório entre **8 e 12** (inclusivo) usando recursão.

```js
function tamanhoSenhaAleatoria(){
    let numero = Math.floor(Math.random() * 20) + 1;
    if(numero < 8 || numero > 12){
        return tamanhoSenhaAleatoria(); // tenta novamente se fora do intervalo
    }
    return numero;
}
```

| Etapa | Descrição |
|-------|-----------|
| `Math.random() * 20` | Gera um decimal entre 0 e 19 |
| `Math.floor(...)` | Arredonda para inteiro |
| `+ 1` | Garante que o mínimo seja 1 |
| `< 8 \|\| > 12` | Recusa números fora do intervalo e tenta novamente |

---

### `gerarSenha(tamanho)`

Monta a senha selecionando caracteres aleatórios do pool completo.

```js
function gerarSenha(tamanho){
    let arrayLetras            = letra.split(' ');
    let arrayNumero            = numero.split(' ');
    let arrayLetraMaiuscula    = letraMaiuscula.split(' ');
    let arrayCaracteresEspeciais = caracteresEspeciais.split(' ');

    let arrayTotal = [...arrayLetras, ...arrayNumero, ...arrayLetraMaiuscula, ...arrayCaracteresEspeciais];
    let senha = '';

    for(let i = 0; i < tamanho; i++){
        let indiceAleatorio = Math.floor(Math.random() * arrayTotal.length);
        senha += arrayTotal[indiceAleatorio];
    }
    return senha;
}
```

| Etapa | Descrição |
|-------|-----------|
| `.split(' ')` | Transforma a string em array de caracteres individuais |
| Spread `[...]` | Une todos os arrays em um único pool de caracteres |
| Loop `for` | Sorteia `tamanho` caracteres aleatórios e concatena na senha |

---

### Execução principal

```js
const tamanho = tamanhoSenhaAleatoria();         // define o tamanho UMA VEZ
console.log('Tamanho da senha:', tamanho);
console.log('Senha gerada:', gerarSenha(tamanho)); // usa o mesmo tamanho
```

> É importante salvar o resultado de `tamanhoSenhaAleatoria()` em uma variável antes de usar. Chamar a função duas vezes geraria números diferentes, fazendo o tamanho exibido não corresponder ao tamanho real da senha.

---

##  Estrutura do Projeto

```
projeto_senhas/
└── gerador_senhas    # Script principal em JavaScript
└── README.md         # Documentação do projeto
```

---

##  Tecnologias

- **JavaScript** (Node.js)

---

##  Conceitos Praticados

- Funções e recursão
- `Math.random()` e `Math.floor()`
- Manipulação de strings com `.split()`
- Spread operator (`...`)
- Loops com `for`
- Escopo de variáveis

---

## Autor
Cauã Faria de Pretes Cruz
Desenvolvido como projeto de estudo de programação.
