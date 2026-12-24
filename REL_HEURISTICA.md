# Relatório de Avaliação Heurística — Pet Shop

**Projeto:** Gerenciador de Pet Shop  
**Disciplina:** Programação Web  
**Atividade:** Semana 6 — Avaliação Heurística e Acessibilidade  
**Data:** 23/12/2026

## 1. Objetivo

Avaliar a usabilidade e a acessibilidade da aplicação de gerenciamento de tutores e animais, identificando problemas na interação, no feedback das operações e na navegação por teclado.

## 2. Metodologia

A avaliação foi realizada por meio de testes práticos na aplicação e inspeção do código HTML, CSS e JavaScript.

Foram avaliados:
- Cadastro, edição e exclusão de tutores e animais;
- Validação dos campos e tratamento de erros;
- Feedback durante as operações;
- Navegação e foco pelo teclado;
- Comportamento da interface após alterações nos dados;
- Elementos de acessibilidade presentes no HTML.

## 3. Problemas identificados

### Problema 01 — Ausência de indicador durante o salvamento

- **Categoria:** Feedback do sistema / SPA.
- **Gravidade:** 2 — Problema de usabilidade moderado.
- **Evidência:** Durante o envio dos formulários, o botão permanece com o mesmo texto e não fica desabilitado. A confirmação aparece somente após a conclusão da operação.
- **Consequência:** O usuário não consegue perceber claramente que a operação está em andamento e pode tentar enviar novamente.
- **Recomendação:** Exibir um estado de carregamento no botão e desabilitá-lo temporariamente durante o envio.

### Problema 02 — Foco não é restaurado após exclusão

- **Categoria:** Acessibilidade / Navegação por teclado.
- **Gravidade:** 2 — Problema de usabilidade moderado.
- **Evidência:** Após excluir um registro, a aplicação atualiza a lista, mas o foco retorna ao início da página, em vez de ser direcionado para um elemento útil.
- **Consequência:** Usuários que navegam pelo teclado precisam percorrer novamente os elementos da página.
- **Recomendação:** Após a exclusão, direcionar o foco para um elemento adequado, como o título da lista ou o próximo registro.

### Problema 03 — Edição não direciona o foco ao formulário

- **Categoria:** Acessibilidade / Navegação por teclado.
- **Gravidade:** 2 — Problema de usabilidade moderado.
- **Evidência:** As funções de edição utilizam `scrollIntoView()` para levar o formulário até a área visível, mas não definem explicitamente um novo foco.
- **Consequência:** O conteúdo é deslocado visualmente, mas a posição do foco pode permanecer no botão de edição da tabela.
- **Recomendação:** Ao iniciar uma edição, direcionar o foco para o primeiro campo editável do formulário.

### Problema 04 — Botões de ação sem identificação contextual

- **Categoria:** Acessibilidade / Identificação de controles.
- **Gravidade:** 2 — Problema de usabilidade moderado.
- **Evidência:** Os botões das tabelas são criados com os textos genéricos “Editar” e “Excluir”, sem identificação acessível adicional que informe o registro correspondente.
- **Consequência:** Para usuários de leitores de tela, vários botões podem apresentar nomes iguais, dificultando identificar a qual tutor ou animal cada ação pertence.
- **Recomendação:** Acrescentar nomes acessíveis contextualizados, como “Editar tutor João” ou “Excluir animal Rex”, utilizando `aria-label`.

### Problema 05 — Estados de carregamento sem anúncio acessível

- **Categoria:** Acessibilidade / Feedback dinâmico.
- **Gravidade:** 2 — Problema de usabilidade moderado.
- **Evidência:** As mensagens de carregamento são atualizadas nas áreas `estadoTutores` e `estadoAnimais`, mas esses elementos não possuem uma região `aria-live`. A região `#aviso` possui `aria-live="polite"`, porém os estados de carregamento são exibidos em outros elementos.
- **Consequência:** Usuários de leitores de tela podem não ser informados automaticamente quando as listas entram em carregamento ou apresentam mudanças de estado.
- **Recomendação:** Utilizar regiões acessíveis com `aria-live` nos elementos de estado das listas.

## 4. Aspectos positivos identificados

Durante a avaliação, também foram observados comportamentos adequados:

- Os formulários apresentam rótulos associados aos campos.
- Os campos obrigatórios impedem o envio quando não são preenchidos.
- O sistema informa quando um e-mail ou CPF já está cadastrado.
- Os dados digitados são preservados quando ocorre erro no envio.
- A exclusão de registros solicita confirmação.
- Não é permitido excluir um tutor que ainda possui animais vinculados.
- A aplicação apresenta mensagem quando não consegue se comunicar com a API.
- A navegação por teclado apresenta indicação visual de foco.
- A interface utiliza estrutura semântica e configuração de idioma `pt-BR`.
- A região de avisos possui `aria-live="polite"`.

## 5. Prioridades para o Projeto 2

Considerando os problemas identificados, recomenda-se priorizar:

1. Melhorar o feedback das operações, com indicadores de carregamento e prevenção de envios repetidos.
2. Aprimorar a acessibilidade da navegação, garantindo gerenciamento adequado do foco e identificação contextual dos botões.
3. Tornar os estados dinâmicos da aplicação perceptíveis também para usuários de tecnologias assistivas.

## 6. Considerações finais

A avaliação demonstrou que a aplicação apresenta funcionalidades principais operacionais, com validações, mensagens de retorno e recursos básicos de acessibilidade.

Entretanto, foram identificadas oportunidades de melhoria relacionadas ao feedback das operações e à navegação por teclado e leitores de tela.

As recomendações apresentadas podem orientar o aprimoramento da interface e servir de referência para o desenvolvimento do Projeto 2.