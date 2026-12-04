# EcoAudit — Especificação funcional e registro de decisões

**Versão:** 0.1  
**Data:** 27/11/2026  
**Status:** Em definição — ainda não é uma implementação funcional

## 1. Objetivo

Construir um protótipo web responsivo para um ecoponto, com armazenamento local, gestão de funcionários e produtos, registro de compras e vendas, controle de estoque e auditoria financeira e operacional.

O protótipo deverá permitir verificar quem realizou cada operação, quando ela ocorreu, quais valores e quantidades foram registrados e quais alterações administrativas foram feitas.

## 2. Metodologia de qualidade e auditoria

O arquivo `alpha.md` fornecido pelo usuário contém o prompt Hidra., voltado à avaliação crítica de respostas. Seus princípios serão usados como referência de qualidade do projeto:

- precisão e calibração;
- fundamentação e rastreabilidade;
- análise crítica de premissas;
- clareza e proporcionalidade;
- registro de limitações;
- integridade e transparência.

O prompt original não deve ser confundido com este documento de especificação do produto.

## 3. Perfis de acesso

### 3.1 Administrador

Responsável pelo controle administrativo, comercial e financeiro. Poderá:

- cadastrar, editar, ativar e inativar funcionários;
- cadastrar e editar produtos;
- definir preços de referência de compra e venda;
- bloquear e reativar produtos;
- registrar compras e vendas;
- aprovar preços negociados;
- cadastrar preços previamente autorizados;
- consultar todas as operações;
- administrar o estoque;
- consultar custos, receitas, margens e resultados consolidados;
- corrigir ou cancelar operações com justificativa e trilha de auditoria;
- consultar relatórios individuais e gerais.

### 3.2 Funcionário

Terá acesso operacional. Poderá:

- consultar produtos disponíveis para operação;
- registrar compras;
- registrar vendas, respeitando as regras de autorização de preço;
- consultar seu próprio histórico e suas próprias operações;
- emitir/consultar romaneios relacionados às compras que realizou, conforme a política de acesso definida.

Não poderá:

- alterar preços de referência;
- bloquear ou excluir produtos;
- consultar margens, lucros ou resultados comerciais consolidados;
- editar ou apagar operações concluídas;
- consultar operações de outros funcionários, salvo se uma necessidade operacional futura justificar essa permissão.

### 3.3 Princípio de segurança

As permissões deverão ser verificadas na lógica de negócio, e não apenas pela ocultação de botões na interface.

Como o protótipo usa armazenamento local, credenciais e permissões locais servem para demonstração e controle operacional básico. Não constituem segurança forte contra alguém com acesso técnico ao navegador ou ao dispositivo. Uma versão de produção deverá usar autenticação e autorização no servidor.

## 4. Produtos e preços

Cada produto terá, no mínimo:

- identificador único;
- nome;
- unidade de medida;
- status (ativo ou bloqueado);
- preço de referência de compra;
- preço de referência de venda;
- datas e responsáveis pelas alterações administrativas.

Somente o administrador poderá alterar os preços de referência e o status de compra/venda do produto.

Produtos com histórico de movimentações não deverão ser apagados fisicamente. Para impedir novas compras, o administrador deverá bloqueá-los, preservando o histórico. A política para bloquear compras e vendas separadamente deverá ser definida na implementação.

### 4.1 Preservação histórica de preços

Cada compra ou venda deverá guardar uma fotografia dos valores aplicados no momento da operação. Alterar o preço de referência do produto não poderá modificar operações antigas.

Valores monetários deverão ser armazenados em centavos inteiros, evitando erros comuns de ponto flutuante. Quantidades poderão aceitar casas decimais conforme a unidade e a precisão definida para cada produto.

Não deverá ocorrer arredondamento automático de valores negociados sem uma regra explícita. O valor final acordado deverá ser preservado exatamente em centavos.

## 5. Compras e romaneios

Funcionários e administrador poderão registrar compras.

Cada compra deverá registrar:

- identificador da operação;
- data e hora;
- funcionário responsável pela execução;
- usuário que registrou a operação, caso seja diferente;
- fornecedor/cliente que entregou o material, se informado;
- produtos, quantidades, unidades e preços unitários;
- totais por item e total geral;
- situação da operação;
- referência ao romaneio emitido.

### 5.1 Romaneio

No momento da compra, o sistema deverá gerar um romaneio apresentável ao fornecedor, com:

- identificação do ecoponto;
- número único e sequencial;
- data e hora;
- identificação do funcionário;
- identificação do fornecedor, quando disponível;
- itens, quantidades, preços unitários e subtotais;
- total geral;
- campos de assinatura, se desejados;
- opção de impressão e geração de PDF.

O romaneio deverá preservar os dados originais da compra, mesmo que os preços de referência sejam alterados depois.

## 6. Vendas e autorização de preços

Funcionários e administrador poderão realizar vendas.

O administrador define o preço de referência. Um funcionário não poderá alterar esse preço de referência, mas poderá registrar uma negociação com valor diferente somente quando houver autorização administrativa válida.

### 6.1 Três mecanismos de autorização escolhidos

O usuário escolheu a combinação dos três mecanismos:

1. **Senha administrativa:** o administrador reautentica/autoriza a operação usando sua credencial.
2. **Acesso à conta administrativa:** o administrador entra na própria conta e aprova a negociação.
3. **Preços previamente autorizados:** o administrador cadastra condições ou valores autorizados que podem ser usados sem nova aprovação individual, dentro dos limites cadastrados.

Esses mecanismos devem ser implementados com significado claro e sem duplicidade. A sessão na conta administrativa identifica o administrador; a reautenticação por senha pode ser exigida para uma aprovação sensível; preços previamente autorizados são regras pré-aprovadas, não uma autorização informal.

### 6.2 Registro da autorização

Uma venda com preço negociado deverá registrar:

- preço de referência vigente;
- preço efetivamente acordado;
- quantidade e total;
- funcionário que registrou/executou a venda;
- administrador que autorizou, ou identificador da regra previamente autorizada;
- método de autorização;
- data e hora;
- justificativa ou observação, quando aplicável.

A autorização não deverá ser presumida apenas porque o funcionário digitou um valor.

### 6.3 Estados de uma venda

Estados propostos:

- **Pendente:** aguardando aprovação;
- **Autorizada:** preço aprovado, mas venda ainda não concluída;
- **Concluída:** operação efetivada;
- **Recusada:** autorização negada;
- **Cancelada:** operação cancelada com motivo e trilha de auditoria.

Uma venda pendente ou apenas autorizada não deverá ser contabilizada como venda concluída. Caso o negócio necessite reservar estoque antes da conclusão, a reserva deverá ser representada separadamente da saída efetiva.

## 7. Estoque centralizado

As compras aumentam o estoque e as vendas concluídas reduzem o estoque.

Exemplo:
- compra de 100 kg: entrada de 100 kg;
- compra de 150 kg: entrada de 150 kg;
- venda concluída de 50 kg: saída de 50 kg;
- saldo: 200 kg.

O sistema deverá impedir vendas que excedam o saldo disponível, salvo se uma regra futura de estoque negativo for explicitamente aprovada.

Toda movimentação deverá manter vínculo com a operação que a originou. O saldo deverá poder ser reconstruído a partir do histórico de entradas, saídas, ajustes e cancelamentos.

A venda consolidada de lotes pelo administrador também deverá registrar os produtos, quantidades, preços, comprador, data e valores da operação.

## 8. Auditoria e relatórios

### 8.1 Auditoria individual

Por funcionário e período, apresentar:

- quantidade e valor de compras registradas;
- quantidade e valor de vendas registradas;
- número de operações;
- produtos movimentados;
- datas e horários;
- operações pendentes, concluídas, recusadas ou canceladas, identificadas separadamente.

### 8.2 Visão administrativa

Exclusiva do administrador:

- entradas e saídas de estoque;
- custos de aquisição;
- receitas de vendas;
- resultados brutos;
- margens;
- vendas consolidadas;
- despesas adicionais, quando cadastradas;
- relatórios por funcionário, produto, mês e ano.

O resultado bruto de vendas menos custo dos materiais não deve ser rotulado como lucro líquido se despesas operacionais não estiverem incluídas.

### 8.3 Filtros

- dia;
- mês;
- ano;
- funcionário;
- produto;
- tipo de operação;
- situação da operação.

## 9. Trilha de auditoria

Alterações administrativas relevantes deverão registrar:

- autor da alteração;
- data e hora;
- entidade e operação afetadas;
- campo alterado;
- valor anterior;
- valor novo;
- motivo;
- referência à operação original.

Operações concluídas não deverão ser apagadas silenciosamente. Correções e cancelamentos deverão gerar eventos auditáveis, preservando os dados originais.

## 10. Persistência, exportação e limites

O protótipo utilizará armazenamento local no navegador. A escolha inicial sugerida é IndexedDB, por oferecer estrutura mais adequada a registros relacionados do que LocalStorage.

Deverão ser previstos:

- exportação de backup;
- importação/restauração com validação;
- exportação de relatórios;
- aviso de que os dados pertencem ao navegador/dispositivo;
- testes de persistência após fechar e reabrir o navegador.

Armazenamento local não sincroniza automaticamente diferentes dispositivos e não substitui um servidor central. O compartilhamento entre computadores e a proteção forte de dados exigirão uma etapa futura com backend.

## 11. Tecnologias sugeridas

- React;
- TypeScript;
- Vite;
- Tailwind CSS;
- IndexedDB;
- biblioteca de gráficos, se necessária;
- geração de PDF/ impressão;
- documentação Markdown.

A escolha final das bibliotecas deverá ser confirmada durante a implementação.

## 12. Etapas de desenvolvimento

1. Fundação do projeto, estrutura e identidade visual responsiva.
2. Modelo de dados, persistência local e permissões.
3. Cadastro de funcionários e produtos.
4. Compras, validações e romaneios.
5. Vendas, autorização de preços e estoque.
6. Auditoria individual e administrativa.
7. Dashboard, relatórios e filtros.
8. Backup, restauração, testes e revisão de segurança.

## 13. Decisões confirmadas pelo usuário

- [x] Protótipo web responsivo.
- [x] Armazenamento local.
- [x] Funcionários e administrador podem registrar compras.
- [x] Funcionários e administrador podem registrar vendas.
- [x] Modelo híbrido de operação.
- [x] Administrador controla preços de referência.
- [x] Administrador controla bloqueio de produtos.
- [x] Administrador é o único perfil com acesso aos resultados comerciais estratégicos.
- [x] Estoque centralizado.
- [x] Romaneio gerado no momento da compra.
- [x] Auditoria financeira individual e consolidada.
- [x] Preços negociados exigem autorização administrativa.
- [x] Autorização pode ocorrer por senha, acesso à conta administrativa ou preço previamente autorizado.

## 14. Questões ainda pendentes

Estas questões não devem ser tratadas como decisões confirmadas até validação do usuário:

1. **Preço previamente autorizado:** será um preço exato, uma faixa de preço ou uma tabela por produto, funcionário, período e/ou quantidade?
2. **Aprovação presencial:** o administrador e o funcionário usarão o mesmo dispositivo no momento da autorização ou dispositivos diferentes?
3. **Vendas de funcionários:** o funcionário registra o valor recebido e a venda é concluída imediatamente após autorização, ou o administrador confirma a conclusão?
4. **Estoque:** será necessário controlar lotes e custos por lote (PEPS/FIFO), ou um saldo agregado por produto será suficiente no protótipo?
5. **Unidades e precisão:** quais unidades serão usadas e quantas casas decimais as quantidades poderão ter?
6. **Fornecedor no romaneio:** nome e documento serão obrigatórios ou opcionais?
7. **Ajustes de estoque:** quem poderá registrar perdas, avarias, diferenças de pesagem e inventários?

## 15. Critério de conclusão

Uma funcionalidade só poderá ser marcada como concluída quando estiver implementada, testada no fluxo correspondente e documentada. Requisitos ainda não implementados deverão permanecer identificados como pendentes.

---
**Fim da especificação v0.1.**


## Regra de segregação de estoques — versão 1.0.1

1. Cada compra deve possuir um funcionário responsável (`employeeId`).
2. O estoque individual é calculado pelas compras concluídas do funcionário, menos suas vendas concluídas, mais os ajustes vinculados ao mesmo funcionário.
3. Uma venda registrada por funcionário só pode debitar o estoque vinculado à própria conta.
4. Um funcionário só pode consultar o próprio estoque, suas compras, suas vendas, seus romaneios e seu histórico operacional.
5. Não apresentar a funcionários estoques alheios em listas, indicadores, relatórios, pesquisas ou exportações.
6. Somente o administrador pode consultar os estoques individuais de todos os funcionários e executar ajustes, sempre identificando o funcionário afetado.
7. O administrador pode registrar compras e vendas em nome de um funcionário, selecionando explicitamente o responsável.
8. O controle no navegador é uma barreira lógica de protótipo, não uma fronteira de segurança. Em produção, a autorização deve ser validada no servidor, com autenticação real, políticas por linha (RLS) e trilha de auditoria confiável.

## Responsividade — versão 1.0.1

Foram adicionadas regras para limitar larguras ao viewport, permitir rolagem horizontal localizada em tabelas, reorganizar grids e formulários em telas estreitas e adaptar navegação, cabeçalho, cartões e modais. A validação visual em dispositivos reais permanece pendente.
