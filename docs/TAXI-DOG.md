# Táxi Dog no PetCore

## Atualização de 29/11 — GPS publicado e conferido

A revisão `09dbaf55e9afd4045e3992b6bb4f47b02bf0ee22` está publicada em https://petcore.tigertech.dev.br. Aplicação e os três agendadores usam o volume `petcore_gps_20261128` em montagens somente de leitura; app/proxy e rotinas foram encontrados em execução. O banco tem **59 tabelas e 24 migrations**, incluindo `025_transport_tracking.sql` e excluindo a 016 separada. O backup anterior à migration inclui objetos; sua restauração não foi testada nesta rodada.

O ensaio HTTPS publicado passou em **74 verificações**, com contas e coordenadas fictícias: autenticação, permissões, isolamento, início e envio da posição, consulta pública limitada, parada, revogação no encerramento e invalidação dos cookies no logout. A limpeza dos cadastros temporários foi confirmada; nenhum e-mail, cobrança ou GPS real foi usado. A saúde respondeu `{ok:true,database:true}`. Os três contêineres do Beauty Barber continuam em execução e não foram alterados. Evidência: [GPS-LIVE-20261129.json](evidence/GPS-LIVE-20261129.json).

O GPS de Táxi Dog e entregas é opcional por empresa e continua **desativado por padrão**. O responsável ativa em Configurações → Localização e motoristas, vincula a conta do motorista e atribui as viagens; a captura depende de início explícito pelo motorista. Há mapa OpenStreetMap e link/QR temporários para o cliente; o botão de rota abre o Google Maps externo, sem cálculo de trajeto ou previsão de chegada dentro do PetCore.

O APK **1.0.3/código 4** está assinado com o mesmo certificado e pronto para instalação sobre a versão anterior. **O teste físico de GPS, permissões, notificação, tela apagada e retorno da rede continua pendente**; não confundir o ensaio do servidor com esse teste. Documentos continuam `published=false`, sem aprovação jurídica ou liberação comercial por este registro. Consulte [TRACKING.md](TRACKING.md) e [ANDROID.md](ANDROID.md).

As atualizações datadas abaixo são históricas quando divergirem deste estado.

O transporte é um recurso opcional da mesma empresa no PetCore. A configuração começa desativada: nenhum pet shop recebe corridas, motoristas ou valores fictícios automaticamente. O módulo organiza o transporte de pets relacionado a um atendimento; não é uma loja virtual nem um sistema de entrega de produtos.

## Preparação

1. O responsável ativa o Táxi Dog em Configurações, na configuração de atendimento.
2. Em Serviços, cadastra um serviço do tipo Táxi Dog, com preço e modalidade: busca, entrega ou busca e entrega. O transporte não acrescenta minutos à agenda do banhista ou tosador.
3. No Táxi Dog, cadastra os motoristas e mantém os contatos atualizados.
4. Funcionários que organizam as viagens precisam da permissão Táxi Dog. Essa permissão deve ser concedida somente a quem necessita consultar endereços e contatos para a operação.

## Reserva junto com o atendimento

Em Novo agendamento, selecione os serviços de banho/tosa e um horário disponível; o sistema define quem atende conforme habilitação e disponibilidade. Ao solicitar Táxi Dog, escolha o serviço de transporte, endereço, referência, observações e motorista/intervalo para cada trecho solicitado.

A busca deve terminar até o começo do atendimento. A entrega deve começar após o término previsto do atendimento. Os intervalos são verificados na agenda própria dos motoristas, com proteção contra reservas simultâneas. Datas novas são futuras e interpretadas no fuso do pet shop.

A reserva do atendimento e a reserva dos trechos são feitas na mesma transação. Se o motorista já estiver ocupado ou algum dado for inválido, a operação não deixa metade da reserva gravada.

Antes de iniciar o transporte, a equipe pode ajustar a reserva pelo atendimento. Um reagendamento também precisa manter os trechos compatíveis com o novo horário. Após iniciar o transporte, acompanhe as etapas; não substitua a reserva por outra enquanto o pet estiver em trânsito.

## Acompanhamento

O controle registra as etapas informadas pela equipe. Na busca: agendado, a caminho da busca, pet recolhido e chegada ao pet shop. Na entrega: agendado, saída com o pet e entrega ao tutor. O histórico continua ligado ao atendimento.

O banho só começa depois da chegada ou do cancelamento explícito da busca, quando o tutor traz o pet por conta própria. A entrega depende do encerramento do atendimento. Se o banho for cancelado depois de uma chegada registrada, a volta para casa permanece planejada. Um motorista não pode iniciar duas viagens ao mesmo tempo, mesmo que o horário previsto da primeira já tenha passado.

O acompanhamento opcional publicado em 29/11 usa a conta vinculada do motorista e início explícito do compartilhamento durante a viagem. A equipe pode gerar link/QR temporários para o cliente. O mapa mostra somente a última posição, com horário e precisão; a rota abre no Google Maps externo. Não há cálculo de distância ou confirmação automática de chegada pelo PetCore. O telefone cadastrado não inicia captura. Consulte [o guia de GPS](TRACKING.md), incluindo os limites do navegador e o teste físico pendente do APK 1.0.3.

## Cobrança

Ao importar o atendimento concluído para uma comanda no Financeiro, o serviço de transporte não cancelado entra uma única vez junto com os serviços do atendimento. A taxa usa o preço combinado quando o transporte foi reservado; mudar o preço no catálogo não altera reservas existentes.

Se o banho foi cancelado e um trecho de transporte já foi realizado, o Financeiro permite importar somente a taxa do transporte, sem cobrar os serviços de banho/tosa cancelados. O cancelamento de todos os trechos antes da criação da comanda retira a taxa da importação. Cancelamentos posteriores não estornam automaticamente uma comanda ou um pagamento já registrado.

Criar a comanda não registra pagamento. A equipe informa o recebimento no Financeiro quando o tutor efetivamente pagar. Depois que a comanda é criada, a reserva e a taxa ficam protegidas contra alteração, enquanto as etapas do transporte continuam disponíveis. Não há cobrança por quilômetro nem cálculo automático de desconto proporcional por trecho cancelado.

## Endereços e privacidade

Endereço, referência e observações ficam na reserva do transporte. A exportação verificada do titular inclui esses dados e os trechos vinculados. A anonimização remove os textos e encerra as viagens ainda agendadas; ela aguarda o encerramento de um transporte em andamento ou de uma entrega pendente após chegada registrada para não apagar o endereço de um pet em trânsito ou aguardando retorno. Auditorias registram identificadores e mudanças de situação, sem copiar o endereço para os metadados.

Revisão jurídica, retenção e procedimentos operacionais continuam no checklist comercial. A presença do módulo não é uma certificação de conformidade.

## Entrega

O mesmo recurso atende ao navegador e ao APK conectado ao serviço. A migration nova é `015_taxi_dog.sql`; as migrations anteriores são preservadas. As evidências de testes e publicação devem ser registradas somente depois de sua execução.

Em 11/11/2026 passaram 20 testes unitários da API, 94 testes de integração existentes, os 20 novos testes de Táxi Dog e 18 testes web (ponte/checkout e datas): 152 verificações ao todo, sem somar execuções repetidas. A compilação da API/interface passou. Na base local de demonstração, a interface foi usada para ativar o módulo, cadastrar serviço e motorista, reservar banho com dois trajetos e avançar as etapas da busca. As reservas não aumentaram a duração do banho. Os testes usaram dados fictícios e nenhum pagamento, e-mail ou cancelamento foi enviado a um provedor real.

A revisão de fontes para desktop foi conferida no navegador em 1024 e 1366 px, com textos principais/campos em 16 px e secundários em pelo menos 14 px. Táxi Dog e formulário também foram conferidos em 320 px, sem excesso horizontal. Não houve teste em aparelho Android nesta rodada. Publicação conferida em 11/11/2026 às 19h41 de Brasília: commit `dd90bd405d67fb353704189bed2d27d8282eb67e`, implantação `2753295b-8d14-4883-910a-c09fc784f329` com SUCCESS. Página e saúde responderam 200, com `{ok:true,database:true}`; sessão e opções de transporte anônimas retornaram 401. Os assets `index-BoZ2FMKK.js` e `index-DyZcqTWU.css` corresponderam ao build local por SHA-256. Os cinco serviços estavam sem problemas, falhas recentes ou alterações pendentes. Migrations 001–015 foram conferidas na homologação e no banco original; o recurso permaneceu desativado e sem reservas fictícias em ambos.
