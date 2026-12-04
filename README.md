# EcoAudit — Protótipo 1.0.1

## Como executar
1. Extraia o ZIP.
2. Abra a pasta em um terminal.
3. Inicie um servidor local estático, por exemplo:

```bash
python -m http.server 8000
```

4. Abra `http://localhost:8000` no navegador.

> O IndexedDB funciona em contextos seguros; `localhost` é recomendado. Abrir `index.html` diretamente por `file://` pode não funcionar de forma consistente.

## Acessos demonstrativos
- Administrador: `admin123`
- Funcionário João: `1234`

## Arquivos
- `index.html`: estrutura da aplicação.
- `styles.css`: identidade visual e responsividade.
- `app.js`: regras de negócio e persistência IndexedDB.
- `alpha.md`: diário técnico de implementação.
- `ESPECIFICACAO.md`: requisitos e decisões do projeto.

## Importante
Este é um protótipo experimental. Não utilize dados reais, documentos pessoais ou senhas reais. A autenticação e as permissões são locais e demonstrativas; não oferecem segurança de produção nem proteção contra adulteração pelo próprio navegador. Dados ficam no navegador/dispositivo e precisam de backup. Não há sincronização multiusuário.

## Estoque individual (1.0.1)
- Cada compra é atribuída a um funcionário e compõe o estoque individual dele.
- Cada venda reduz somente o estoque do funcionário responsável.
- Funcionários visualizam somente seu próprio saldo e suas próprias operações.
- Somente o administrador visualiza os estoques de todos os funcionários e pode fazer ajustes em qualquer um deles.
- Ajustes administrativos precisam indicar o funcionário cujo estoque será alterado.

## Backup
A exportação e importação do backup completo são exclusivas do administrador. A restauração substitui os dados locais atuais.
