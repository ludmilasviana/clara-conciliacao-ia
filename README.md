# Clara Conta — Conciliação automática com IA (protótipo)

Protótipo conceitual e clicável, construído como parte da candidatura de Ludmila Viana
à vaga de **Product Director, Clara Conta**. Não é um produto da Clara: empresa, clientes,
fornecedores e valores são fictícios, criados apenas para demonstrar o conceito.

## O conceito

A conta corporativa ganha quando Pix, contas a receber (receivables) e contas a pagar
(payables) deixam de ser produtos separados e viram um fluxo único de caixa:

1. **Pix recebido** — o cliente paga uma cobrança.
2. **IA concilia** — a IA casa o recebimento com a cobrança em aberto certa, cruzando valor,
   pagador, histórico e vencimento, e mostra o nível de confiança e os motivos do casamento
   (explicabilidade, não caixa-preta).
3. **Caixa atualizado** — saldo atual e **saldo projetado** (7 dias) se recalculam na hora,
   considerando recebíveis e contas a pagar restantes.
4. **Pagamentos sugeridos** — com o caixa projetado, a IA recomenda quais fornecedores pagar
   hoje e quais podem esperar, sempre preservando uma reserva mínima. A pessoa aprova com
   um toque: a IA sugere, o humano decide.

## Como abrir

É um único arquivo HTML, sem dependências externas, sem build e sem servidor:

- Abra `index.html` em qualquer navegador (clique duplo no arquivo), ou
- sirva a pasta com qualquer servidor estático, ex.: `python3 -m http.server` e acesse
  `http://localhost:8000`.

Funciona offline e em tela de celular (layout responsivo).

## Como demonstrar (roteiro de 1 minuto)

1. Mostre o caixa inicial: saldo atual de R$ 18.400 e projetado de R$ 9.150, com quatro
   cobranças em aberto e fornecedores aguardando.
2. Clique em **“Simular Pix recebido”**: chega um Pix de R$ 12.750 do “Mercado Bom Preço”.
3. A IA concilia com 97% de confiança e lista os motivos; a cobrança muda para “Conciliado ✓”.
4. Saldo e projeção se atualizam em tempo real.
5. A IA sugere pagar dois fornecedores hoje (R$ 11.750) e aguardar os demais, explicando o
   porquê de cada um. Desmarque/marcar itens recalcula o resumo na hora.
6. Clique em **“Aprovar pagamentos sugeridos”** para fechar o ciclo; **“Recomeçar
   demonstração”** volta ao estado inicial.

## O que demonstra sobre a visão de produto

- **Fluxo único de caixa**, não features isoladas: receivables alimentam payables.
- **IA com explicabilidade e confiança**, adequada a um produto financeiro regulado.
- **Saldo projetado** como métrica central de decisão, não só o saldo do momento.
- **Humano no controle**: automação no operacional, aprovação humana no dinheiro que sai.
- **Trade-off explícito**: pagar hoje x preservar reserva, com motivo por fornecedor.

## Limitações (intencionais)

- Dados fixos de exemplo; nenhum Pix, banco ou ERP real é acessado.
- A “IA” é simulada com regras e tempos de espera para fins de narrativa.
- Sem autenticação, persistência ou integração — o objetivo é comunicar o conceito e o
  plano de produto, não simular a arquitetura.
