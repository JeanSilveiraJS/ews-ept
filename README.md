# Early Warning System para evasão em cursos técnicos da Rede Federal

Trabalho de Conclusão de Curso de Tecnologia em Sistemas para Internet (Colégio Politécnico/UFSM).

Prova de conceito de um sistema de alerta precoce de evasão para equipes locais (por unidade de ensino):
- **Modelo:** classificador CatBoost treinado com os Microdados de Eficiência Acadêmica da Plataforma Nilo Peçanha
  (ano-base 2025), com 21 atributos do estudante, do curso e da instituição conhecidos no ingresso.
- **Explicações:** valores SHAP mostram quais atributos mais pesaram no escore de cada estudante.
- **Protótipo:** painel Streamlit local em que a equipe de uma unidade vê, no início de cada ciclo, os estudantes
  ordenados pelo escore, com nível de alerta e explicação de cada caso.
- **Artigo:** texto do TCC em LaTeX (modelo UFSM), mantido fora deste repositório. Os números, as figuras e as
  capturas do artigo vêm do notebook e do protótipo daqui.

## Estrutura

```
ews-ept/
├── modelagem_evasao.ipynb   notebook: dados → modelo → avaliação → SHAP → exportação (roda no Google Colab)
├── requirements.txt         dependências do notebook
├── dados/                   microdados da PNP (não versionados; origem, download e SHA-256 no LEIA-ME)
├── resultados/              saídas do notebook
│   ├── figuras/             gráficos (três deles usados no artigo)
│   ├── tabelas/             tabelas em CSV
│   ├── resultados.json      números da avaliação
│   └── prototipo/           modelo, esquema e bases de demonstração, lidos diretamente pelo protótipo
└── prototipo/               aplicação Streamlit e testes
```

O fluxo é de mão única: `dados/` → notebook → `resultados/` → protótipo. O protótipo não tem cópia própria do
modelo; ele lê `resultados/prototipo/`.

As decisões do modelo (população, definição de evasão, atributos excluídos, idade estimada, divisão por turma,
referências de comparação, limiares dos níveis) e as análises de sensibilidade (campos do cadastro, definição de
evasão da PNP, idade) estão explicadas no próprio notebook, cada uma na sua seção.

## Executar o notebook

**Google Colab:** abra
[modelagem_evasao.ipynb no Colab](https://colab.research.google.com/github/JeanSilveiraJS/ews-ept/blob/main/modelagem_evasao.ipynb)
e use *Ambiente de execução → Executar tudo*. O notebook instala o CatBoost, baixa os dados (cerca de 64 MB), confere o
SHA-256 e, ao final, oferece `resultados.zip` para download. Leva cerca de 10 minutos com a CPU padrão. Para usar o
novo modelo no protótipo, extraia o zip na raiz do projeto, substituindo `resultados/`.

**Localmente**, a partir da raiz do projeto:

```powershell
pip install -r requirements.txt
jupyter notebook modelagem_evasao.ipynb
```

As saídas são gravadas em `resultados/`, onde o protótipo já as encontra.

## Executar o protótipo

```powershell
cd prototipo
pip install -r requirements.txt
streamlit run app.py
```

Testes: `python -X utf8 test_app.py` dentro de `prototipo/`.

Páginas: *Painel da unidade* (para a equipe da unidade) e, em *Detalhes técnicos*, *Extrair dos microdados* (requer os
microdados em `dados/`) e *Como o modelo decide*.
Detalhes em [prototipo/README.md](prototipo/README.md).

## Principais resultados (teste: 19.839 matrículas de 618 turmas)

| Medida | Valor |
|---|---|
| ROC-AUC / precisão média (AP) | 0,830 / 0,738 |
| ROC-AUC dentro da unidade de ensino (medida principal) | 0,671 |
| ROC-AUC dentro da unidade, só cadastros completos | 0,714 |
| ROC-AUC dentro da turma | 0,602 |
| Regra simples (tipo de oferta) / regressão logística, dentro da unidade | 0,580 / 0,637 |
| Modelo com a definição de evasão da PNP (com transferências), no teste dela: ROC-AUC / dentro da unidade | 0,767 / 0,641 |

## Análise fora do notebook

Uma análise exploratória citada no artigo não é reproduzida pelo notebook: a **divisão aleatória por matrícula** em vez
de por turma (feita com a definição de evasão da PNP). O ROC-AUC subia de 0,766 para 0,790, mas só a taxa de evasão da
própria turma já chegava a 0,769 nessa divisão, o que mostra que o ganho é aparente. A comparação com e sem os cinco
campos do cadastro, antes exploratória, agora está no notebook (seção 11.1).

## Cuidados de interpretação

- **Evasão** é a saída do curso sem conclusão por **abandono ou desligamento**. A PNP também conta as transferências
  (5,96% das matrículas técnicas com desfecho), que podem significar a continuidade dos estudos; elas ficam fora do
  desfecho. Com a definição da PNP, as métricas são um pouco menores, e as conclusões não mudam (seção 11.2 do
  notebook).
- O escore ordena as matrículas; não é uma probabilidade calibrada. Os níveis de alerta são definidos no protótipo
  (`prototipo/nucleo.py`), com limiares (0,25 e 0,70) calculados na validação pelo critério da seção 9 do notebook:
  o nível baixo reúne as faixas do escore com evasão de até metade da média e o alto começa na primeira faixa com
  evasão de 1,5 vez a média. Eles não foram definidos com as equipes.
- A avaliação é retrospectiva, com desfechos já ocorridos.
- Dentro de uma unidade, a capacidade de ordenar estudantes é modesta (0,67) e, dentro de uma turma, fica pouco acima
  do acaso (0,60). O escore é ponto de partida para o acompanhamento, não base para decisões individuais.
- Forma de ingresso, identidade de gênero, tipo de NEE, renda e cor/raça ficaram fora do modelo: estão vazios com
  muito mais frequência entre os evadidos, provavelmente porque o cadastro foi completado durante o curso.
- SHAP descreve como o modelo chegou ao escore, não causas da evasão.
