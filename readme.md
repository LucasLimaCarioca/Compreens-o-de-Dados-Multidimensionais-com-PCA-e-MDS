# Relatório: Análise Exploratória do Mercado Imobiliário Brasileiro com PCA e MDS

## 1. Explicação Teórica do PCA

A Análise de Componentes Principais (PCA) é uma técnica de redução de dimensionalidade que transforma um conjunto de variáveis correlacionadas em novos eixos ortogonais (componentes principais), ordenados pela variância explicada. O primeiro componente captura a direção de maior variância dos dados, o segundo é ortogonal ao primeiro e captura a segunda maior variância, e assim sucessivamente. O PCA permite visualizar dados de alta dimensão em poucas dimensões e identificar quais variáveis mais contribuem para a variabilidade do conjunto.

## 2. Explicação Teórica do MDS

O Escalonamento Multidimensional (MDS) é uma técnica que preserva as distâncias entre os registros em um espaço de baixa dimensionalidade. Diferentemente do PCA, que opera sobre a matriz de covariância, o MDS trabalha diretamente sobre a matriz de distâncias (dissimilaridade). Registros semelhantes no espaço original tendem a ficar próximos na projeção MDS, enquanto registros dissimilares ficam distantes. O MDS é particularmente útil para visualizar relações de similaridade entre observações.

## 3. Descrição do Dataset

O dataset original contém 393.525 registros com 3 colunas (Data, Info e Valor), referentes a indicadores do mercado imobiliário brasileiro. Após extração das UFs e pivotagem, obteve-se um dataset com 170 colunas, do qual foram selecionadas 16 features para análise em 10 UFs (AM, AC, AP, PA, RO, RR, TO, BR, SP, RJ) no período de 2020 a 2025.

## 4. Seleção e Justificativa das Features

Foram selecionadas 16 variáveis numéricas divididas em três grupos:

- **Características dos imóveis (9):** valor de compra, valor de avaliação, área total, área privativa, dormitórios (1, 2, 3 e 4+), tipo apartamento e tipo casa
- **Garantias (1):** alienação fiduciária
- **Crédito SFH (6):** LTV, taxa de juros, volume contratado, inadimplência e carteira de crédito

Essas features capturam tanto aspectos físicos dos imóveis quanto financeiros das operações, permitindo uma visão holística do mercado.

## 5. Preparação e Padronização

Os dados foram padronizados com StandardScaler (média 0, desvio padrão ≈1) para garantir que variáveis com diferentes escalas tivessem o mesmo peso nas análises. Registros com valores ausentes foram removidos, resultando em 655 observações válidas.

## 6. Aplicação do PCA e Análise de Variância

Os dois primeiros componentes principais explicaram **72,42% da variância total**:

- PCA1: 55,80% (volume e escala do mercado)
- PCA2: 16,62% (características financeiras e físicas dos imóveis)

**Variáveis com maior contribuição no PCA1:** imoveis_garantia_alienacao_fiduciaria, imoveis_tipo_casa, imoveis_tipo_apartamento, imoveis_dormitorio_3, imoveis_dormitorio_2. Todas apresentaram contribuições positivas (≈0,33), formando um eixo de "volume transacional".

**Variáveis com maior contribuição no PCA2:** imoveis_valor_avaliacao, imoveis_valor_compra, imoveis_area_total, imoveis_area_privativa, credito_contratacao_taxa_pf_sfh. Formam um eixo de "valor e características individuais dos imóveis".

## 7. Aplicação do MDS

O MDS foi aplicado utilizando distância euclidiana e gerou uma projeção bidimensional independente do PCA. A UF "BR" (Brasil consolidado) destacou-se como outlier mais extremo em ambas as análises, com valores de distância muito superiores às demais UFs.

## 8. Padrões, Agrupamentos e Outliers

**Padrões observados:**
- A UF "BR" (consolidado nacional) aparece consistentemente como outlier extremo, explicado por representar a soma de todo o país, com volumes ordens de grandeza superiores a qualquer UF individual.
- As UFs do Norte (AM, AC, AP, PA, RO, RR, TO) tendem a se agrupar em regiões semelhantes do gráfico PCA.
- SP e RJ formam um segundo grupo de UFs com maior volume de mercado.

**Amazonas (AM):** Apresentou valores médios na maioria das features, posicionando-se de forma intermediária nas projeções PCA e MDS, sem comportamento atípico relevante.

## 9. Comparação entre PCA e MDS

- **Convergências:** Ambos identificaram a UF "BR" como o principal outlier, confirmando a robustez da análise. As UFs de menor porte mercadológico aparecem agrupadas em ambas as técnicas.
- **Divergências:** O MDS tende a espalhar mais os pontos, enquanto o PCA concentra a variabilidade nos primeiros componentes de forma mais estruturada. As posições relativas são consistentes, mas não idênticas, devido às diferentes premissas matemáticas.

## 10. Discussão sobre os Métodos

O PCA demonstrou-se mais adequado para **interpretar variáveis**, revelando quais características mais diferenciam os registros (volume vs. valor). O MDS foi mais eficaz para **visualizar similaridades entre UFs**, preservando distâncias originais. Ambos os métodos poderiam ser usados para redução de dimensionalidade em modelos preditivos, sendo o PCA preferível quando se deseja criar features ortogonais e o MDS quando a prioridade é preservar distâncias.

## 11. Riscos de Interpretação

- A variância explicada de 72,42% é boa, mas os 27,58% restantes contêm informação relevante que se perde na visualização 2D
- A UF "BR" distorce as escalas dos gráficos, podendo mascarar padrões mais sutis entre as demais UFs
- O período de 2020-2025 inclui a pandemia de COVID-19, que pode ter introduzido comportamentos atípicos no mercado imobiliário

## 12. Conclusão

A aplicação de PCA e MDS permitiu uma compreensão exploratória valiosa do dataset do mercado imobiliário. Foi possível identificar que o volume transacional (quantidade de operações) é o principal fator de diferenciação entre UFs, seguido pelo valor e características dos imóveis. O Brasil consolidado (BR) comporta-se como outlier esperado devido à sua natureza agregada. As UFs do Norte formam um cluster natural, distinto dos grandes centros (SP e RJ). Os métodos confirmaram padrões intuitivos e revelaram a estrutura subjacente aos dados, demonstrando seu potencial para orientar análises futuras e seleção de features em modelos preditivos.

---

**Arquivos gerados:** mercado_imobiliario_tratado_pca_mds.csv, contribuicoes_pca.csv, medias_por_uf.csv, pca_2d.png, mds_2d.png, variancia_pca.png