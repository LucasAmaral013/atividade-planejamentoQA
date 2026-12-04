# Planejamento de Testes — PIX Automático

---

## Sobre a atividade

Esta atividade é voltada para a participação do QA na fase inicial do planejamento. O desafio foi planejar os testes de duas features do PIX Automático: Cadastro de chaves e Permissão para cobranças recorrentes.

A partir do contexto, dos requisitos funcionais e das regras de negócio fornecidos, a entrega esperada era um **mini plano de testes**.

---

## Linha de raciocínio

1. Entendi os requisitos: busquei entender o que precisava ser entregue e identificar os riscos da feature.
2. Validei com as regras de negócio: consultei as regras de negócio constantemente para garantir que cada cenário estivesse de acordo com elas.
3. Levantei os casos de teste: criei 12 casos de teste, divididos em:
    - 4 funcionais: validam se a feature faz o que foi pedido;
    - 4 negativos: validam o comportamento com dados ou ações inválidas;
    - 4 de resiliência: validam como o sistema reage a falhas, como queda de conexão ou timeout.Inicialmente, foquei nos fluxos principais.
4. Apliquei técnicas de teste para criar os casos:
    - Particionamento de equivalência: apliquei na etapa de agendamento, testando diferentes grupos de dias.
    - Análise de valor limite: usei para garantir que o sistema respeita os limites estabelecidos (R$-1,00 ou R$0,00)
    - Tabela de decisão: usei para mapear as combinações de condições no processo de cadastro.
    - Transição de estado: usei para validar o comportamento quando um PIX é realizado ou cancelado.
5. Priorizei com base em risco, usando três níveis:
    - Alto: itens com interação direta com o usuário;
    - Médio: alertas e registro de atividades;
    - Baixo: logs e algumas notificações.

---

## Resultado final

Exemplo de um caso de teste:


| ID | Cenário | Tipo | Técnica | Prioridade |
| --- | --- | --- | --- | --- |
| CT01 | Agendar uma pagamento | Funcional | Particionamento de equivalência | Alta |


---

## Gerenciamento de testes

Foram levantados os itens necessários para a execução, os tipos de teste aplicados e o cronograma. A atividade estipulava 3 dias, então eu separei da seguinte forma:

| Dia | Foco |
| --- | --- |
| Dia 1 | Cenários críticos e fluxos principais. Bugs críticos encontrados são reportados imediatamente ao desenvolvedor. |
| Dia 2 | Fluxos alternativos e reteste das correções. |
| **Dia 3** | Verificação do comportamento geral do sistema e regressão para confirmar as correções. |

---

## Automação

Para a automação, selecionei os testes dos fluxos principais e de alta prioridade, por serem críticos e executados a cada regressão:

- Agendamento de PIX Automático
-  Cancelamento de PIX Automático

---

## Aprendizados

Durante a atividade, aprendi a estruturar um planejamento de teste, aplicar as técnicas de teste de acordo com os requisitos apresentados e no final apresentar o resultados.

---
