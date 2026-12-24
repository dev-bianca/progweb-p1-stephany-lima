# S6 · Parte A — Achados no painel de clientes

**Avaliadora:** Stephany Bianca Silva Lima

## Problemas encontrados antes dos consertos

| # | Onde | O que observei | Heurística | Gravidade (0–4) |
|---|---|---|---|---|
| 1 | Botão de cadastro | O botão apresenta apenas o texto técnico "POST". | 2 — Correspondência com o mundo real | 3 |
| 2 | Campos do formulário | Os campos mostram apenas abreviações técnicas como `nm_cliente` e não possuem rótulos visíveis. | 2 — Correspondência com o mundo real | 3 |
| 3 | Campo CPF | Não existe orientação clara sobre o formato esperado do CPF. | 5 — Prevenção de erros | 2 |
| 4 | Mensagens de erro | A mensagem de erro aparece por pouco tempo e desaparece rapidamente. | 1 — Visibilidade do estado do sistema | 3 |
| 5 | Cadastro | Não há indicação adequada de que a operação está sendo processada. | 1 — Visibilidade do estado do sistema | 3 |
| 6 | Edição | A interface não deixa claro o modo de edição nem oferece um cancelamento evidente. | 1 — Visibilidade do estado do sistema | 2 |
| 7 | Exclusão | O cliente é removido diretamente, sem confirmação da ação. | 5 — Prevenção de erros | 3 |
| 8 | Navegação por teclado | A tecla Tab não alcança os controles de cadastro e exclusão. | 7 — Flexibilidade e eficiência de uso | 4 |
| 9 | Foco do teclado | Não existe indicação visual clara do elemento que está selecionado. | 7 — Flexibilidade e eficiência de uso | 3 |
| 10 | Tabela de clientes | Os títulos das colunas são abreviados e pouco claros. | 2 — Correspondência com o mundo real | 2 |
| 11 | Atualização da página | Os clientes cadastrados voltam à lista original após atualizar a página. | 1 — Visibilidade do estado do sistema | 2 |

## Lighthouse — Acessibilidade (Desktop)

- Antes dos consertos: **71**
- Depois do Passo A6: não foi medido separadamente.
- Depois do Passo A7: não foi medido separadamente.
- Depois do Passo A8: **100**

## Teste do teclado

- Antes: o Tab alcançava apenas os três campos do formulário, sem chegar aos controles de cadastro, edição e exclusão.
- Depois: o foco fica visível e a navegação alcança os botões de edição e remoção.

## Problemas resolvidos

- Rótulos e identificação dos campos do formulário.
- Botões de ação acessíveis pelo teclado.
- Mensagens de status das operações.
- Confirmação antes da exclusão.
- Indicação do modo de edição e opção de cancelamento.
- Melhorias de contraste e foco visível.
- Estrutura semântica e identificação do idioma da página.