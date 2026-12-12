# Agenda + Notas — o organizador de um salão de beleza

App instalável (PWA) de notas organizadas em listas e ligadas a uma agenda. Feito para uma
profissional de beleza e **em uso real no dia a dia dela desde setembro de 2026**.

![Listas, ficha da cliente e agenda do dia](imagens/01-listas-ficha-agenda.png)

> As telas usam dados fictícios. O app de produção tem dados reais de clientes, por isso o código
> e o endereço ficam privados.

## O problema

Agenda e bloco de notas separados já existem aos montes. O que ela precisava era **chegar na
informação certa no momento do atendimento**: abrir o horário das 15h e ver a ficha e a fórmula da
cliente. Esse trajeto é o produto.

O princípio que mandou em todo o resto foi **poucos toques**: o app abre na tela de nova nota, e a
meta verificável era registrar uma nota com foto em até 4 toques. Funcionalidade que não passava
nesse teste era repensada.

## O que ele faz

- **Ficha da cliente** com fotos e o histórico de atendimentos; a partir do horário na agenda, a ficha
  abre direto.
- **Listas para o resto do negócio**, criadas por ela com o uso: caixa do mês, comprovantes do
  aluguel, mercado e tarefas. Uma lista pode **esperar um tipo de anexo**, e o app aponta o que falta
  (no aluguel, os meses sem comprovante).
- **Busca que ignora acento e funciona sem sinal**, para achar a ficha de uma cliente que já existe
  em vez de criar outra.
- **Eventos no Calendário nativo do iPhone** por um feed ICS, com link de volta para a ficha.

## Decisões técnicas

| Decisão | Por quê |
|---|---|
| PWA em vez de app nativo | Publicar na App Store exige licença paga da Apple; o PWA instala no iPhone e roda em tela cheia. |
| Custo zero: Supabase free + Cloudflare Pages | Restrição do projeto. O banco, a autenticação e o armazenamento vêm do Supabase; o deploy sai de cada push. |
| Segurança por RLS no Postgres | A chave pública vai no app; quem protege os dados são as políticas de linha, testadas de fora depois de cada deploy. |
| Fotos comprimidas no celular antes do envio | O limite que aperta primeiro é 1 GB de armazenamento. Com média de 233 KB por foto, o espaço dura anos. |
| Feed ICS em vez da API do Google Calendar | A API exige cartão e verificação OAuth; o feed coloca os eventos no widget nativo do iPhone sem nada disso. |
| Lixeira de 30 dias para fotos | Foto de cliente não se refaz: apagar um anexo não pode ser definitivo. |

## Números

- **12 especificações** implementadas, com roteiros de teste feitos no celular dela.
- Nota com foto em **até 4 toques**; cliente nova já com horário marcado, também em 4.
- **R$ 0** de infraestrutura.

## Stack

React 19 · TypeScript · Vite · TanStack · Supabase (Postgres com RLS, Auth, Storage e Edge Functions) · Cloudflare Pages

## Telas

![Nova nota, caixa do mês e aluguel com pendências](imagens/02-nota-caixa-aluguel.png)
