---
name: revisao
description: Revisa a aderência à spec quando a pessoa pede para conferir uma entrega em um diff, pull request ou versão de uma automação.
---

# Revisão

1. Identifique a versão acordada da spec e a versão entregue. Se a spec mudou durante a construção, procure a decisão que autorizou cada mudança de requisito. Delimite a comparação conforme o material disponível.

   | Material | O que examinar |
   | --- | --- |
   | Pull request ou diff | As alterações da proposta entre a base e a versão revisada. |
   | Trabalho local | As mudanças desde o ponto de partida, incluindo arquivos novos e alterações sem commit. Desconte o trabalho que já estava presente. |
   | Ferramenta visual | As versões ou configurações antes e depois e os registros de execução da versão entregue. |

   Se faltar uma referência, peça a fonte específica e delimite o que ainda é possível conferir.
2. **Da spec para a entrega.** Para cada ID, execute a verificação na costura combinada ou inspecione evidência da mesma versão nas condições acordadas. Registre o esperado, o observado e a fonte. Marque **Atende** se a evidência cobrir toda a regra, **Diverge** se demonstrar omissão, entrega parcial ou violação, e **Sem evidência suficiente** se a questão continuar em aberto.
3. **Da entrega para a spec.** Relacione cada comportamento alterado a uma regra ou decisão aprovada. Respeite as escolhas internas delegadas. Para cada acréscimo fora do escopo, cite a mudança e explique seu efeito para quem usa.
4. Abra o parecer com o veredito e o achado que o determina. Use **Precisa de ajustes** se houver divergência ou acréscimo fora do escopo, **Inconclusiva** se restarem apenas lacunas de evidência, e **Atende à spec** se todas as regras e o escopo estiverem comprovados. Mostre uma linha por ID e indique, para cada lacuna, a menor verificação que a resolveria. Se a pessoa também pediu correções, preserve o parecer inicial e reavalie a versão corrigida.
