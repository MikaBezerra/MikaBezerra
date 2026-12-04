# Olá, eu sou o Mikaell

Desenvolvedor back-end desde 2024, com foco em TypeScript e Node.js.

- Faço parte da [**COMEIA**](https://www.linkedin.com/company/comeialabs/posts/), empresa de tecnologia de
  Caruaru (PE) que desenvolve sistemas, aplicativos e soluções com IA.
- Hoje estou alocado na [**Aramis**](https://www.linkedin.com/company/aramis/posts/), onde atuo como
  desenvolvedor de software. A Aramis é uma grife brasileira de moda masculina.

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=ts,nodejs,nestjs,prisma,postgres,nextjs" alt="TypeScript, Node.js, NestJS, Prisma, PostgreSQL e Next.js" />
</p>

## Formação

- Análise e Desenvolvimento de Sistemas, Estácio (2022)
- COMEIA Academy (2023)

## Contato

[LinkedIn](https://www.linkedin.com/in/mikaell-silva-9b048427a/) ·
[mikaellbezerra_2@hotmail.com](mailto:mikaellbezerra_2@hotmail.com)

## Projeto em destaque: Golduck

O **Golduck** é um app de finanças pessoais que criei para organizar as contas de casa: entradas, reserva do
mês, despesas fixas e faturas dos cartões. No fim do mês, ele mostra quanto sobra para cada pessoa.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/golduck-visao-geral.png" alt="Visão geral do Golduck: entrada, despesas, reserva e saldo do mês, com o gráfico do ano" /><br />
      <sub>Visão geral do mês e do ano</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/golduck-resumo.png" alt="Resumo do mês em tabela, com o compartilhado, os gastos individuais e o líquido de cada pessoa" /><br />
      <sub>Resumo: quanto sobra para cada pessoa</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="assets/golduck-celular-faturas.png" width="220" alt="Faturas do mês no celular, uma por cartão, com o botão Atualizar que busca as compras no banco" /><br />
      <sub>Faturas no celular, atualizadas pelo Open Finance</sub>
    </td>
    <td align="center">
      <img src="assets/golduck-celular-email.png" width="220" alt="Prévia no celular do e-mail com o resumo do mês de uma pessoa" /><br />
      <sub>O resumo que cada pessoa recebe por e-mail</sub>
    </td>
  </tr>
</table>

### API ([golduck-back](https://github.com/MikaBezerra/golduck-back))

NestJS sobre Fastify, Prisma e PostgreSQL, com mais de 1.200 testes automatizados.

- **Faturas automáticas pelo Open Finance.** Cada banco é conectado uma vez pelo Meu Pluggy, com a autorização
  do Open Finance Brasil, o sistema regulado pelo Banco Central para compartilhar dados bancários com o
  consentimento do cliente. Todo dia uma rotina agendada busca as compras dos cartões e monta as faturas
  sozinha, inclusive a que ainda está aberta; o botão "Atualizar" faz o mesmo na hora. A fatura também pode ser
  importada em CSV ou PDF.
- **Resumo do mês por e-mail.** Um botão envia a cada pessoa o resumo dela, sem envio duplicado e só depois
  que todas as compras do mês têm dono.
- **Segurança.** Login com JWT de curta duração e refresh token rotativo em cookie httpOnly, senhas com
  Argon2id e limite de tentativas por IP.

### Front ([golduck-front](https://github.com/MikaBezerra/golduck-front))

Angular, PrimeNG e Tailwind CSS, com signals, tema escuro próprio e mais de 400 testes.

- **Telas do dia a dia:** visão geral do mês e do ano com gráficos, resumo por pessoa, despesas, faturas com as
  compras de cada cartão, entradas e os cadastros de cartões, categorias e pessoas.
- **Feito também para o celular:** barra de navegação no pé da tela e diálogos que abrem de baixo para cima,
  sem rolagem lateral a partir de 375px de largura.
- **Integrado à API com tipos:** os tipos das requisições e respostas são gerados do OpenAPI do back. As contas
  ficam todas no back; o front formata e mostra.
- **Sessão sem interrupção:** o access token fica só em memória e é renovado sozinho, pelo refresh token em
  cookie, antes de vencer.
- **Erros que ajudam no suporte:** cada mensagem de erro traz um código, o mesmo id da requisição que fica no
  log do back.

### Entrega

CI no GitHub Actions (formatação, lint, testes com cobertura mínima e build), versões com release-please e dois
ambientes (develop e produção) na Vercel, com o PostgreSQL no Neon.

<sub>As imagens usam dados fictícios. O app está no ar para uso pessoal, com acesso restrito.</sub>
