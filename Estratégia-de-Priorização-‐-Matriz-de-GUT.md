# Sistema de Priorização de Chamados
(Charles H. Kepner e Benjamin B. Tregoe)
Link para calculo automatico https://docs.google.com/spreadsheets/d/1B7EJRz3dzQFxaPQqAL2o9fZP8yg0mk0oxFBVsNsw-kY/edit?gid=0#gid=0
## Visão Geral

Este sistema define a prioridade de atendimento dos chamados por meio de um **score ponderado**, calculado com base em três critérios principais:

- Urgência
- Complexidade
- Gravidade

O objetivo é garantir um processo de priorização **objetivo, previsível e padronizado**, reduzindo decisões subjetivas e apoiando o planejamento do suporte técnico (NR2 e NR3).

---

## Objetivo do Score

- Ordenar chamados de forma objetiva  
- Apoiar a tomada de decisão técnica  
- Balancear prazo, esforço e impacto  
- Facilitar o planejamento e a alocação de recursos  

> O score é uma referência técnica e **não substitui o bom senso**.

---

## Cálculo do Score

O score final é obtido pela soma ponderada dos critérios:


### Pesos aplicados

| Critério     | Peso |
|--------------|------|
| Urgência     | 0.2  |
| Complexidade | 0.5  |
| Gravidade    | 0.3  |

---

## Urgência (Peso 0.2)

Representa o prazo estimado ou o tempo de espera do chamado.

| Valor | Prazo estimado |
|------:|----------------|
| 1     | 0 – 1 dia      |
| 2     | 2 – 3 dias     |
| 3     | 4 – 5 dias     |
| 4     | 6 – 7 dias     |
| 5     | 8 – 10 dias    |
| 6     | 11 – 14 dias   |
| 7     | 15 – 17 dias   |
| 8     | 18 – 20 dias   |
| 9     | 21 – 30 dias   |
| 10    | 31 – 45 dias   |
| 11    | 46 – 60 dias   |
| 12    | 61+ dias       |

---

## Complexidade (Peso 0.5)

Indica o esforço técnico necessário para resolver o chamado.

| Valor | Esforço estimado |
|------:|------------------|
| 5     | Instantâneo / ajuste simples |
| 4     | 2 – 5 horas     |
| 3     | 6 – 12 horas    |
| 2     | 12 – 17 horas   |
| 1     | 17+ horas       |

> A complexidade possui o maior peso por impactar diretamente o planejamento técnico.

---

## Gravidade (Peso 0.3)

Avalia o impacto do problema no sistema ou no negócio.

| Classificação | Descrição |
|--------------:|-----------|
| Alta (3, 4, 5) | Erros críticos, indisponibilidade, falhas em produção |
| Média (1, 2)   | Alterações, ajustes ou problemas sem impacto crítico |

---

## Exemplos de Score

| Chamado | Urgência | Complexidade | Gravidade | Score |
|--------:|----------:|-------------:|----------:|------:|
| #11745  | 2.0 | 2.0 | 0.6 | 4.6 |
| #11839  | 1.2 | 2.5 | 0.3 | 4.0 |
| #11080  | 2.4 | 1.0 | 0.6 | 4.0 |
| #11872  | 0.8 | 1.5 | 0.6 | 2.9 |
| #11923  | 0.6 | 0.5 | 0.6 | 1.7 |

Chamados com **score mais alto** devem ser priorizados.

---

## Casos Especiais (Prioridade Máxima)

Alguns chamados podem receber **prioridade máxima (∞)**, não seguindo o cálculo padrão, como por exemplo:

- Sistema fora do ar  
- Incidentes críticos em produção  
- Impacto direto em múltiplos clientes  
- Falhas de segurança  

Esses casos devem ser tratados imediatamente.

---

## 📎 Boas Práticas

- Classificar os chamados com base em critérios técnicos e não subjetivos  
- Revisar o score sempre que houver mudança de contexto  
- Documentar exceções e decisões fora do padrão  
- Utilizar este sistema como apoio ao planejamento, não como regra absoluta  

