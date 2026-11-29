# Localização do motorista — Táxi Dog e entregas

Estado conferido em **29/11/2026**: GPS publicado na Hostinger em https://petcore.tigertech.dev.br, revisão `09dbaf55e9afd4045e3992b6bb4f47b02bf0ee22`. Aplicação e três agendadores usam o volume `petcore_gps_20261128` somente de leitura. A migration 025 foi aplicada; o banco tem **59 tabelas e 24 migrations**, sem a 016 separada. O recurso continua desativado por padrão em cada empresa. O teste físico de GPS no APK ainda está pendente. Evidência: [GPS-LIVE-20261129.json](evidence/GPS-LIVE-20261129.json).

## Uso pelo pet shop

1. Em Configurações, abra **Localização e motoristas**. Informe o endereço do pet shop e ative o acompanhamento. Coordenadas do estabelecimento são opcionais e devem corresponder a um ponto confirmado; o sistema não adivinha coordenadas a partir do endereço.
2. Cadastre o motorista ou aproveite um cadastro existente. Vincule uma conta da mesma empresa. Na equipe, conceda **Área do motorista: somente suas viagens e localização**. Para um acesso exclusivo de motorista, retire permissões administrativas desnecessárias.
3. Atribua o motorista ao trecho de Táxi Dog ou à entrega de produtos. A mesma pessoa não pode sair simultaneamente em dois serviços.
4. O motorista entra com a própria conta, abre **Minhas viagens**, avança a etapa e escolhe **Iniciar compartilhamento**. Ele confirma que a equipe e o cliente com link poderão ver sua posição e autoriza a localização no aparelho.
5. Na viagem ou entrega, a equipe abre o acompanhamento. **Gerar link de acompanhamento** oferece um link temporário e QR Code. Compartilhe somente com o cliente daquele serviço; qualquer pessoa que receber esse link poderá acompanhar enquanto ele for válido. Gerar outro link invalida o anterior.
6. A localização é encerrada quando o motorista para ou o serviço termina/cancela. A posição não confirma automaticamente que um pet foi recolhido ou entregue. As etapas continuam sendo registradas pelas pessoas responsáveis.

O GPS é opcional. Pet shops sem transporte podem continuar com o cadastro e a agenda simples. Ativar o GPS não muda preços, duração do banho, estoque, recebimentos ou as regras de custódia do pet.

## Navegador e APK

No navegador, a página deve permanecer aberta e visível. Ocultar a página encerra a captura e exige novo início explícito ao voltar. Navegar dentro do PetCore mantém um aviso de atividade com ação **Parar compartilhamento**. Sair da conta ou trocar de empresa encerra o compartilhamento.

O APK 1.0.2 não tem serviço de GPS. A atualização 1.0.3 acrescenta essa capacidade nativa, com início pela tela visível, permissão de localização e notificação persistente com ação para parar. A captura não deve reiniciar sozinha após reiniciar o aparelho ou encerrar o serviço. Compilação e testes automatizados não comprovam funcionamento com tela apagada em um aparelho real. O arquivo assinado já está em releases/PetCore-1.0.3.apk; consultar os resultados de geração em ANDROID.md.

## Mapas e rotas aprovados

O mapa usa Leaflet e os tiles públicos do OpenStreetMap, com atribuição visível. O provedor recebe a região aproximada mostrada, além dos dados normais de uma conexão. O Referer enviado às imagens contém somente a origem, sem o token do link. Não fazer download de mapas para uso offline, pré-carregamento em massa ou remover a atribuição.

**Abrir rota no Google Maps** abre uma navegação externa para o destino da etapa. O Google Maps calcula a rota e pode usar a localização autorizada pelo próprio usuário. O PetCore não contratou API de rotas e não apresenta distância, tempo previsto ou um trajeto pelas ruas no mapa interno. Não desenhar uma linha reta e chamá-la de rota.

O mapa depende de internet e da disponibilidade do provedor. A posição tem data/hora e precisão aproximada. Mais de 90 segundos sem captura ou recebimento recente é identificado como desatualizado, mesmo que a consulta HTTP tenha acabado de responder. Não confundir última posição com localização atual.

## Acesso e retenção

O servidor revalida empresa, assinatura, permissão, motorista, usuário, atribuição, sessão e estado do serviço. Um link público contém um identificador imprevisível limitado a uma única sessão e não dá acesso a contatos, endereços, conta, outras entregas ou viagens. Tokens de envio ficam em memória no aparelho e não são inseridos em URLs ou auditorias.

Cada sessão dura no máximo 12 horas. Só a última posição é armazenada, sem histórico de percurso. Encerramento limpa coordenadas e credenciais de envio/consulta. Reatribuição, retirada de acesso, troca de senha e desligamento do recurso também impedem consultas ou novos envios autorizados anteriormente. A rotina de manutenção limpa dados vencidos e apaga metadados encerrados após 24 horas. Não aumentar a retenção sem uma necessidade definida.

A exportação privada da empresa inclui os dados operacionais, sem hashes reutilizáveis de acesso. A exportação do tutor omite a localização do motorista. A anonimização verifica transportes ativos e limpa as sessões vinculadas ao serviço encerrado. Os documentos jurídicos continuam rascunhos; este recurso exige que finalidades, fornecedores e procedimentos sejam considerados na revisão já pendente.

## Implantação concluída e validação

A publicação foi precedida pelo backup `47fc8f3e-7d0c-4439-9d91-8e038c4e3013`, com objetos incluídos e registros anteriores preservados. A criação foi conferida; **este snapshot não foi restaurado**. A migration `025_transport_tracking.sql` tem SHA-256 `67bb041007e2709cd07788f3c2f02d9b0dfb618db74db6adce13834e7e676228`; conexão TLS e privilégios restritos de runtime foram conferidos. A 016 e o arquivo NUL ficaram fora desta entrega.

Em 29/11, o ensaio no HTTPS publicado passou em **74 verificações**, com contas e coordenadas fictícias, incluindo autenticação, permissões, isolamento, envio, consulta pública e revogação. A limpeza dos registros temporários foi confirmada. Saúde: `{ok:true,database:true}`; interface publicada com `index-DeGRF1-3.js` e `index-CQtJXJBt.css`. App/proxy e três rotinas estavam em execução; Beauty Barber preservado. Nenhum e-mail, pagamento ou localização real foi usado no ensaio. Consulte [a evidência pública](evidence/GPS-LIVE-20261129.json).

Validação final: **278/278 integrações** em PostgreSQL 18.7 isolado, incluindo **23 casos de GPS e 6 de privacidade**; **45 unidades API**, **40 web** e **12 Java**, todos aprovados. API/web compilaram e o APK 1.0.3 foi assinado com o certificado existente. O lint Android terminou com zero erros e dez avisos. Esses testes locais não usaram a VPS, localização real, mensagem ou pagamento; o ensaio publicado de 29/11 está registrado separadamente acima. A primeira conferência visual ficou bloqueada em 27/11. Em 28/11, o IAB voltou: foram conferidos motorista, preferências, QR e mapa público com dados fictícios em 390 e 1366 px; sem excesso horizontal. Botões de ação de 48 px, texto de ações de 16 px e rótulos de preferências de 17 px. Viagens/Mais ficam fixos, em duas colunas e com seleção ativa. A publicação foi conferida em 29/11; o teste físico de GPS continua pendente.

No aparelho, testar com um cadastro fictício: início explícito, permissão negada/concedida, notificação, tela apagada, outro aplicativo, perda de conexão, retorno de rede, Parar pela notificação, encerramento da viagem e revogação do link. Verificar também login, Voltar, fotos e exportação existentes. Não declarar segundo plano validado apenas por build ou captura de tela.

Referências: [política dos tiles OpenStreetMap](https://operations.osmfoundation.org/policies/tiles/), [Leaflet 1.9.4](https://leafletjs.com/reference-1.9.4.html), [Google Maps URLs](https://developers.google.com/maps/documentation/urls/get-started).
