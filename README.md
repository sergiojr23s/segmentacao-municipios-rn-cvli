# Segmentação dos municípios do RN por perfil de letalidade violenta

Projeto da 3ª unidade de **IMD1151 – Ciência de Dados** (UFRN / Instituto Metrópole Digital).
Agrupamento (K-Means) dos 167 municípios do Rio Grande do Norte a partir dos Crimes Violentos Letais Intencionais (CVLI), 2015–2025.

**Integrantes:** 

Carlos Henrique da Silva Guimarães

Enzo Araújo de Souza e Oliveira

Sérgio Soares da Silva Júnior

Vinicius Alexandre Melo

## Pergunta

Existem perfis distintos de municípios potiguares quanto ao **nível**, à **evolução** e à **composição** da letalidade violenta?

## Dado

| Arquivo | Conteúdo | Fonte |
|---|---|---|
| `sinesp_rn.csv` | Registros mensais de ocorrências do RN (241.226 linhas), recorte do arquivo estadual completo do Sinesp | Sinesp-VDE / Ministério da Justiça e Segurança Pública |
| `populacao_rn.csv` | População por município (167 linhas) | FEMURN – Federação dos Municípios do RN |

- O arquivo estadual completo do Sinesp (`sinesp_limpo_estadual.csv`, cerca de 900 MB, todos os estados) **não está neste repositório** por causa do tamanho. O `sinesp_rn.csv` é o recorte do RN (coluna `uf` = `RN`), sem alteração dos valores.
- CVLI = homicídio doloso + feminicídio + latrocínio + lesão corporal seguida de morte (definição do Fórum Brasileiro de Segurança Pública). Mortes por intervenção de agentes do Estado ficam de fora.
- Os dados de 2026 são parciais (até agosto) e não entram no modelo.

## Como executar

1. Clone o repositório e instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
2. Mantenha `sinesp_rn.csv` e `populacao_rn.csv` na **mesma pasta** do notebook.
3. Abra e execute `U3_municipios_RN_k2_k4_k6.ipynb` do início ao fim (Jupyter ou Google Colab; no Colab, envie os dois CSVs pelo painel de arquivos).

Ao final, o notebook salva os grupos de cada município em `municipios_rn_grupos.csv`.

## Método

- **Variáveis do modelo (por município):** `taxa_100k` (nível), `tendencia` (evolução: ln[(média 2022–25 + 1) / (média 2015–18 + 1)]), `pct_nao_homicidio` (composição) e `pct_feminino` (perfil das vítimas).
- **Preparação:** descrição (distribuição, assimetria, outliers, correlação), `log1p` nas variáveis assimétricas e `StandardScaler`.
- **Modelo:** K-Means com **k = 2, 4 e 6** (`n_init=50`, `random_state=42`), comparados entre si.
- **Avaliação:** silhueta, componentes principais (PCA), perfis por mediana e IQR, cruzamento com variáveis externas (porte populacional e outros eventos do Sinesp) e estabilidade (outras sementes, agrupamento hierárquico, retirada de outliers).

## Principais resultados

- Silhueta: 0,386 (k = 2), 0,288 (k = 4) e 0,319 (k = 6). Valores baixos: os perfis se sobrepõem em vez de formar grupos bem separados.
- k = 2 separa 23 municípios pequenos, sem latrocínio nem lesão seguida de morte. k = 4 divide os demais 144 em três perfis.
- k = 6 separa os municípios de alta letalidade (taxa ≈ 41 por 100 mil) pela tendência: 43 em queda acentuada, incluindo Natal, Mossoró e Parnamirim, e 50 que não acompanharam a queda.

## Limitações

- Silhueta baixa nos três valores de k.
- A tendência compara 2022–25 com 2015–18, janela que inclui o pico de 2017.
- Municípios pequenos têm poucas vítimas, e seus percentuais mudam muito com um único caso.
- A taxa usa a população de um único ano aplicada à média de 2015–2025.
- A influência da capital sobre os municípios vizinhos é uma hipótese, não um resultado do modelo.

## Uso de IA generativa

A declaração de uso de ferramentas de IA generativa (ferramentas, etapas e verificação dos resultados) está na seção correspondente do relatório.
