# Dashboard de Vendas Porsche

Dashboard interativa em HTML (arquivo único) que analisa 100 vendas da Porsche, com filtros cruzados, indicadores de topo e gráficos.

**Dashboard publicada:** [(https://milenakozima.github.io/dashboard-de-vendas-porsche/)]

![Print da dashboard](print-dashboard.png)

*Exemplo de filtro aplicado:* Pagamento = Financiamento (ver `print-filtro.png`). Os indicadores e os quatro gráficos se recalculam juntos.

## Perguntas de negócio

1. **Qual forma de pagamento teve mais compras concretizadas?** Mostra onde o caixa e a operação de pagamento se concentram.
2. **Quantas compras finalizadas ainda não tiveram o carro entregue?** Mede o volume de entregas pendentes e a carga da logística.
3. **O lucro acompanha o número de vendas?** Verifica se vender mais significa faturar mais ou se o mix de modelos (ticket médio) muda o resultado.

Escolhi essas perguntas porque cada uma leva a uma decisão (pagamento, logística e mix de vendas) e cada uma tem um gráfico ou indicador próprio.

## Regras de negócio adotadas

- **Compra concretizada:** venda não cancelada que já foi entregue ou está em logística (em trânsito, enviada, aguardando entrega ou retirada). Há uma opção na dashboard para incluir também as pendentes e em análise.
- **Lucro:** a base não tem custo nem margem, então usei a **receita** das vendas concretizadas como aproximação.
- **Correlação:** o painel calcula o coeficiente de Pearson entre vendas e receita por período (trimestral ou mensal).

## Tratamento da base

- Mantive só as colunas **sanitizadas**; preço e ano convertidos em número, sem fórmulas.
- Datas `INVALID` e datas inexistentes (ex.: 30/02/2024) viram "sem data": 24 registros, que ficam fora do gráfico de tendência, mas entram nos demais.
- Status do inglês traduzidos e agrupados em: Entregue, Em logística, Pendente, Em análise e Cancelado.
- Formas de pagamento traduzidas para o português.
- **Dados sensíveis removidos antes de embutir no HTML:** nome do cliente e nome do vendedor não vão no arquivo. Ficam apenas data (mês), modelo, ano, preço, pagamento, cidade, estado e status.
- Datas de 2027 foram mantidas como estão na base.

## Ferramentas e prompt

Usei **Claude** (a conversa gera o HTML direto no canvas/artefato). Não usei ChatGPT Canvas nem agente com skill.

**Prompt inicial:**
> Considerando essa base de dados, crie uma dashboard em HTML no canvas, com informações visuais e intuitivas (gráficos e indicadores), interativa, com filtros para cruzar os dados. Deve responder: qual forma de pagamento teve mais compras concretizadas; quantas compras finalizadas o carro ainda não foi entregue; se o valor do lucro acompanha o número de vendas. Visual baseado em porsche.com/brazil, elegante e agradável.

**O que mudou até a versão final:**
- Defini "compra concretizada" e "lucro" explicitamente, porque a base não os traz prontos.
- Acrescentei a opção de contar pendentes como concretizadas.
- Incluí os filtros de **cidade** e **modelo completo**, exigidos pelo desafio.
- Removi dados pessoais da base embutida.
- Gráfico de tendência com alternância trimestral/mensal.

## Arquivos

- `index.html`: a dashboard (base embutida).
- `README.md`: este documento.
- `print-dashboard.png` e `print-filtro.png`: evidências de funcionamento.

## Como publicar

Settings → Pages → Deploy from a branch → `main` / `(root)`.
