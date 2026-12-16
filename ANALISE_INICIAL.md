# Análise inicial do projeto de consultoria ERP

**Data** 16 de dezembro de 2026  
**Etapa** Diagnóstico e definição do piloto

## Objetivo

Criar um sistema que transforme relatórios do ERP em decisões sobre preço, demanda, lucratividade, tempo operacional e perdas. Cada análise deve indicar onde agir, quais dados sustentam a decisão e como medir o resultado da ação.

O diagnóstico parte do escopo da consultoria. O ERP, o segmento, os relatórios disponíveis e as regras de negócio ainda precisam ser identificados. O piloto proposto usa vendas e margem como ponto de partida, porque os mesmos dados ajudam a investigar descontos, variações de volume e prioridades de revisão de preço. Se o diagnóstico apontar que as perdas ou os atrasos são mais relevantes e há dados suficientes, a prioridade pode mudar.

## Perguntas que o sistema deve responder

| Frente | Pergunta de negócio | Indicadores iniciais | Decisão apoiada |
| --- | --- | --- | --- |
| Elasticidade | Quanto a quantidade varia quando o preço muda, levando em conta promoções, sazonalidade e disponibilidade? | Elasticidade-preço estimada, faixa de incerteza e quantidade de observações | Escolher produtos e faixas de preço para teste |
| Preço e demanda | Quais produtos venderam mais ou menos, e como preço, descontos e disponibilidade acompanharam a variação? | Preço efetivo, desconto, unidades vendidas, dias com estoque e erro de previsão, quando houver modelo | Revisar preços, planejar promoções e ajustar a reposição |
| Lucratividade | Quais produtos, lojas, canais ou pedidos mais contribuem para o resultado? | Receita líquida, margem de contribuição em reais e percentual e cobertura de custos | Corrigir descontos, rever o mix e investigar margem baixa ou negativa |
| Tempo operacional | Onde pedidos, compras ou expedições passam mais tempo esperando? | Tempo mediano e percentil 90 por etapa, volume pendente e percentual no prazo | Priorizar gargalos e medir o efeito das mudanças de processo |
| Perdas | Onde, por que e a que custo ocorrem perdas de estoque? | Unidades e valor perdido por motivo, produto e local, além da taxa sobre uma base definida | Direcionar ações de inventário, manuseio, validade e reposição |

## Dados a solicitar ao ERP

| Relatório | Campos essenciais | Uso |
| --- | --- | --- |
| Vendas por item | ID do pedido ou documento e da linha, data, situação, SKU, loja ou canal, quantidade, unidade, preço, desconto, impostos, valor da linha e referência da devolução quando disponível | Reconciliação de vendas, preço efetivo, demanda observada e margem |
| Cadastro e custos de produtos | SKU, descrição, categoria, unidade de medida, custo unitário e data de vigência ou custo aplicado na transação | Comparação de itens, cálculo de margem histórica e valorização de perdas |
| Estoque e movimentos | Data, SKU, local, saldo disponível ou fotografia diária, quantidade movimentada, tipo, motivo, custo e documento de origem | Rupturas, ajustes, vencimentos, avarias e transferências |
| Pedidos e eventos operacionais | ID do pedido, etapa, data e hora de cada mudança, local e prazo prometido | Tempo de espera e de execução, gargalos e cumprimento de prazo |
| Promoções e alterações de preço | SKU, loja ou canal, vigência, preço praticado e identificação da campanha | Contexto para variações de volume e estimativas de elasticidade |

Os dados serão fornecidos em arquivos `.csv`. Para iniciar, solicitar amostras anonimizadas dos relatórios de vendas por item e de custos, os nomes e filtros usados na exportação e os totais exibidos pelo ERP para o mesmo período. Depois de conferir os campos e a conciliação, ampliar o histórico. Para estudar sazonalidade, mirar ao menos um ciclo anual se estiver disponível. A viabilidade da elasticidade depende também de haver mudanças de preço e observações suficientes por produto e local.

## Como analisar

### Preço, demanda e elasticidade

- Calcular o preço efetivo a partir do valor praticado após descontos por unidade, com uma regra fiscal consistente. Comparar itens equivalentes por SKU, unidade de medida, local e período.
- Medir unidades vendidas e marcar rupturas. Durante uma ruptura, as vendas observadas podem subestimar a demanda que existiria com estoque disponível. Sem dados de disponibilidade, indicar a limitação no diagnóstico.
- Estimar elasticidade somente para grupos com variação de preço suficiente, considerando promoções, calendário, loja ou canal e estoque. Informar o período analisado, o volume de dados e a incerteza. Tratar a estimativa obtida do histórico como associação e validar ações de preço com um teste controlado quando for viável.
- Priorizar cenários pelo efeito esperado na margem total, incluindo o custo e a incerteza sobre o volume. Se for necessário prever demanda, comparar o modelo com uma referência simples usando um período posterior que ficou fora do ajuste.

### Lucratividade

- Acordar com o financeiro a composição da receita líquida e dos custos e despesas variáveis. Como ponto de partida, usar `margem de contribuição = receita líquida − custo da mercadoria vendida − demais despesas variáveis atribuíveis`. Evitar deduzir novamente descontos, devoluções ou tributos que já estejam refletidos na receita líquida.
- Aplicar o custo da transação ou o custo vigente na data da venda. Vincular devoluções às vendas originais quando houver referência e sinalizar grupos com custo ou despesas variáveis ausentes. Calcular a margem percentual agregada dividindo a margem total pela receita líquida total, quando a base for positiva.

### Tempo operacional

- Mapear os eventos que marcam início, fim e espera em cada etapa. Se houver somente abertura e conclusão, medir o tempo total e registrar a necessidade de eventos intermediários para localizar gargalos.
- Definir se a medição usa horas corridas ou úteis e acompanhar pedidos abertos à parte. Comparar períodos com volumes e tipos de pedido semelhantes antes de atribuir a uma intervenção uma redução de tempo.

### Perdas

- Classificar movimentos por motivo, como vencimento, avaria ou divergência de inventário. Revisar ajustes sem motivo com a operação e tratar transferências, devoluções e estornos conforme seus efeitos no estoque.
- Priorizar motivos e locais pelo valor da perda ao custo. Para acompanhar a evolução, fixar uma base comparável para a taxa, como perda por mil unidades recebidas em uma etapa de recebimento. Acompanhar volume e disponibilidade para verificar o efeito das ações sobre o abastecimento.

## Piloto e critérios de aceite

| Etapa | Entrega | Critério de aceite |
| --- | --- | --- |
| 1. Validar os relatórios | Inventário das fontes, dicionário de campos e primeiro cruzamento entre vendas e custos | Documentar chaves, filtros e regras de cancelamento e devolução. Conciliar quantidade e valor com os totais do ERP para os mesmos filtros e explicar diferenças pela regra acordada. |
| 2. Entregar análise de vendas e margem | Relatório filtrável por período, produto e loja ou canal disponível, com preço efetivo, unidades, receita líquida, margem e cobertura de custos | Rastrear números agregados até os itens de origem. Validar amostras com o financeiro e sinalizar itens sem custo. Registrar quanto tempo leva para preparar o relatório atual e o relatório piloto. |
| 3. Testar oportunidades | Lista de produtos ou processos prioritários, com hipótese, ação e métrica de acompanhamento | Definir linha de base, responsável e período de avaliação para cada ação aprovada. Avaliar elasticidade nos grupos com dados suficientes e abrir as análises de perdas ou tempo conforme a cobertura dos relatórios. |

### Fluxo mínimo do sistema

`Arquivos .csv do ERP → validação e conciliação → base padronizada → indicadores → relatório de decisões`

Começar com o recebimento manual dos arquivos `.csv` e processamento reproduzível. A partir das primeiras amostras, confirmar para cada relatório o separador de campos, a codificação, o cabeçalho e os formatos de datas e números. Preservar SKUs e outros identificadores como texto para manter zeros à esquerda.

Validar colunas obrigatórias, formatos e chaves de cada relatório. Registrar o arquivo de origem, o período, as regras aplicadas e as linhas com erro ou custo ausente. Reimportar um mesmo arquivo deve produzir os mesmos totais, sem duplicar linhas. Se exportações cobrirem períodos sobrepostos, usar as chaves validadas para identificar registros já importados e definir como tratar correções. Restringir o acesso aos relatórios e solicitar somente os campos necessários para cada análise. A escolha de banco e painel vem depois da validação das fontes e da rotina de atualização.

## Próxima sessão de diagnóstico

1. Identificar o ERP, o segmento, as unidades atendidas e quem decide sobre preço, estoque e operação.
2. Confirmar qual decisão a empresa quer melhorar primeiro e como mede o resultado hoje.
3. Obter os arquivos `.csv` de amostra de vendas por item e de custos para um mesmo período, confirmar os totais de referência no ERP e verificar quais relatórios de estoque, promoções e eventos operacionais podem ser exportados.
4. Escolher uma unidade, canal ou categoria que permita conciliar os dados e usar o resultado em uma decisão real.
5. Registrar a linha de base e combinar metas após a primeira medição. Para cada intervenção do piloto, acompanhar a métrica diretamente afetada, como margem em reais, tempo por etapa ou valor perdido ao custo.
