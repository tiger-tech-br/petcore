# PetCore — gestão para pet shops

## Atualização de 29/11 — GPS publicado na Hostinger

O acompanhamento de Táxi Dog e entregas está publicado em https://petcore.tigertech.dev.br, revisão `09dbaf55e9afd4045e3992b6bb4f47b02bf0ee22`. Aplicação e três rotinas usam `petcore_gps_20261128` somente de leitura; banco com 59 tabelas e 24 migrations, sem a 016 separada. O ensaio HTTPS passou em 74 verificações com contas e coordenadas fictícias e limpeza confirmada. API/banco saudáveis; Beauty Barber preservado. Evidência: [GPS-LIVE-20261129.json](docs/evidence/GPS-LIVE-20261129.json).

O responsável ativa o recurso opcional em Configurações → Localização e motoristas, vincula uma conta ao motorista e atribui a viagem ou entrega. A captura exige início explícito pelo motorista. A equipe pode compartilhar link/QR temporário com o cliente. O mapa usa OpenStreetMap; o botão de rota abre o Google Maps externo. Não há cálculo de trajeto ou previsão de chegada dentro do PetCore.

O [APK 1.0.3](releases/PetCore-1.0.3.apk), código 4, está assinado com o mesmo certificado para instalar sobre a versão anterior. O teste físico de GPS com tela apagada, permissões e notificação continua pendente. Documentos jurídicos permanecem rascunhos; esta publicação não representa liberação comercial integral. Consulte [o guia de GPS](docs/TRACKING.md) e [o prompt de continuidade](PROMPT-CHATGPT-GRATUITO.md). Os registros datados abaixo são históricos quando divergirem deste estado.

## Atualização de 22/11 — entregas e catálogo publicados

A revisão `b6ababb505caf8af76592a0a5127c8d58ae4cbe3` foi publicada em https://petcore.tigertech.dev.br. Entregas opcionais recebem pedidos internos de WhatsApp/telefone e solicitações do catálogo público com link e QR próprios. O cliente escolhe produtos marcados para o catálogo; confirmar o pedido cria uma única comanda e baixa de estoque. As etapas são Preparando, Saiu para entrega, Entregue e Cancelado. Taxa fixa ou a combinar; recebimento registrado no Financeiro, sem cobrança on-line automática. Não há GPS/rotas nesta revisão; a ampliação para produtos e Táxi Dog está no prompt específico.

Passaram 45 testes da API, 24 do web e 247 integrações em banco isolado. Um ensaio pelo HTTPS publicado passou em 12 verificações, preservou a repetição sem duplicações e removeu os dados temporários; sem e-mail ou pagamento real. O banco tem 58 tabelas e 23 migrations, com 023/024 e sem 016. Aplicação e agendadores usam a nova versão; Beauty Barber preservado. APK 1.0.2 recebe a interface remota ao reabrir; não houve novo teste físico destas entregas. Os documentos jurídicos continuam rascunhos. Resultados detalhados em `docs/evidence/DELIVERY-RELEASE-20261122.json`.


## Atualização de 21/11 — uso simplificado e agendamento público preparado

A revisão `7b9a9990d617c788ee7cf7869cecfd306664e936` está publicada em <https://petcore.tigertech.dev.br>, com aplicação e agendadores atualizados. O banco tem **53 tabelas e 21 migrations**, incluindo 021/022 e excluindo a 016. Foram adicionados cadastro conjunto de cliente/pets, perfil “Só banho e tosa”, participação dos donos nos atendimentos, escolha automática de quem atende e link/QR com pedidos sujeitos à confirmação do pet shop. Os pedidos ficam em painel recolhível na Agenda. Veja o [guia rápido](docs/GUIA-RAPIDO-PETSHOP.md) e a [evidência](docs/evidence/SIMPLIFICACAO-AGENDAMENTO-20261121.json).

Passaram 45 testes da API, 22 do web e **197 integrações** (195 em banco separado da VPS e dois casos com exigência de loopback em PostgreSQL temporário). O teste pelo endereço publicado comprovou os novos fluxos e removeu os cadastros temporários. Antes da migration, foi criado backup cifrado e guardada cópia privada fora da VPS. Manutenção e lembretes terminaram com código zero após a atualização; a próxima cópia diária permanece às 03h de Brasília. O Beauty Barber foi preservado.

**Continuação de 21/11:** a revisão `bc1b48dc59c01d221b87b68a03ce969ea9549564` corrigiu encaixes e ativou o link público normal na empresa Demonstração 1, por solicitação do responsável. A ativação depende de empresa ativa, assinatura válida e preferências do pet shop. Os documentos permanecem `published=false`; isso não bloqueia a funcionalidade nem significa aprovação jurídica. Passaram 61 integrações e 24 testes web nesta correção. QR em canvas compatível com APK 1.0.2. Evidência: `docs/evidence/ENCAIXE-AGENDAMENTO-PUBLICO-20261121.json`.

Os estados abaixo são históricos quando divergirem desta atualização.


Continuação de 20/11: aplicação Hostinger na revisão **`34eb0847`**, com rascunhos de infraestrutura corrigidos e ainda não publicados; jobs preservados em `b89691af`. Recuperação de senha concluída com recebimento e login relatados pelo responsável, consumo do token e avanço da versão conferidos no banco e remoção do cadastro temporário. Saúde pública 200/banco OK. [Resultados e limites](docs/evidence/HOSTINGER-CONTINUATION-20261120.json), [serviços ativos e tarefas concluídas no painel](docs/HOSTINGER-PROJECTS.md). Os registros abaixo antecedem essa continuação.

Estado de 20/11/2026, após a migração: **aplicação, PostgreSQL 18.7 e armazenamento privado Versity estão na VPS Hostinger**, em [petcore.tigertech.dev.br](https://petcore.tigertech.dev.br). Banco com TLS/papel restrito, 50 tabelas e 19 migrations; APK **1.0.2/código 3** mantém o mesmo endereço. A revisão de API **`b89691af`** está implantada sobre a imagem base `acde9dde`, em volume somente de leitura. Passaram o ensaio público autenticado, URLs pré-assinadas, recuperação de uma foto fictícia com rejeição de chave incorreta/sobrescrita e restauração real de um backup novo em banco isolado. Manutenção, lembretes e backup diário às 03h de Brasília estão na VPS; o Resend continua como provedor externo de e-mail.

Os cinco serviços e os dois buckets do PetCore foram removidos do Railway; a leitura final do ambiente mostrou zero serviços, buckets e volumes, e o pedido de exclusão do projeto foi aceito. A confirmação final da lista de projetos ainda estava pendente neste registro. Outros sete projetos da conta Railway não foram alterados; isso **não encerra a assinatura da conta nem garante uma fatura total zerada**. O Neon foi preservado, mas já não é usado pela aplicação. As cópias cifradas históricas e a nova cópia estão também no computador; a continuidade dessa cópia externa é manual. **A migração técnica foi concluída; a liberação comercial não foi declarada**: documentos continuam `published=false` e contratos/procedimentos seguem em revisão. Consulte [a migração e suas evidências](docs/MIGRACAO-HOSTINGER-20261120.md) e [o checklist comercial](docs/COMMERCIAL-READINESS.md).

Os registros de preparação e publicação abaixo são históricos e foram substituídos pelo estado acima.

Preparação de 20/11/2026: [modelos inativos das rotinas da VPS](deploy/systemd/README.md) preparados para o corte. Nenhum agendamento foi instalado ou ativado nesta etapa. O responsável confirmou que ainda aguarda as respostas contratuais; não houve reenvio. A última implantação comprovada é a de 19/11 abaixo. [Checklist atual](docs/COMMERCIAL-READINESS.md).

Continuação de 19/11/2026: **Hostinger atualizada para `acde9dde`, saudável**, com correção da restauração e verificação Docker sem SQL; página, `/api/live` e `/api/health` conferidos por HTTPS. E-mail/fotos/jobs continuam desligados; Railway e banco de destino preservados. **APK 1.0.2/código 3** permanece o gerado e testado no celular pelo responsável em 15/11, sem nova versão. Guarda externa das chaves Android/backup concluída e recuperação a partir do Bitwarden EU verificada, com temporários removidos. Quatro consultas contratuais autorizadas foram aceitas para envio pelo Resend; entrega e respostas ainda pendentes. Documentos seguem `published=false` e fornecedores em revisão. [Evidências e limites da continuação](docs/REVISAO-20261119.md); registros anteriores abaixo são históricos.

Atualização de 14/11/2026: exportação completa assistida por empresa e recuperação de fotos implementadas, com 216 verificações aprovadas. Aplicação publicada na revisão `0a96d5f7455ec875ba879cd6c5e6f767b8b787d4`, HTTPS e assets conferidos; nova cópia restaurada em banco isolado com 50 tabelas e contagens verificadas. Documentos jurídicos continuam rascunhos. A migração paga foi descartada por custo; Railway e Neon atuais preservados. Consulte [a revisão atual e seus limites](docs/REVISAO-20261114.md), [exportação](docs/TENANT-EXPORT.md), [recuperação de fotos](docs/PHOTO-RECOVERY.md) e [preparação portátil inativa](deploy/README.md). Os registros anteriores abaixo são históricos.

Sistema SaaS multiempresa da Tiger Tech, em português, com interface responsiva e operação interna do pet shop. O destino ativo é [petcore.tigertech.dev.br](https://petcore.tigertech.dev.br), com aplicação, banco e arquivos na Hostinger desde 20/11. Este registro não declara prontidão comercial; os pontos restantes estão no registro de preparação.

O contexto para continuar no ChatGPT gratuito está em [PROMPT-CHATGPT-GRATUITO.md](PROMPT-CHATGPT-GRATUITO.md). O estado de entrega está em [COMMERCIAL-READINESS.md](docs/COMMERCIAL-READINESS.md).

## Histórico publicado — revisão de 13/11/2026

O código `640a96bd7dfabad6e2dde3eb3fa9147201046198` trata a perda de conexão ociosa PostgreSQL sem encerrar o processo nem registrar credenciais e acrescenta **Atualizar conversa** no suporte, preservando rascunho, situação selecionada e mensagens já carregadas em caso de erro. Passaram 169 verificações únicas (23 unitárias API, 128 integrações API e 18 web), builds e TypeScript completos; as telas locais de cliente/plataforma foram conferidas em 320/1280 px, sem excesso horizontal. Não houve nova migration, e-mail ou cobrança; a 016 continua excluída.

A implantação `f37f6790-5d72-43a5-b067-9090e62fe66f` terminou com **SUCCESS às 18h56min39s de Brasília**. Às 18h56min58s, página/saúde responderam 200 com banco OK, rotas privadas anônimas 401 e os novos assets corresponderam ao build local. A consulta final mostrou cinco serviços saudáveis e sem alterações pendentes; a nova API foi aplicada somente ao serviço principal. Detalhes, hashes, limites e pendências em [REVISAO-20261113.md](docs/REVISAO-20261113.md). Isso não declara o produto pronto para comercialização.

## Histórico de 12/11 e evidências operacionais de 13/11/2026

A publicação anterior usa o código `5f46abfd2b400f69e27ef0c7a9f88a8ba483cf11`, implantação `7a3cd43d-cdbb-4744-974d-51a3693d2ec2`, com SUCCESS em 12/11 às 20h59 de Brasília. Ela acrescentou avisos de suporte e assinatura, sino da plataforma e links autenticados para o chamado. Na publicação, página e saúde responderam 200, banco OK, rotas privadas anônimas 401 e assets `index-w4rXGUSS.js`/`index-DyZcqTWU.css` idênticos ao build local por SHA-256. Passaram 168 verificações únicas nessa rodada: 23 unitárias API, 127 integrações API e 18 web. A estrutura aplicada na homologação e no banco original de testes inclui **001–015 e 017**. A migration **016 não foi incluída**: é trabalho separado de contas de motoristas, sem GPS ativado.

O teste de e-mail de 12/11 sofreu adiamentos `451 4.7.0` do Outlook/Office e depois apareceu como Delivered no Resend em 13/11, com horário exibido de 10h30. Um único novo teste autorizado em 13/11 foi recebido, conforme confirmação do usuário por volta de 18h35; a pasta não foi informada. SPF TXT/MX e DKIM estavam Verified na consulta ao Resend de 12/11; Forge opcional pendente não foi identificado como causa do atraso. Nenhum DNS foi alterado. Ver [EMAIL.md](docs/EMAIL.md) e [SUPPORT-EMAILS.md](docs/SUPPORT-EMAILS.md).

O backup de 13/11 terminou com sucesso às 03h05 de Brasília, em armazenamento privado: registro `c1a1abe7-6f14-4548-9dc5-53c33d1639b6`, 186.193 bytes. Sua restauração ainda não foi verificada (`restorationVerified:false`); isso não apaga o ensaio histórico de restauração de outra cópia. Não houve novo ensaio de restauração nesta conferência.

Os cinco serviços estavam saudáveis no retrato do rollout anterior. A inspeção de 13/11 identificou um encerramento da aplicação às 13h46 por erro em conexão ociosa do pool PostgreSQL sem tratamento; a correção foi validada e publicada na revisão de 13/11 acima. Uma resposta de saúde instantânea e o estado SUCCESS não comprovam ausência de todas as falhas futuras. Documentos jurídicos, procedimentos de retenção/recuperação e homologação comercial permanecem pendentes. Os registros das revisões anteriores abaixo são históricos.

## Revisão de Táxi Dog e fontes desktop (11/11/2026)

O Táxi Dog é opcional por pet shop, com preço em Serviços, motoristas, horários separados para busca/entrega e taxa importada uma vez na comanda. Não coleta GPS. O retorno do pet é preservado quando um banho é cancelado após chegada registrada; o Financeiro permite cobrar somente o transporte realizado nesse caso. Endereços são incluídos na exportação verificada e desidentificados pelo fluxo de privacidade, que protege entregas ainda pendentes. Consulte [TAXI-DOG.md](docs/TAXI-DOG.md).

No desktop, textos principais, campos, ações e tabelas usam 16 px e textos secundários, pelo menos 14 px, preservando títulos e preços maiores. A revisão foi conferida em 1024/1366 px; o APK mantém seu ajuste próprio. Compilação e 152 verificações locais passaram (20 unitárias API, 94 integrações existentes, 20 integrações de transporte e 18 web). Publicação conferida em 11/11/2026 às 19h41 de Brasília: commit `dd90bd405d67fb353704189bed2d27d8282eb67e`, implantação `2753295b-8d14-4883-910a-c09fc784f329` com SUCCESS. Página e saúde responderam 200, com `{ok:true,database:true}`; sessão e opções de transporte anônimas retornaram 401. Os assets `index-BoZ2FMKK.js` e `index-DyZcqTWU.css` corresponderam ao build local por SHA-256. Os cinco serviços estavam sem problemas, falhas recentes ou alterações pendentes. Migrations 001–015 foram conferidas na homologação e no banco original; o recurso permaneceu desativado e sem reservas fictícias em ambos. Não houve teste em aparelho nesta rodada; são mudanças remotas para o APK existente.

## Revisão anterior — legibilidade e datas (10/11/2026)

O ajuste de tipografia exclusivo do APK estabelece corpo de pelo menos 16 px e textos secundários de pelo menos 14 px, preservando os textos comerciais de 18 px, títulos e preços maiores. Os gráficos adaptam o `viewBox` à largura disponível para manter letras com 14 px reais. Cabeçalhos e abas de relatórios quebram em linhas nas telas pequenas. A navegação inferior fixa permanece a mesma, sem rodapé adicional; os avisos gerais mantêm posição e comportamento, e o cachorro aparece inteiro no login.

Novo agendamento, consulta de disponibilidade, reagendamento, antecipação e encaixe efetivo da lista de espera exigem um instante futuro, considerando o fuso da empresa e o relógio do servidor. Agenda passada, histórico e atualização de situação continuam disponíveis para consulta e operação dos atendimentos existentes. As sugestões partem do dia atual ou do dia futuro escolhido; exemplos e testes não devem depender de datas fixas que envelheçam.

Nesta rodada passaram 20 testes unitários e 94 de integração da API, 13 testes unitários web da ponte Android/checkout e 5 testes unitários de datas. O ensaio local de 16 telas com dados fictícios em 320/360 px, incluindo ficha do CRM, conversa de suporte e formulário, não encontrou texto renderizado menor que 14 px nem excesso horizontal em 320 px. O gráfico conferido tinha largura e `viewBox` de 239, com rótulos de 14 px; a agenda rejeitou uma data passada e aceitou o dia seguinte. A revisão foi publicada em 10/11/2026 às 20h17 de Brasília: commit `487a2c7e5d9e3cb0eb50ee8acb75f36d032e6b7b`, implantação `bbcbd890-396e-4b85-8a62-3bea6354fa88` com SUCCESS. Página e saúde responderam 200, com `{ok:true,database:true}`, e sessão anônima 401. Os assets `index-DFetYG3I.js` e `index-8AEDuFNp.css` corresponderam ao build local por SHA-256. Os cinco serviços estavam sem problemas, falhas recentes ou alterações pendentes. Não houve teste em aparelho. As mudanças de interface/API chegam remotamente ao APK 1.0.1 após a publicação, sem gerar outro APK. Os registros anteriores abaixo continuam históricos.

## O que já existe

| Área | Comportamento implementado |
|---|---|
| Acesso e empresas | Login, sessão no PostgreSQL, senhas Argon2id, recuperação por provedor configurado, convites e permissões por empresa |
| Cadastros e agenda | Clientes/tutores, pets, serviços, profissionais, jornada, pausas, folgas, agenda, reagendamento, antecipação, faltas e histórico |
| Lista de espera | Registro, sugestões de vaga e encaixe transacional |
| Táxi Dog | Transporte opcional ligado ao atendimento, com motoristas e horários próprios; consulte [o guia](docs/TAXI-DOG.md) |
| CRM | Carteira dos tutores existentes, segmentos de inatividade, ficha, contatos manuais e tarefas de retorno |
| Produtos e estoque | Cadastro, preço/custo, mínimo, movimentos e histórico; controle de saldo e concorrência |
| Financeiro | Vendas/comandas internas de produtos e serviços, recebimentos parciais, despesas e caixa com fechamento |
| Relatórios | Indicadores, gráficos e exportação CSV a partir dos registros da empresa |
| Plano e assinatura | Free de 30 dias, Mensal de R$ 35 e Anual de R$ 350; validade, suspensão e conciliação manual |
| Suporte | Chamados e respostas entre o pet shop e a plataforma |
| Privacidade | Pedidos de titulares, verificação de identidade, exportação, anonimização e auditoria |
| Operação | Migrations controladas, manutenção, fotos em armazenamento privado e scripts de backup criptografado/restauração |

Produtos e estoque servem ao balcão e ao consumo interno. O Táxi Dog organiza a busca e a entrega de pets vinculadas aos atendimentos. Não há loja virtual, compras públicas, entrega de produtos ou acompanhamento de pedidos de comércio eletrônico.

Uma venda aberta ou um serviço agendado não é dinheiro recebido. O Financeiro registra recebimentos informados pela equipe; não precisa acessar a conta bancária do pet shop. Não há integração bancária, emissão fiscal ou captura de cartão no PetCore.

## Primeiros passos e aparência

O responsável recebe um guia: cadastrar serviços; cadastrar o profissional e configurar sua jornada/serviços; cadastrar cliente e pet; agendar; registrar um recebimento. Quando falta um cadastro necessário, a interface explica a dependência e oferece um atalho a quem tem permissão. Funcionários sem essa permissão recebem orientação para procurar o responsável.

Preserve o visual oficial das referências `pet-core-login.png` e `painel-petcore.png`: azul-marinho, turquesa, fundos claros, marca com pata/coração e o mesmo cachorro em `web/public/images/petcore-dog.png`. No login móvel, ele deve aparecer inteiro, incluindo as patas, com conteúdo centralizado e espaçamento.

Os formulários usam `FormDialog`: tela inteira até 780 px e modal centralizado no computador, sem formulários escondidos abaixo das listas. Foco, fechamento e rolagem do fundo são controlados. **Os avisos gerais de sucesso e erro mantêm a posição e o comportamento originais**, conforme pedido do usuário.

As correções móveis desta revisão organizam as ações do atendimento em uma grade com botões de pelo menos 48 px, sem palavras partidas por letra. O guia inicial e os cartões de resumo usam corpo de 16 px e textos secundários de pelo menos 14 px. Os cadastros passam a ser cartões com rótulos no celular: nome, telefone, e-mail e ações ficam disponíveis, inclusive endereços longos, sem rolagem lateral nem conteúdo escondido. `web/src/styles/_mobile-usability.scss`, importado após os ajustes Android, aplica essas correções ao navegador móvel e ao APK. A explicação longa de funcionamento do PagBank foi retirada da página de assinatura.

Na revisão de 10/11/2026, Hoje mantém os indicadores sem excesso horizontal, Próximo passo usa 18 px e os rótulos usam 16 px com quebra normal. A assinatura usa 18 px nos textos principais e 16 px nos secundários. Hoje/Agenda/Clientes/Mais formam a barra de navegação inferior fixa, inclusive no modo Android em paisagem. O ensaio local conferiu Hoje em 320 × 568 e 360 × 800, assinatura em 320 px e navegação em 844 × 390; não foi um teste em aparelho. Esses ajustes web estão publicados na revisão conferida acima.

## Aplicativo Android

O APK release assinado atual é **PetCore 1.0.2**, código **3**, gerado em **15/11/2026** em `releases/PetCore-1.0.2.apk`, para Android **8.0 ou superior**. Abre a homologação Hostinger em `https://petcore.tigertech.dev.br` e precisa de internet. O modo Android tem textos maiores, áreas de toque ampliadas, espaçamento e formulários responsivos; preserva o cachorro inteiro no login e os avisos existentes. Fotos e exportações CSV/JSON usam os seletores do Android, e o botão Voltar fecha primeiro formulários e menus. O uso desses recursos depende da configuração do ambiente remoto.

A geração 1.0.2 passou em **7 testes Java**, build release offline e verificação da assinatura v2/v3; `lintRelease` terminou com **zero erros e 9 avisos**. O arquivo tem **1.756.814 bytes**, SHA-256 `1cb4c76e063e0a0f828ee72b2aa8041d55855b1e523485a4a8a4b55071ab1dc0`, e conserva o certificado das versões anteriores, preservadas em `releases/`. O responsável confirmou em 15/11 instalação, abertura, login, abertura/fechamento de agendamento e exportação de relatório no celular. É relato do usuário, sem teste físico do agente; não valida e-mail, fotos ou jobs da Hostinger. A guarda externa da chave privada foi verificada em 19/11 a partir do Bitwarden EU, preservando os originais. Instruções e limites em [ANDROID.md](docs/ANDROID.md).

O portfólio planejado tem um SaaS por área: pet shop, barbearia, prontuário e salão de beleza. Melhorias para pet shops, incluindo Táxi Dog, pertencem ao mesmo PetCore.

## Planos e cobrança

- **Plano Free:** experiência de 30 dias; não é gratuito permanente. Vem selecionado no modal do primeiro acesso do responsável. O relógio começa quando ele confirma o Free.
- **Plano Mensal:** R$ 35.
- **Plano Anual:** R$ 350.

É possível escolher um plano pago imediatamente, sem aguardar o teste. **Assinar agora** solicita autorização à API e abre o endereço de checkout retornado por ela; se a abertura for bloqueada, oferece um link para continuar. O pagamento acontece no PagBank. Escolher um plano ou voltar do checkout não comprova pagamento e não ativa acesso pago. A plataforma confere o recebimento no PagBank e registra a conciliação.

A conta atual é PagBank PF. Este fluxo usa links recorrentes hospedados e não precisa de token de produção da API de assinaturas. Os links atuais foram conferidos, sem compra: [PetCore Mensal — R$ 35](https://pag.ae/82jFKCTjo) e [PetCore Anual — R$ 350](https://pag.ae/82jFLbrjr). A revisão dos planos está aprovada no cadastro. Os links antigos de “sistema de demandas” não devem ser reutilizados. Por solicitação do usuário, a disponibilidade do checkout revisado não depende de `legal.published`; isso não publica documentos nem resolve a revisão jurídica pendente para a oferta comercial.

O botão vermelho **Cancelar assinatura** abre uma confirmação com a ação **Confirmar pedido**, que registra um pedido de suporte. Na conta PF atual, o vendedor precisa cancelar a recorrência real no painel do PagBank e depois confirmar esse fato na operação da plataforma, com senha, referência e motivo. A confirmação confere o período pago esperado para recusar um formulário antigo após um novo recebimento. Ela registra a data de cancelamento da renovação, resolve os pedidos de cancelamento anteriores daquele ciclo e preserva o acesso já pago. Só depois disso outro checkout pode ser liberado; o plano do período pago muda apenas quando o novo recebimento for conciliado. O PetCore não informa cancelamento automático que não tenha ocorrido no provedor.

O início de checkout fica registrado de forma persistente por empresa em `pending_checkout_at`, para impedir novas tentativas que possam criar recorrências paralelas. Fechar a janela ou recarregar a tela não libera outra assinatura. A recuperação manual de uma tentativa abandonada exige conferência no PagBank, reautenticação e registro da justificativa; não se deve remover a trava por suposição ou pelo tempo decorrido. O procedimento está em [OPERACAO.md](docs/OPERACAO.md).

O Free termina no vencimento, sem os dias de tolerância dos planos pagos. O vencimento bloqueia alterações, preservando consulta, assinatura, suporte e os canais próprios de privacidade. Documentos jurídicos publicados exigem aceite explícito da versão atual.

## Tecnologia e execução local

React 19, TypeScript, Vite e SCSS na interface; Node.js 22.12+, Express 5 e PostgreSQL na API. Sessões ficam no banco; os dados operacionais não ficam em `localStorage`. A imagem inclui clientes PostgreSQL 18 para backup e restauração.

1. Instale Node.js compatível e PostgreSQL local; `compose.yml` é uma alternativa com Docker.
2. Execute `npm ci` na raiz.
3. Copie `.env.example` para `.env` somente se ainda não existir. Defina conexão, senha e segredo de sessão privados.
4. Execute `npm run db:migrate`.
5. Somente em desenvolvimento, configure os valores `SEED_*` e execute `npm run db:seed` para criar a plataforma e empresas demonstrativas.
6. Execute `npm run dev` e abra `http://localhost:5173`.

Não execute seed em bases com clientes reais. Nunca envie `.env`, senhas, tokens ou conexões com senha ao repositório ou ao chat.

Para celular na mesma rede, mantenha `APP_ORIGIN=http://localhost:5173` e adicione o endereço Network real do Vite em `APP_ALLOWED_ORIGINS`. Reinicie a API após mudar as variáveis. Não use `*`; preserve o cabeçalho `X-PetCore-Request`.

## Testes e evidências locais

```powershell
npm run build
npm run test:unit -w api
npm run db:migrate -w api -- --test
npm run test:integration -w api
```

Integrações exigem `TEST_DATABASE_URL` de banco exclusivo terminado em `_test`, sem usar `DATABASE_URL` como alternativa. A suíte comercial altera configurações globais desse banco durante o teste e as restaura; não execute duas cópias dessa suíte no mesmo banco ao mesmo tempo.

Evidências registradas nesta preparação:

- Entrega 1.0.2 em 15/11: **7 testes Java**, lint sem erros e com 9 avisos, build offline e assinatura v2/v3 aprovados. O responsável confirmou no celular os passos descritos acima; sem teste físico executado pelo agente.
- Revisão anterior: **25 testes comerciais de integração** aprovados em PostgreSQL isolado novo com migrations **001–014**, **13 testes unitários web** aprovados (ponte Android e checkout), compilação de API/interface aprovada. Não são uma nova rodada da entrega 1.0.1.
- Ensaio anterior com componentes reais e dados fictícios locais: ações de atendimento em 360 px organizadas em grade; clientes em 320/360 px sem excesso horizontal, com fonte de 16 px; guia/resumos com corpo de 16 px e secundários de 14 px. O checkout anual capturou o destino correto, sem abrir o provedor; pedido de cancelamento e confirmação fictícia do operador preservaram a data Pago até. Não houve cobrança nem cancelamento real no PagBank.
- Rodada completa anterior de 103 testes aprovada: 18 unitários e 85 de integração, incluindo comercial 19/19, autenticação 11/11, lembretes 8/8 e regressões de upload. Esses números não representam uma nova rodada das correções de checkout e interface descritas acima.
- Restauração local de backup criptografado conferiu 46 tabelas, contagens e proteções contra chave incorreta, destino ocupado e uso da origem. O ensaio não inclui as fotos.
- Compilação da revisão publicada aprovada. Cadastro de serviço, profissional/jornada, cliente, pet e agendamento percorridos com dados fictícios. Agenda com novos espaçamentos conferida em computador/celular; após agendar, a data resultante fica visível.
- Ensaio HTTPS anterior com 12 verificações aprovado na revisão `434a341f`: sessão segura, configuração de recuperação sem envio, Free, origens, isolamento, permissões mínimas, fotos privadas, substituição/exclusão, exportação e anonimização. Todos os registros e objetos fictícios desse ensaio foram removidos.
- Recuperação invalida também os links anteriores da mesma conta. Os lembretes preservam a autorização em edições parciais e usam ordem sequencial dos eventos de consentimento. Os testes usam provedor simulado, sem e-mails reais.

Construção Docker, HTTPS e controles remotos de fotos já tiveram conferência. Isso não comprova adequação jurídica nem entrega regular de e-mails na Caixa de Entrada.

## Fotos, e-mails e privacidade

As evidências remotas de fotos/e-mail a seguir são do Railway e das datas indicadas. Na Hostinger, esses serviços e os jobs estavam desligados na conferência de 15/11; a validação e a transferência no destino final continuam pendentes.

Fotos dependem de `OBJECT_STORAGE_*`. A API normaliza a imagem, remove metadados e fornece leitura temporária autorizada. Upload real, recusa de leitura anônima e exclusão foram conferidos. A retenção de versões e a recuperação dos objetos continuam sendo procedimentos próprios do armazenamento.

Recuperação usa `EMAIL_PROVIDER=resend`, `EMAIL_API_KEY` e `EMAIL_FROM`, aplicadas na revisão `434a341f` e conferidas sem mensagem real. Lembretes usam outro processo, `RESEND_*` e duas liberações explícitas. O serviço está ativo a cada cinco minutos, com até 20 mensagens por execução e 10s por envio. A primeira execução não encontrou lembretes autorizados devidos. Somente tutores com autorização registrada podem receber; contatos do CRM não disparam mensagens nem concedem consentimento.

O teste inicial mais antigo foi confirmado na pasta Spam. Em 13/11, o teste de avisos de 12/11 já constava como Delivered no Resend e um novo teste autorizado teve recebimento confirmado pelo usuário, sem indicação de pasta. SPF TXT/MX e DKIM estavam Verified na consulta de 12/11. Isso não garante entrega futura na Caixa de Entrada nem substitui o teste de recuperação de senha de ponta a ponta. O diagnóstico e as verificações restantes estão em [EMAIL.md](docs/EMAIL.md).

Suporte e solicitações sobre dados pessoais: **tigertechbr@outlook.com**. O canal de contato não substitui um remetente validado no provedor de e-mail.

A identidade e o endereço foram informados: **José Andrey Pereira Lisboa**, pessoa física, marca **Tiger Tech — Sites, Sistemas e Soluções Digitais**, Rua Brasílio Machado, 404, Santo André/SP, CEP 09060-700. Domínio institucional e remetente: `tigertech.dev.br`. Não foi informado CNPJ. A implementação de privacidade não é certificação de conformidade: revisão/publicação jurídica, fornecedores, retenção e procedimentos operacionais ainda precisam de aprovação. Veja [PRIVACIDADE-LGPD.md](docs/PRIVACIDADE-LGPD.md) e [LEGAL-DRAFTS.md](docs/LEGAL-DRAFTS.md).

## Histórico do Railway e recuperação

O ambiente de homologação usa o Neon e destinos privados separados para fotos e backups. Migrations **001–015 e 017** estão aplicadas na homologação e no banco original, confirmado como somente testes; a **016 separada não está incluída**. A migration 014 foi aplicada pelo pré-deploy da implantação `2f176aca-c7b5-47a8-9ac1-8a95e9c445d4` e pelo comando de migration no original. A cópia de preservação anterior `br-quiet-mountain-b62dyl9j` permanece registrada. Não use seed ou testes destrutivos quando houver dados reais.

O serviço usa Dockerfile e configurações diretas no Railway para início, migrations e health check. Não depende de `railway.json` ou `railway.toml`. Não é necessário instalar outro PostgreSQL no Railway: o banco permanece no Neon.

A manutenção a cada 15 minutos e o backup diário às 03h de Brasília já tiveram execução confirmada. O backup cifra dump e manifesto com AES-256-GCM antes do envio a um bucket separado. Uma restauração remota conferiu 46 tabelas e registrou o backup de prefixo `ff3dc3a4` como `verified`. O dump não inclui fotos. Alertas, retenção, guarda externa da chave e recuperação dos objetos exigem acompanhamento próprio.

Procedimentos: [RAILWAY.md](docs/RAILWAY.md) e [OPERACAO.md](docs/OPERACAO.md).

## Principais arquivos

- `api/src/authRoutes.ts`, `dataRoutes.ts`, `calendarRoutes.ts`: acesso, cadastros e agenda.
- `api/src/crmRoutes.ts`, `businessRoutes.ts`, `privacyRoutes.ts`, `commercialRoutes.ts`: módulos de relacionamento, operação, privacidade e plataforma.
- `api/sql/`: migrations aditivas; não altere arquivos já aplicados.
- `api/scripts/migrate.mjs`, `backup.mjs`, `restore-check.mjs`: implantação e recuperação.
- `web/src/CrmPage.tsx`, `InventoryPage.tsx`, `FinancePage.tsx`, `ReportsPage.tsx`, `PrivacyPage.tsx`, `CommercialPages.tsx`: módulos da interface.
- `web/src/FirstSteps.tsx`, `FormDialog.tsx`, `DataPage.tsx`, `CalendarPage.tsx`: orientação e formulários responsivos.

O isolamento usa autorização na API, filtros por empresa, transações e FKs compostas. Não há RLS habilitado. Preservar essas garantias exige testar cada rota nova; uma compilação aprovada não substitui essa verificação.
