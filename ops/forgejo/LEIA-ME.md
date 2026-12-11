# Piloto de PR do Accessible IPTV para o Forgejo

O workflow manual pega a main oficial do Forgejo, aplica o patch do aviso de falha ao salvar o histórico e testa o resultado no Windows. Só o modo de publicação abre um PR. Não faz merge, não mexe na main do Forgejo e não publica releases.

1. No GitHub da CIATA, revise o PR de configuração. O workflow precisa estar na branch padrão para aparecer a opção Run workflow. A proposta mantém o patch em ops/forgejo/iptv-aviso-historico.patch no GitHub para evitar importar o histórico inteiro do Forgejo.
2. No repositório do IPTV no GitHub, configure o ambiente forgejo-pilot e restrinja-o à branch main. Defina FORGEJO_BOT_LOGIN como variável desse ambiente e CIATA_FORGEJO_TOKEN como secret do mesmo ambiente. Use uma conta técnica do Forgejo que possa abrir PRs no IPTV, sem direito de escrita direta na main, e use o menor escopo de repositório que funcionar. Não cole o segredo no chat.
3. Em Actions, selecione IPTV - Forgejo PR pilot e execute na main com publish desmarcado. Essa execução não usa o segredo nem envia PR.
4. Com os testes verdes, execute com publish marcado. O job de publicação trabalha só com o commit testado, sem executar o código da proposta. Confira o link no resumo.
5. Repita enquanto a main oficial não tiver mudado. O resumo deve apontar para o mesmo PR. Se a base avançar e já existir um PR para o tópico, ou se ele tiver sido fechado, o piloto para sem sobrescrever; revise manualmente.

O AGit ainda precisa ser validado na instância do Truta com a conta técnica. Se não funcionar, mantenha a validação e substitua a publicação por push a um fork com PR via API. Não ligue cron nem espelho de releases como parte deste piloto.

Referências: https://forgejo.org/docs/v17.0/user/git-cli/agit-support/ e https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow.
