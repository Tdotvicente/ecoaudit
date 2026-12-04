# EcoAudit — Diário técnico e auditoria de construção

**Versão:** 1.0.1  
**Data:** 27/11/2026  
**Status:** Protótipo 1.0.1 alterado; validação em navegador real pendente

## Objetivo
Registrar decisões, implementação, testes, limitações e pendências do EcoAudit. O arquivo Alpha original fornecido pelo usuário é uma metodologia de avaliação crítica (ALPHA.md); este diário é específico do desenvolvimento do produto.

## Decisões confirmadas
- Aplicação web responsiva.
- Armazenamento local no navegador.
- Modelo híbrido: funcionários e administrador registram compras e vendas.
- Administrador controla preços de referência, produtos e visão financeira estratégica.
- Produtos bloqueados não devem ser apagados fisicamente.
- Compra concluída gera romaneio.
- Estoque é segregado por funcionário; somente administrador consulta todos os estoques.
- Preço de venda diferente do preço de referência exige autorização administrativa ou preço previamente autorizado.
- Três meios de autorização: senha administrativa, conta administrativa e preço previamente autorizado.
- Auditoria individual e administrativa, com filtros por período.

## Implementado no protótipo 1.0.1
- [x] Interface responsiva inicial.
- [x] Acesso demonstrativo de administrador e funcionário.
- [x] Persistência em IndexedDB.
- [x] Cadastro e edição básica de funcionários (administrador).
- [x] Cadastro, edição e bloqueio de produtos (administrador).
- [x] Registro de compras e geração de romaneio para impressão.
- [x] Registro de vendas com verificação de estoque.
- [x] Venda com preço padrão.
- [x] Venda com preço divergente enviada para aprovação administrativa.
- [x] Aprovação com reautenticação por senha ou sessão administrativa.
- [x] Cadastro de preços previamente autorizados por produto e valor exato.
- [x] Estoque individual por funcionário, calculado a partir de compras, vendas e ajustes atribuídos.
- [x] Consulta administrativa de todos os estoques, discriminados por funcionário.
- [x] Ajuste de estoque administrativo com seleção obrigatória do funcionário.
- [x] Bloqueio lógico de consulta de estoques, operações e romaneios de outros funcionários.
- [x] Venda valida o saldo do funcionário responsável, inclusive agregando linhas repetidas do mesmo produto.
- [x] Backup completo restrito ao administrador.
- [x] Ajustes de layout responsivo para telas estreitas.
- [x] Extrato de operações e trilha administrativa básica.
- [x] Exportação e importação de backup JSON.

## Limitações conhecidas
- Este é um protótipo local, não um sistema de produção.
- Credenciais são demonstrativas e ficam no armazenamento local; não há segurança de servidor.
- O protótipo não sincroniza dados entre dispositivos ou usuários simultâneos.
- Preços previamente autorizados são valores exatos por produto; não há faixa, validade ou limite por funcionário.
- Estoque é agregado por produto, sem rastreamento por lote/PEPS.
- Não há conciliação de caixa, pagamentos, despesas operacionais ou lucro líquido.
- A quantidade é armazenada em milésimos de unidade; precisão deverá ser validada conforme materiais e balanças.
- Ajustes/cancelamentos e trilha de auditoria precisam de testes e refinamento.
- O romaneio é impresso pelo navegador; geração PDF depende da opção de impressão do navegador.
- A senha do administrador pode ser alterada nas configurações, mas não é protegida criptograficamente neste protótipo.

## Testes realizados
- [x] `node --check app.js` sem erros de sintaxe após as alterações.
- [x] Revisão estática dos filtros de acesso e das validações de estoque por funcionário.
- [ ] Inicialização do banco IndexedDB.
- [ ] Login de administrador e funcionário.
- [ ] Persistência após recarregar a página.
- [ ] Compra gera romaneio e aumenta estoque.
- [ ] Venda reduz estoque após conclusão.
- [ ] Venda sem saldo é bloqueada.
- [ ] Preço divergente de funcionário fica pendente.
- [ ] Administrador aprova venda pendente.
- [ ] Preço pré-autorizado permite concluir venda.
- [x] Funcionário não recebe relatórios consolidados nem dados de outros funcionários na interface.
- [ ] Teste manual em navegador confirma isolamento entre duas contas.
- [ ] Backup exporta e restaura dados.

## Próximas prioridades
1. Executar testes manuais em navegador e corrigir falhas.
2. Melhorar o fluxo de autorização para que funcionário possa solicitar aprovação enquanto o administrador entra na sessão.
3. Garantir que vendas do administrador com preços divergentes também tenham trilha de autorização explícita.
4. Adicionar edição/cancelamento auditável de operações, sem apagar histórico.
5. Melhorar relatórios com filtro mensal/anual e exportação CSV.
6. Revisar privacidade dos dados e os limites do armazenamento local.
7. Definir se compras/vendas podem conter mais de um funcionário e como atribuir responsabilidade.
8. Definir regras de precisão por unidade e estoque por lote.

## Critério de integridade
Uma funcionalidade só será marcada como concluída após teste correspondente. Itens não testados permanecem como pendentes, mesmo que o código esteja presente.

## Alterações 1.0.1 — 28/11/2026
- Implementado cálculo de saldo por `employeeId`: entradas, saídas e ajustes são segregados por responsável.
- Funcionário não recebe saldo, histórico, romaneio ou exportação global de outros funcionários.
- Administrador visualiza tabela de saldos por funcionário/produto e pode ajustar um estoque específico.
- Vendas, inclusive as pendentes que passam por aprovação, verificam o saldo do funcionário responsável; a aprovação repete a validação.
- Validação de estoque em vendas agrega quantidades quando o mesmo produto aparece em várias linhas.
- Lista de login passa a incluir todos os funcionários ativos cadastrados.
- CSS recebeu ajustes para telas móveis: grids fluidos, prevenção de overflow lateral, tabelas com rolagem localizada, cabeçalho e navegação adaptáveis.
- Backup global passou a exigir perfil administrador.

### Limitações e riscos ainda existentes
- A segregação é lógica no código cliente. Uma pessoa com conhecimento técnico e acesso ao navegador/IndexedDB pode adulterar estado ou JavaScript; não considerar isto segurança de produção.
- Não há backend, autenticação segura, sincronização multiusuário ou RLS nesta versão. Produção exige autorização no servidor e persistência centralizada.
- Não foi possível realizar teste de ponta a ponta em navegador nesta execução. Responsividade precisa de conferência visual em larguras reais (360, 390, 412 e 430 px).
- Dados antigos de compras/vendas continuam vinculados ao funcionário indicado originalmente; ajustes antigos sem `employeeId` permanecem visíveis apenas no total administrativo, não são atribuídos automaticamente a funcionários.
