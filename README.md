# Portfólio — Rogério José dos Santos Silva

**Desenvolvedor Full Stack** · back-end Java e Spring Boot · integrações com ERP · React e React Native

O código dos meus trabalhos fica em repositórios privados: da empresa, de clientes e da instituição
de ensino. Aqui estão os estudos de caso, com o problema, o que eu construí, as decisões técnicas e
as telas (com dados fictícios).

## Projetos

### [UniCurrículo](unicurriculo/) — meu TCC, em produção no UNIPAM
Gestão e validação de currículos Lattes: importação da API do CNPq, comprovantes com integridade
verificada por SHA-256, fila de validação e pontuação. Mais de 1.900 testes automatizados.
`.NET 8` `React 19` `SQL Server` `RabbitMQ`

[![UniCurrículo](unicurriculo/imagens/01-meu-curriculo.png)](unicurriculo/)

### [Agenda + Notas](agenda-notas/) — em uso real num salão de beleza
PWA que liga fichas de clientes, agenda e as listas do negócio (caixa do mês, aluguel, mercado).
Nota com foto em até 4 toques e R$ 0 de infraestrutura.
`React` `TypeScript` `Supabase` `PWA`

[![Agenda + Notas](agenda-notas/imagens/01-listas-ficha-agenda.png)](agenda-notas/)

## No trabalho (B2List, SaaS de vendas B2B)

Sem código nem telas, por serem de clientes da empresa:

- Levei a atualização de preço e estoque entre o ERP de uma indústria multinacional e o app de vendas
  de **3 vezes ao dia para a cada 5 minutos**.
- Acabei com o estouro de memória de uma sincronização de preços: de **16,7 milhões para 1,1 milhão**
  de documentos, remodelando o dado e enviando em streaming.
- Implementei, em Java com Spring Boot, o **controle de acesso por perfil** em 5 microsserviços e no
  gateway (Spring Security e Keycloak).
- Padronizei o tratamento de erros em 6 repositórios: **201 códigos** catalogados, e a suíte do
  serviço de autenticação foi de 365 para 614 testes.
- Isolei a recarga de listas numa fila própria do RabbitMQ: a lista de Black Friday, que travava atrás
  de 218 mil mensagens, passou a ficar pronta em menos de 8 minutos.

## Freelance

**UniResidência** — sistema do curso de Medicina do UNIPAM, vendido à instituição e em produção.
Projeto em dupla: fiz o painel web (React e TypeScript), a API (.NET 7) e o banco (SQL Server), com
check-in por geolocalização, notificações push e relatórios em Excel.

## Contato

[LinkedIn](https://www.linkedin.com/in/rogeriojss) · rogerio.jose.dos.santos.silva1@gmail.com
