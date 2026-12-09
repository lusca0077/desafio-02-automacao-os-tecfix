# Desafio 02 · Automação de ordens de serviço (Tecfix)

Projeto da **Trilha de Automação com IA** (Programa Trilhas 3), desenvolvido em dupla.

🎥 Vídeo de demonstração: https://youtu.be/SyntOmbvxUw

## Problema
A Tecfix, assistência técnica de celulares e notebooks, recebe pedidos por WhatsApp, Instagram e balcão. Os dados chegavam incompletos, as ordens de serviço eram anotadas à mão, os aparelhos eram distribuídos "de cabeça" e os clientes ligavam toda hora para saber do andamento.

## Solução
Um formulário online padroniza a entrada do pedido. Dois cenários no Make, ligados por HTTP e webhook, registram a OS, escolhem o técnico pela especialidade e avisam o cliente por e-mail.

```
Google Forms → Cenário 1 (registra a OS) → Webhook → Cenário 2 (atribui técnico) → E-mail ao cliente
```

## Como funciona
1. **Formulário (Google Forms):** campos obrigatórios com dados do cliente, aparelho, defeito, urgência e forma de entrega.
2. **Cenário 1:** gera o número da OS, define a prioridade (urgente vira alta), grava na planilha e chama o webhook.
3. **Cenário 2:** recebe os dados pelo webhook, escolhe o técnico da especialidade certa e atualiza a planilha de ordens de serviço.
4. **E-mail:** o cliente recebe a confirmação com o técnico responsável, a prioridade e o prazo estimado.

## Resultados dos testes
- Testes com um celular (entrega no balcão) e uma TV (busca), com números de OS diferentes e técnicos diferentes conforme a especialidade.
- Planilhas de ordem de serviço e de técnicos atualizadas e e-mails de confirmação recebidos.
- Indicadores a acompanhar: ligações por dia, tempo de atribuição e OS atribuídas ao técnico errado.

## Ferramentas
Make · Google Forms · Google Sheets · Webhook (HTTP) · E-mail
