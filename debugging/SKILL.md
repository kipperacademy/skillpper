---
name: debugging
description: Investiga bugs, regressões e testes que falham quando é preciso explicar a diferença entre o resultado esperado e o observado antes de corrigir.
---

# Debugging

**Não proponha um patch enquanto não houver evidência de por que a falha ocorre.** O resultado desta skill é um diagnóstico que outra pessoa consegue conferir, não uma implementação.

1. **Delimite a falha.** Identifique a versão, o caso de entrada, o resultado observado e a fonte do esperado (versão da spec e ID da regra, se existirem). Leia o erro completo. Se a dúvida for de produto — por exemplo, se uma segunda inscrição deve ser recusada ou atualizar a primeira — leve essa decisão a `planejamento`, uma pergunta por vez. Um erro no teste também é possível; o teste não substitui o combinado.
2. **Reproduza sem corrigir.** No ambiente de testes, reduza o caso aos passos indispensáveis. Registre o comando ou sequência, as condições e a saída que mostra a falha. Para falha intermitente, registre em quantas tentativas ocorreu e compare uma execução boa com uma ruim. Se não conseguir observá-la, peça o menor dado que falta (por exemplo, a versão e um registro da execução afetada). Não altere produção nem exponha dados pessoais ou segredos.
3. **Localize a primeira divergência.** Compare o caso com um equivalente que funciona. Confira diferenças de entrada, versão, configuração e mudanças recentes. Do sintoma, siga o valor de volta à origem: em qual etapa a entrada ainda estava correta e a saída deixou de estar? Se o formulário enviou uma inscrição e a lista mostra duas, confira quantos pedidos chegaram e quantas gravações saíram antes de culpar o formulário.
4. **Teste uma hipótese por vez.** Escreva “se a causa for X, ao variar apenas Y deveremos observar Z”. Faça o menor experimento reversível em ambiente isolado, mantenha um caso de controle e compare previsão e resultado. Desfaça apenas as suas sondagens. Se o resultado contrariar a previsão, descarte a hipótese e use a diferença observada para escolher a próxima. Se três tentativas de correção já falharam, pare antes da quarta e discuta com a pessoa qual premissa do desenho precisa ser revista.
5. **Entregue o diagnóstico.** Informe regra e versão, como reproduzir, esperado × observado, controle, hipótese testada e evidência que a confirmou ou refutou. Se os dados não distinguem as causas, declare **inconclusivo** e indique a próxima observação que as distinguiria. Uma execução verde isolada não comprova a causa de uma falha intermitente.

## Encaminhar sem refazer o combinado

- **Falta acordo sobre o comportamento?** Use `planejamento` para obter o **Planejamento confirmado**. Com o aceite da pessoa, `criar-spec` transforma esse acordo em regras com IDs, onde conferir e o que conta como evidência. Se o planejamento já foi confirmado, comece pela spec.
- **A spec acordada já cobre o caso e a causa foi confirmada?** Preserve versão e ID; não crie outra spec para justificar o patch. Se a pessoa pediu a correção, encaminhe a `construir-com-spec` o diagnóstico e uma verificação de regressão: na mesma costura e condições, ela deve falhar na base pelo motivo observado e passar na versão corrigida. Confira também o caso de controle. Se o pedido era só investigar, pare no diagnóstico.
- **A correção foi entregue?** Para `revisao`, indique a base, a versão corrigida, a spec e as evidências por ID. O diagnóstico explica a causa; quem revisa precisa conferir o comportamento da versão entregue. Se a solução exigir mudar uma regra, peça decisão e atualize a spec antes da construção, nunca para aprovar retroativamente o resultado.
