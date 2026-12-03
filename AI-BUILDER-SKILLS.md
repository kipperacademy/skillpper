# AI Builder Skills

Cinco skills para quem quer construir com IA e precisa decidir o que pedir, entender as escolhas e conferir o que recebeu. O fluxo serve tanto para um aplicativo com código quanto para um formulário ligado a uma planilha.

**Planejamento → Criar spec → Construir com spec → Revisão.** Use **Explique melhor** em qualquer momento, inclusive no meio de uma pergunta.

## Comece por uma conversa

> Use a skill planejamento. Organizo oficinas e perco tempo conferindo inscrições repetidas na planilha.

O agente pode perguntar “Se Ana enviar o formulário outra vez para a mesma oficina, o que deve acontecer?”. Sua resposta define uma regra do produto. Se você decidir que Ana continua com uma única vaga, a spec registra isso. A construção escolhe como evitar a duplicação. Na revisão, o agente repete o envio e confere quantas vagas Ana de fato ocupou.

| Quando | O que pedir | O que você recebe |
| --- | --- | --- |
| Tenho uma ideia | “Use planejamento para me ajudar a decidir.” | Um resumo confirmado do que construir, das regras e do que fica para depois. |
| Já combinamos o resultado | “Use criar-spec com esse planejamento.” | Uma especificação com as regras e a forma de conferir cada uma. |
| Uma resposta ficou técnica | “Explique melhor o que você quis dizer com percentil.” | A mesma ideia em linguagem cotidiana, aplicada ao seu caso. |
| Quero a entrega | Selecione a skill **Construir com spec** e peça “Implemente a spec das inscrições”. | O fluxo implementado, o que foi testado e como experimentar. |
| Quero conferir o trabalho | “Use revisao para comparar essa spec com este PR.” | Um parecer por regra, com evidências, desvios e lacunas. Também funciona com versões de uma automação. |

## Como usar no seu projeto

Na pasta do seu projeto, execute o comando abaixo e escolha o agente em que deseja usar as skills.

```bash
npx skills add kipperacademy/skillpper --skill planejamento criar-spec explique-melhor construir-com-spec revisao
```

Comece com o pedido de planejamento acima. Para construir, selecione **Construir com spec**. No Codex CLI ou na extensão do editor, você pode escrever `$construir-com-spec Implemente a spec das inscrições`. As outras quatro skills também podem ser reconhecidas pelo pedido em linguagem comum.

Em um chat que aceita apenas texto, cole o `SKILL.md` da etapa. Se a spec tiver um limite numérico, inclua também a [referência de medição](./criar-spec/references/limites-numericos.md). Ao trocar de conversa, leve o planejamento, a spec ou as referências à entrega de que a próxima etapa precisa.

## Um limite em ação

Imagine que a regra combinada seja “cada consulta de vagas deve responder em menos de 100 milissegundos”. A chamada de consulta é a **costura** em que se observa o resultado. **Menos de 100 ms por consulta** é o limite que o agente precisa respeitar.

No planejamento, você decide quais consultas entram e de onde o tempo é contado. Na spec, isso vira um teste repetível. O agente escolhe como alcançar a meta. Na revisão, se uma consulta do teste levou exatamente 100 ms, o parecer aponta a violação, mesmo que a média tenha sido 40 ms. Se só houver dados sobre a média, o parecer informa que falta evidência para concluir. Os 100 ms são um exemplo de decisão sua.

## As cinco skills

- [Planejamento](./planejamento/SKILL.md)
- [Criar spec](./criar-spec/SKILL.md)
- [Explique melhor](./explique-melhor/SKILL.md)
- [Construir com spec](./construir-com-spec/SKILL.md)
- [Revisão](./revisao/SKILL.md)
