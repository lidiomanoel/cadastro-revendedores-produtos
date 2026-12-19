# Cadastro de revendedores (produto)

**Ver online:** https://lidiomanoel.github.io/cadastro-revendedores-produtos/

Protótipo de **cadastro de revendedores de produtos com aprovação manual**, feito pela LIDMAY TECH para a reunião de entendimento do negócio. O produto do cliente ainda não foi definido, então os campos são genéricos.

Versão irmã: [cadastro-revendedores-servicos](https://github.com/lidiomanoel/cadastro-revendedores-servicos).

## Telas

O protótipo começa numa **tela de entrada com login simulado** (sem senha), em que você escolhe o perfil:

| Perfil | Telas | O que faz |
|---|---|---|
| **Revendedor (visitante)** | Cadastro | Formulário em 5 passos: empresa, contato, atuação comercial, documentos e revisão. Ao enviar, entra logado como esse revendedor. |
| **Revendedor** | Meu cadastro | Status da aprovação, motivo da pendência ou da reprovação, reenvio de documentos e dados enviados. |
| | Catálogo | **Bloqueado até a aprovação.** Depois de aprovado: catálogo do fornecedor com preço de revendedor, preço sugerido e margem, carrinho, pedido mínimo e forma de pagamento. |
| | Meus pedidos | Pedidos feitos, total comprado e o andamento de cada pedido até a entrega. |
| **Aprovador** | Solicitações | Lista com filtros, checklist de análise, documentos, histórico e as ações de aprovar, pedir ajuste e reprovar. |
| | Pedidos | Pedidos de todos os revendedores. Avança o status (confirmar, separar, enviar, entregar) ou cancela com motivo. |

Use o botão **Trocar perfil**, no topo, para alternar entre revendedor e aprovador durante a demonstração.

### Roteiro de demonstração
1. Entre como **revendedor** → **Fazer novo cadastro** → **Preencher com exemplo** → envie.
2. Veja o status *Aguardando análise* e o catálogo bloqueado.
3. **Trocar perfil** → **Aprovador** → abra a solicitação → *Iniciar análise* → *Aprovar*.
4. **Trocar perfil** → entre com a conta recém-aprovada → o catálogo está liberado. Monte um pedido e finalize.
5. **Trocar perfil** → **Aprovador** → **Pedidos** → avance o pedido até *Entregue*.

### Fluxos de status
- Cadastro: `Aguardando análise` → `Em análise` → `Aprovado` ou `Reprovado` (com `Pendência` possível durante a análise).
- Pedido: `Recebido` → `Confirmado` → `Em separação` → `Enviado` → `Entregue` (ou `Cancelado`).

## Como abrir

Abra o `index.html` no navegador. Não precisa de servidor nem de instalação.

- Os dados são **de exemplo** e ficam salvos só no navegador (`localStorage`). O botão **Restaurar dados de exemplo**, nas telas do aprovador, volta tudo ao estado inicial.
- O botão **Preencher com exemplo** no primeiro passo agiliza a demonstração.
- Login, pagamentos, e-mails e notificações são **simulados**: aparecem no histórico, mas nada é cobrado nem enviado.

## Estrutura

Tudo fica num único `index.html` (HTML, CSS e JS puros). O que muda entre a versão de produto e a de serviço está no bloco `CONFIG` no topo do script: campos específicos, documentos, checklist, textos e dados de exemplo.

Identidade visual: LIDMAY TECH (Azul profundo `#0B1026`, Azul elétrico `#0EA5FF`, Roxo Tech `#8B5CF6`, Montserrat).

## O que é específico de produto

- **Atuação comercial:** canais de venda (loja física, e-commerce, marketplaces...), segmento, estados de atuação, volume de compra estimado, faturamento, estoque próprio, forma de entrega e marcas que já revende.
- **Documentos:** contrato social/CCMEI, cartão CNPJ, comprovante de endereço e inscrição estadual.
- **Checklist de análise:** CNPJ ativo, IE válida, documentos legíveis, conflito de região e volume compatível.

## Roteiro de perguntas para a reunião

### Negócio
- O que exatamente é revendido? Existe catálogo, tabela de preços, margem ou comissão definida?
- Quem pode ser revendedor: só CNPJ, ou também pessoa física / MEI?
- Existe exclusividade de região? Um revendedor bloqueia outros na mesma área?
- Há níveis de revendedor (ex.: bronze, prata, ouro) ou requisitos mínimos (volume, faturamento)?

### Aprovação
- Quem aprova? Uma pessoa, uma equipe, mais de um nível?
- Quais critérios usam hoje para aprovar ou reprovar? O checklist do protótipo bate com a realidade?
- Qual o prazo de resposta prometido ao revendedor?
- Reprovado pode tentar de novo? Depois de quanto tempo?
- Precisa consultar CNPJ na Receita / Serasa automaticamente?

### Depois da aprovação
- O que o revendedor recebe: acesso a um portal, catálogo, contrato para assinar?
- Precisa de contrato com assinatura digital?
- Integra com algum sistema (ERP, CRM, e-commerce, planilha)?

### Comunicação e dados
- Notificações por e-mail, WhatsApp ou ambos?
- Quais documentos são realmente obrigatórios?
- Quem acessa o painel? Precisa de login com perfis diferentes?
- Volume esperado de cadastros por mês?

### Específico de produto
- Existe pedido mínimo ou compra inicial obrigatória?
- Quem cuida da logística: o fabricante entrega ou o revendedor retira?
- Revendedor pode vender online (marketplace)? Há política de preço mínimo?
- Precisa de inscrição estadual (venda com ICMS)?
- Qual é o pedido mínimo? Há tabela de preço por nível de revendedor ou por volume?
- Formas e prazos de pagamento: boleto faturado precisa de análise de crédito?
- Frete: quem paga, como calcula e se há frete grátis acima de um valor.
- O estoque vem de um sistema (ERP)? O pedido precisa entrar automaticamente nele?
