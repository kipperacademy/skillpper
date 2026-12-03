# Como especificar uma medição

Para uma regra sobre tempo, custo, quantidade ou outra medida, registre o que conta, a unidade, a condição do teste, o limite exato e a evidência que permite conferir o resultado. Se duas interpretações mudariam o aceite, mostre um caso que passe em uma e falhe na outra e peça a decisão.

## Exemplo de tempo de resposta

A pessoa pediu “cada consulta de vagas em menos de 100 ms”. O limite é estrito e vale para cada consulta. Combine quais consultas entram, de onde até onde contar o tempo e em que ambiente e carga medir. Só use as condições abaixo se fizerem parte do acordo.

| Onde e como conferir | Passa quando | Evidência esperada |
| --- | --- | --- |
| No ambiente de teste, fazer 200 consultas válidas de vagas, com 10 em andamento por vez. Medir no cliente do envio até a resposta completa. | As 200 retornam as vagas corretas e cada resposta leva menos de 100 ms. | Resultado e duração de cada chamada para a versão testada. |

Uma chamada de exatamente 100 ms viola essa regra. Uma média de 40 ms deixa em aberto quanto demorou a mais lenta. Se o requisito usar um percentil, registre qual é e como calculá-lo. Para um compromisso contínuo em produção, combine também o período e a fonte das medições. Um ensaio sustenta conclusões sobre as condições em que foi realizado.
