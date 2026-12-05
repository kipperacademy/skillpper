---
name: construir-com-spec
description: Constrói o que foi combinado na spec e entrega o resultado com evidências de cada regra.
disable-model-invocation: true
---

# Construir com spec

1. Identifique a versão acordada da spec. Se a pessoa pediu a construção a partir de um planejamento, use `criar-spec` para formalizar o combinado. Resolva qualquer ambiguidade entre versões antes de alterar a entrega.
2. Registre o ponto de partida. Em código, identifique a revisão e as mudanças locais já presentes. Em uma ferramenta visual, guarde a versão ou a configuração anterior. A referência deve permitir distinguir o trabalho desta entrega.
   Para uma entrega de código no Pi, se a skill `codificar-com-subagentes` e a extensão `pi-subagents` estiverem disponíveis (`subagent` ou `subagents_enable`), use essa skill com a spec e o ponto de partida, salvo se a pessoa tiver pedido execução direta. Nesse modo, implementação, revisão e testes ficam nos subagentes. Use os resultados deles no encerramento do passo 4, sem repetir o trabalho na conversa principal. Nos demais casos, siga o fluxo direto abaixo; se a pessoa exigiu subagentes e eles não estão disponíveis, informe o impedimento antes de prosseguir.

3. Implemente um caminho utilizável da entrada ao resultado. Escolha os detalhes delegados e execute a verificação da spec na costura indicada. Se falhar, corrija dentro do escopo e rode o teste de novo.

   Se avançar exigir mudar um limite ou acrescentar um comportamento, descreva o impedimento e proponha a menor alteração necessária. Aguarde a decisão para essa parte e continue as partes independentes. Se a mudança for aceita, atualize a spec antes de implementá-la.

4. Repita para os demais IDs e confira os fluxos existentes afetados. Para encerrar, mostre como experimentar o resultado, identifique a versão da spec e descreva o que mudou desde o ponto de partida. Para cada ID, informe o resultado observado e onde está a evidência. Para cada pendência, diga o que falhou ou o que falta verificar. Declare a construção concluída quando todas as regras tiverem passado nas condições acordadas.
