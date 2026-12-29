# Indica

Projeto de estudo em `C:\indica`, com React, TypeScript estrito e Vite. A interface é inspirada no Vizinho Indica e tem apenas busca, categorias, detalhes e avaliações de serviços.

- Manter o escopo simples e os textos em português brasileiro.
- O aplicativo lê os registros do Supabase, projeto `bgsxpwnopgsyidabfzzt`. Não adicionar catálogo local de reserva. Dados de teste existem apenas em `src/test/services.fixture.ts`.
- `src/types/database.ts` contém tipos gerados do banco; `src/types/service.ts` contém o modelo da interface; `src/lib/serviceRepository.ts` faz as consultas e a conversão.
- A carga autorizada de dados genéricos está em `supabase/seed.sql`. Ela cria três perfis sem login (`user_id` nulo), serviços, avaliações e favoritos, sem apagar dados existentes. Manter sua reexecução sem duplicações.
- Usar apenas chave publicável no frontend. `.env.local` permanece ignorado pelo Git. O catálogo é somente leitura; o perfil real existente e os favoritos continuam privados.
- Consultar o esquema real antes de novas alterações no Supabase. Não inventar campos como idade ou bairro, que não existem nas tabelas atuais.
- A cada implementação, executar testes relevantes e `npm run check` antes de concluir. Conferir a interface em desktop e celular quando houver alteração visual.
- Revisar `git diff` e `git diff --cached --check` antes de commitar. Não pular o pre-commit.
- Fazer commits descritivos e push para `origin` após as verificações, como autorizado pelo usuário. Não fazer force-push nem versionar credenciais, `.env`, dependências ou builds.

## GitHub e integração na main

- Antes de editar, confira instruções, skills aplicáveis, identidade Git associada ao GitHub, status, origem, branch padrão, proteções e alterações locais. Preserve o trabalho alheio e use uma cópia limpa se necessário.
- Versione entregas reais com commits descritivos e faça push ao repositório correto. Revise o diff completo e o conteúdo preparado. Exclua credenciais, arquivos de ambiente reais, dados pessoais e artefatos de build. Preserve a visibilidade existente.
- Integre na `main` assim que a entrega atender ao pedido e estiver pronta para uso. Exija revisão do diff, testes pertinentes, build quando aplicável, CI e aprovações exigidas, ausência de conflitos, compatibilidade com dados existentes e avaliação de deploy e reversão. Silêncio ou tempo sem pedidos não são aceite.
- Use branch e PR para mudanças de risco, colaboração ou proteção da branch. Alterações pequenas e verificadas podem ir direto à `main` quando permitido. Prefira fast-forward ou merge que preserve os commits originais. Não force push, não reescreva histórico compartilhado e não crie atividade artificial.
- Se houver pendência, mantenha o trabalho seguro na branch e informe o bloqueio. Se o push disparar produção, preserve o serviço e só publique com autorização. Confirme no remoto que a `main` contém os commits, confira os checks e informe o resultado e os links. Não prometa que o gráfico atualizará imediatamente.

## Coordenação no Codex

Use equipe-enxuta para distribuir tarefas independentes e harness-pratico para definir entradas e validar resultados. Resolva tarefas simples diretamente. Use texto-direto na comunicação, marca-startup em novas marcas e sistema-compartilhado em interfaces. Os perfis ficam em `.codex/agents` e as skills em `.agents/skills`.

Inclua o coordenador no limite de dez agentes e respeite a capacidade da sessão. Se um especialista não estiver disponível, use um agente permitido com o mesmo escopo ou execute diretamente e sinalize a limitação. Não simule delegação. Na nuvem, use apenas ferramentas disponíveis no ambiente. Não dependa do Windows local nem envie dados privados a fornecedores externos. Preserve as regras de testes, publicação e aprovação deste projeto.
