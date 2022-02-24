# dev.finances$

> Controle financeiro no navegador: cadastra e exclui transações e mostra entradas, saídas e saldo.

| | |
|---|---|
| **Origem** | Curso: Maratona Discover, da Rocketseat (1ª edição) |
| **Situação** | Concluído (2022) |
| **Tecnologias** | HTML · CSS · JavaScript · localStorage |

<img src="docs/print.png" alt="Tela com transações de exemplo" width="760">

*Tela com transações de exemplo.*

## Sobre o projeto

O dev.finances$ é um controle de finanças pessoais que cabe numa página. A pessoa cadastra o que entrou e o que saiu, e a tela mostra os totais na hora.

Não tem servidor nem cadastro: as transações ficam guardadas no próprio navegador. Foi feito só com HTML, CSS e JavaScript, sem biblioteca, para firmar a base antes de partir para um framework.

## Funcionalidades

- Cadastrar uma transação, com descrição, valor e data.
- Excluir uma transação.
- Ver os totais de entradas, de saídas e o saldo, recalculados a cada mudança.
- Valores em reais e datas no formato brasileiro.
- Aviso quando um campo fica vazio.
- Os dados continuam lá ao fechar e abrir o navegador.
- Layout que se adapta ao celular.

## Como usar

1. Clique em **Nova Transação**.
2. Preencha a descrição, o valor e a data. **Valor negativo é saída**; positivo é entrada.
3. Salve: a transação entra na tabela e os três cartões do alto se atualizam.

## Como funciona

O `scripts.js` é dividido em objetos, cada um com uma tarefa:

| Objeto | O que faz |
|---|---|
| `Modal` | Abre e fecha a janela de cadastro |
| `Storage` | Lê e grava as transações no `localStorage` |
| `Transaction` | Adiciona, remove e soma |
| `DOM` | Desenha a tabela e os cartões |
| `Utils` | Formata valores e datas |
| `Form` | Lê e confere o formulário |
| `App` | Inicia e redesenha a tela a cada mudança |

```mermaid
flowchart LR
    A[Form<br>confere] --> B[Transaction<br>adiciona]
    B --> C[App<br>redesenha]
    C --> D[DOM<br>tabela e totais]
    C --> E[Storage<br>localStorage]
```

## Estrutura de pastas

```
index.html    a página
style.css     aparência
scripts.js    funcionamento
assets/       logo e ícones
docs/         imagem deste README
```

## Como rodar

Baixe o projeto e abra o `index.html` no navegador. Não precisa instalar nada.

## Limitações

Os dados ficam só naquele navegador: limpar os dados do site apaga as transações, e elas não aparecem em outro aparelho.

## O que vi no curso

<details>
<summary>Conteúdo por aula</summary>

### Primeira Aula - Conceitos

- Estrutura da aplicação com HTML
- Estilização com CSS

### Segunda Aula - Finalização de HTML e CSS

- Imagens
- Acessibilidade
- Disposição dos elementos na página
- Responsividade
- Formulário para cadastro de dados
- Modal
- Uma pitadinha de JavaScript

### Terceira Aula - JavaScript

- Objetos
- Tipos e estrutura de dados
- If/else
- Erros
- Funcionalidades
- Adicionar e remover transações
- Calcular
- Salvar no localStorage

</details>

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
