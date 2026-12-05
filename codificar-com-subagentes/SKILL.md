---
name: codificar-com-subagentes
description: Orquestra a implementação, a revisão e os testes de uma spec em subagentes separados no Pi. Use quando a pessoa pedir esse modo ou quando construir-com-spec encaminhar uma entrega de código.
---

# Codificar com subagentes

1. Receba a versão acordada da spec, os IDs das regras e o ponto de partida de `construir-com-spec`. Em uso direto, identifique a spec e registre a revisão e as mudanças locais antes de começar. A conversa principal distribui o trabalho, decide sobre os achados e comunica o aceite; não edita código, não faz a revisão técnica nem executa testes.

2. Use a ferramenta `subagent` da extensão `pi-subagents`. Se apenas `subagents_enable` estiver visível, chame-a primeiro. Se o modo foi solicitado e a ferramenta não estiver disponível, informe o impedimento em vez de simular subagentes. Em cada chamada, indique o diretório de trabalho (`cwd`), a versão da spec, as regras relevantes (inclua o texto se estiver só na conversa), o que pode ser alterado e o que o subagente deve devolver.

3. **Implementação:** envie um fluxo verificável a um `worker` com `subagent({ agent: "worker", cwd, task })`. Ele é o único responsável por editar código e testes nesse diretório. Peça que preserve mudanças anteriores, entregue os arquivos alterados e identifique o diff a conferir. Aguarde a conclusão antes de encaminhar essa versão aos outros dois subagentes.

4. **Revisão:** envie o diff e os critérios a um `reviewer` novo, sem permissão para editar. Peça que compare a mudança com as regras e os fluxos existentes afetados. Para cada problema, peça o ID ou fluxo afetado, arquivo e trecho, consequência e indicação de bloqueio. **Testes:** envie a mesma versão a outro subagente (`delegate` com terminal), sem autorizar correções. Peça que execute as verificações na costura indicada e devolva, por ID, comando ou procedimento, resultado observado e evidência. Uma verificação não executada é pendência, não sucesso. Revisão e testes podem ocorrer em paralelo se não interferirem entre si.

5. Encaminhe falhas e achados procedentes ao `worker`. Depois da correção, peça aos subagentes de revisão e testes que confiram novamente as partes afetadas na versão corrigida. Se for necessário mudar o aceite, consulte a pessoa e atualize a spec aprovada antes de delegar a mudança. Se uma execução interromper o fluxo, registre o erro e o estado do trabalho parcial; não assuma o papel do subagente.

6. Devolva à pessoa ou a `construir-com-spec` a versão da spec, o que mudou, como experimentar, o parecer da revisão e o resultado com evidência por ID. Só declare a entrega concluída quando não houver bloqueios de revisão e todas as regras tiverem passado na versão entregue.
