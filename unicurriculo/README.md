# UniCurrículo — gestão e validação de currículos Lattes

Sistema web para os docentes manterem o currículo Lattes atualizado e comprovado, e para a comissão
validar cada produção. Desenvolvido por mim como TCC de Sistemas de Informação e **hoje em produção
no UNIPAM**.

![Meu currículo — visão do docente](imagens/01-meu-curriculo.png)

> As telas usam dados simulados. O código é privado: depende de pacotes internos da instituição.

## O problema

A produção acadêmica dos docentes (artigos, bancas, orientações) conta pontos na carreira, mas
precisa ser comprovada e validada. A importação automática dos currículos a partir do CNPq estava
interrompida havia anos, e a validação feita no sistema antigo não chegava à pontuação.

## O que eu construí

- **Importação do Lattes** direto da API do CNPq (SOAP) ou por arquivo (ZIP/XML). Importar de novo
  **nunca duplica nem apaga** o que o docente já comprovou.
- **Comprovantes com integridade verificada:** o tipo do arquivo é detectado pelo conteúdo, não pela
  extensão, e o hash **SHA-256** é conferido no envio e a cada abertura.
- **Fila de validação da comissão** com justificativa obrigatória para rejeitar, controle de
  concorrência entre avaliadores e opção de desfazer, com atalhos de teclado.
- **Pontuação na mesma transação da aprovação:** a pontuação nunca fica diferente do que foi validado.
- **Acessibilidade WCAG 2.1 AA** (auditoria com axe-core sem violações) e internacionalização.

## Decisões técnicas

| Decisão | Por quê |
|---|---|
| Clean Architecture no back-end (.NET 8) | Seguir o padrão da instituição e isolar a regra de negócio da integração com o CNPq e do armazenamento. |
| Front desenvolvido contra uma simulação da API (MSW) | O front andou antes da API ficar pronta; cada rota passou para a API real por configuração, uma de cada vez. |
| Arquivos no serviço central de armazenamento, via RabbitMQ (MassTransit) | Usar a infraestrutura que a instituição já mantém em vez de criar outro lugar para guardar arquivos. |
| Especificação antes do código (19 specs, 191 tasks) | Cada funcionalidade com objetivo, critérios de aceite e evidência de teste. |

## Números

- **Mais de 1.900 testes automatizados:** 1.285 na API e 650 no front.
- **P95 das operações entre 43 e 271 ms.**
- Testado com um currículo de 415 produções.
- Apresentado no **XXI COMINE** (Congresso Mineiro de Inovação e Empreendedorismo), em 2026.

## Stack

**Back-end:** .NET 8 · C# · Clean Architecture · Entity Framework Core · SQL Server · RabbitMQ (MassTransit) · MSTest · Testcontainers
**Front-end:** React 19 · TypeScript · Vite · TanStack Router e Query · React Hook Form + Zod · Vitest · MSW

## Telas

| | |
|---|---|
| ![Comprovante com integridade verificada](imagens/02-producao-com-comprovante.png) | ![Fila de validação da comissão](imagens/03-fila-de-validacao.png) |
| Comprovante com integridade verificada | Fila de validação da comissão |
| ![Minha pontuação](imagens/04-minha-pontuacao.png) | ![Versão para celular](imagens/05-celular.png) |
| Minha pontuação | Versão para celular |
