# Continuar o GPS do PetCore — publicado, estado em 29/11/2026

Continue o projeto existente PetCore. O GPS para Táxi Dog e entregas de produtos **já está publicado e conferido na Hostinger**. Não recrie esse trabalho. Leia PROMPT-CHATGPT-GRATUITO.md, docs/TRACKING.md, docs/ANDROID.md e docs/evidence/GPS-LIVE-20261129.json. Um chat sem acesso ao computador precisa receber os arquivos de código necessários; nunca envie .env, senhas, tokens, chaves ou pastas privadas.

## Publicação comprovada

Endereço: https://petcore.tigertech.dev.br. Revisão de execução: **09dbaf55e9afd4045e3992b6bb4f47b02bf0ee22**. A aplicação e as três rotinas usam o volume petcore_gps_20261128 somente de leitura. Aplicação, PostgreSQL 18.7 e armazenamento privados ficam na Hostinger VPS 2162451. Não recriar Railway ou Neon. Beauty Barber compartilha a VPS e não deve ser alterado.

A migration 025_transport_tracking.sql foi aplicada após backup do banco e objetos; 24 migrations, 59 tabelas, privilégios restritos e conexão TLS conferidos. A cópia foi criada e verificada, mas não foi restaurada. A versão anterior está preservada para reversão. **Não execute, modifique ou publique api/sql/016_taxi_driver_accounts.sql; não mexa no arquivo NUL.**

Em 29/11 o ensaio pelo HTTPS publicado passou em **74 verificações**, com contas e coordenadas fictícias, incluindo autenticação, permissões, isolamento de empresas/motoristas, início explícito, envio e leitura da posição, compartilhamento público mínimo e revogação. Registros e sessões fictícios removidos. Sem GPS real, e-mail ou pagamento. API/banco saudáveis; Beauty Barber com três contêineres em execução, sem alterações.

Antes da publicação: 278 integrações (23 GPS e 6 privacidade incluídas), 45 unidades API, 40 web e 12 Java passaram; API/web compilados. Android lint sem erros/dez avisos, APK assinado v2/v3. Em 28/11 houve conferência visual fictícia em 390px e 1366px, mapa/atribuição/QR e estados encerrado/desatualizado, sem excesso horizontal. Não somar rodadas repetidas.

## Funcionamento aprovado

- Um único PetCore para vários pet shops. GPS opcional por empresa, **desativado por padrão**. O responsável ativa em Configurações → Localização e motoristas e vincula uma conta ao motorista da mesma empresa.
- Minhas viagens usa permissão transport_driver e mostra somente serviços atribuídos. A equipe atribui o motorista na viagem Táxi Dog ou entrega. A navegação exclusiva desse perfil é Viagens/Mais; os demais mantêm Hoje/Agenda/Clientes/Mais fixa.
- Leaflet/OpenStreetMap com atribuição. Google Maps abre a rota externamente. Não há cálculo de rota pelas ruas, distância ou previsão de chegada dentro do PetCore. Não contratar API paga sem orçamento aprovado.
- Captura somente depois de ação explícita durante serviço ativo. Mostrar atividade e Parar compartilhamento. No navegador, ocultar a página encerra a captura. No APK 1.0.3 há serviço nativo com notificação; **o funcionamento com tela apagada ainda precisa de teste físico**.
- A equipe gera link e QR temporários /acompanhar/<token> por serviço. A página pública só recebe posição, precisão, estado e atualização, sem contatos, endereços ou outras viagens. Não publicar tokens reais em documentos ou no chat.
- Última posição apenas, sem histórico do percurso. Sessão máxima de 12h; após 90s a posição fica marcada como desatualizada. Parada, conclusão, cancelamento e revogação limpam coordenadas e credenciais. Manutenção limpa metadados encerrados após 24h.
- Grants de captura vinculados ao login original; logout/troca de empresa e revogação invalidam o acesso correspondente. GPS não registra pagamento, não calcula tarifa e não conclui automaticamente etapas. Preservar custódia de pets, estoque, cobrança única e isolamento por empresa.

## APK e próxima validação

O arquivo **releases/PetCore-1.0.3.apk**, versão 1.0.3/código 4, está pronto para instalação por cima da versão anterior. SHA-256: 5c7673a451a2161defb9050022c6192a75942bec572eefcb2eb556d8912f3118. Mesmo certificado das versões anteriores; 1.0.2 preservado. Não gerar novo APK apenas por alterações remotas.

O usuário prefere testar no próprio celular, sem depuração USB. Orientar instalação e teste com cadastro de teste: login/formulário/exportação/foto; permissão negada e concedida; início e parada explícitos; notificação; tela apagada; Google Maps/alternância de aplicativo; perda e retorno da conexão; revogação. Não declarar esses resultados antes do relato real. Registrar em docs/evidence e atualizar os prompts se houver correção.

O módulo foi publicado e verificado no servidor; não confundir isso com validação física do GPS ou liberação comercial integral. Documentos continuam rascunhos, legal.published=false. Contratos e procedimentos jurídicos permanecem pendentes. Preserve Free30dias, mensal R$35, anual R$350, cachorro inteiro no login, fontes legíveis, posição dos avisos e navegação móvel fixa sem rodapé adicional.

Atualização documental de 29/11: a conferência principal da Hostinger foi concluída, mantendo acompanhamento dos acessos posteriores. Veja docs/REVISAO-HOSTINGER-20261129.md. Isso não encerra os demais fornecedores. O teste físico de segundo plano não bloqueia a gestão com tracking_enabled=false e sem anúncio dessa capacidade como validada. As correções das minutas estão locais; os textos salvos na VPS ainda precisam ser atualizados/revisados pelo fluxo próprio.
