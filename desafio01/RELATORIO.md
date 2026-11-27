# Desafio 1: relatório

**Aluno(a):Renan Yui Hebita - RA: 131661**

## 1. Versões dos dados

Rode o comando abaixo e complete a tabela com os 8 primeiros caracteres de cada md5:

```bash
for tag in dados-v1 dados-v2 dados-v3; do
  echo "$tag $(git show $tag:data/raw/bike.csv.dvc | awk '/md5/{print $3}')"
done
```

| Tag | md5 (8 primeiros caracteres) | Período |
|---|---|---|
| `dados-v1` | `fc7d423a` | 01/01/2011 a 31/12/2011 |
| `dados-v2` | `11e40c60` | 01/01/2011 a 30/06/2012 |
| `dados-v3` | `7747b2ef` | 01/01/2011 a 31/12/2012 |

## 2. Comparação no mesmo teste

Copie os números de `reports/comparacao.json`.

**Período do teste:** ___ a ___ (___ linhas)

| Alias | Versão | RMSE | MAE | R² |
|---|---|---|---|---|
| `@champion` | 7 | 91.614 | 63.948 | 0.677 |
| `@challenger` | 9 | 64.602 | 43.847 | 0.839 |

## 3. Decisão

**Promovido ou rejeitado?**
O desafiante foi promovido.

**Justificativa (2 a 3 frases):**
Por ter o novo modelo reduzindo o erro de previsão [rmse]
o desafiante '@cchallenger' foi aprovado e promovido a campeão '@champion'

## 4. O que cada ferramenta fez nesse projeto?

**Pergunta 01:**
Com suas palavras, quais os dois usos do DVC nesse projeto?
O DVC alivia o peso dos arquivos extensos [versionamento], além disso,
ele auxilia na reprodutibilidade de pipeline, pois ele DVC mapeia dependências, 
parâmetros e saídas de cada etapa.->Se muda algo no caminho ele att as dependencias

**Pergunta 02:**
Com suas palavras, para que serve o MLflow nesse projeto?
O MLflow se tornou uma ferramenta que auxilia a vigiar os parametros de importancia
assim como RMSE, MAE, R². E termos noção de quais modelos atuaram e suas governancias.