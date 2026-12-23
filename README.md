# Amigo Secreto

**[Testar online](https://nayaractezza.github.io/amigo-secreto/)**

Página simples para sortear um nome em uma lista de amigos. Fiz este projeto para praticar lógica de programação com HTML, CSS e JavaScript.

![Ilustração do projeto Amigo Secreto](assets/amigo-secreto.png)

## O que ela faz

- Adiciona nomes à lista e mostra todos na tela.
- Avisa quando o campo de nome está vazio.
- Sorteia um nome da lista e mostra o resultado.
- Avisa quando há menos de dois nomes para sortear.

Os nomes ficam só na memória da página: ao recarregar, a lista recomeça vazia.

## Como usar

1. Clone o repositório e entre na pasta:

   ```bash
   git clone https://github.com/nayaractezza/amigo-secreto.git
   cd amigo-secreto
   ```

2. Abra o arquivo `index.html` no navegador. Não precisa instalar nada.
3. Digite um nome e clique em **Adicionar**. Repita para cada pessoa.
4. Clique em **Sortear amigo** para ver o resultado.

## Como funciona

A lógica está no `app.js`, em três funções:

- `adicionarAmigo()`: valida o campo, guarda o nome em um array e limpa o campo.
- `atualizaLista()`: percorre o array e recria a lista na tela.
- `sortearAmigo()`: escolhe uma posição do array com `Math.random()` e exibe o nome sorteado.

## Estrutura

```plaintext
amigo-secreto/
├── index.html   # Estrutura da página
├── style.css    # Estilos
├── app.js       # Lógica do sorteio
└── assets/      # Imagens
```

## Tecnologias

`HTML` `CSS` `JavaScript`
