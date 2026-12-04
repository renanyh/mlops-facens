# Desafio 2: relatório

**Aluno(a):Renan Yui Hebita - RA:131661**

## 1. Execução do pipeline

Cole o endereço da execução verde na aba **Actions** (a do commit do endpoint):

**Link:https://github.com/renanyh/mlops-facens/actions/runs/47395690158**

| Job | Duração |
|---|---|
| `testes` | 40s |
| `imagem` | 1m 18s |

## 2. Imagem publicada

Em **Packages**, abra a imagem e copie o nome e a tag do commit (7 caracteres):

**Imagem: docker pull ghcr.io/renanyh/mlops-facens:b2d8a99** `ghcr.io/___/___:_______`

## 3. O endpoint na imagem publicada

Cole a resposta do `curl` do passo 4:

```json
{"cnt":[40,20,13,8,6,21,116,306,451,229,136,143,195,182,170,187,314,563,557,393,294,230,168,96],"total":4838,"model_version":"1"}
```

## 4. Complete a tabela

| | Valor |
|---|---|
| Total previsto para 15/08/2012 | 4838 |
| Hora com mais aluguéis previstos | 17h (563 aluguéis) |
| `model_version` | 1 |
| | |


