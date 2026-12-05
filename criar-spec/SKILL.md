---
name: criar-spec
description: Escreve a spec quando a pessoa pede uma especificação ou quando a construção parte de um planejamento confirmado que ainda precisa de critérios de aceite.
---

# Criar spec

1. Localize o planejamento confirmado na conversa, no arquivo ou na tarefa indicada. Se o escopo ainda estiver por definir, use `planejamento`. Se restar uma dúvida pontual que mude o aceite, mantenha o documento como rascunho e faça a pergunta que a resolve.
2. Descreva quem usará a entrega, o resultado esperado, o que ficou fora do escopo e as escolhas delegadas ao agente. Registre as restrições técnicas que a pessoa escolheu. Cada obrigação deve vir de uma decisão acordada.
3. Dê um ID estável a cada regra, inclusive às exceções. Escolha a **costura** em que o resultado pode ser observado, como o formulário que recebe a inscrição ou a lista que mostra as vagas ocupadas. Preencha uma linha por regra. Se o aceite envolver um limite numérico, consulte [Como especificar uma medição](references/limites-numericos.md) antes de fechar a linha.

   | ID | Regra | Onde e como conferir | Passa quando | Evidência esperada |
   | --- | --- | --- | --- | --- |
   | R1 | Um e-mail ocupa uma vaga por oficina. | Enviar duas inscrições com o mesmo e-mail para a mesma oficina. Abrir a lista dessa oficina. | Há exatamente uma inscrição para esse e-mail. | Lista de inscrições após o segundo envio. |

4. Confira se toda regra do planejamento tem uma linha e se cada linha permite decidir o aceite observando a entrega. Resolva com a pessoa qualquer proposta que altere o combinado. Identifique a versão pronta e entregue o texto no local escolhido, conforme a convenção do projeto ou na própria conversa.
5. Quando a entrega for em arquivo, use um nome que identifique a spec, nunca apenas `SPEC.md`. Na ausência de uma convenção do projeto, use `SPEC-<PROJETO-OU-DESCRICAO-CURTA>-<NN>.md`, em maiúsculas, sem acentos ou espaços e com hífens entre palavras. Exemplos: `SPEC-SKILLPER-01.md` e `SPEC-INSCRICAO-OFICINAS-01.md`. Consulte as specs existentes no projeto e escolha o próximo número após o maior usado para esse prefixo, começando em `01`. Confira se o caminho está livre antes de salvar; nunca sobrescreva outra spec para criar uma nova. Se a pessoa pedir uma revisão de uma spec existente, preserve seu nome e ID e atualize esse arquivo. Informe o caminho do arquivo entregue. Se não puder consultar os arquivos existentes, proponha o nome e peça confirmação de disponibilidade, sem afirmar que ele é único.
