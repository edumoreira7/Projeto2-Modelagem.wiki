# Diagrama de Casos de Uso
<img width="1240" height="722" alt="CasosDeUsoPJ2" src="https://github.com/user-attachments/assets/54adf4a6-fc11-47d6-b5e6-ff965856c375" />

# Descrição dos Casos de Uso

## UC-01: CONSULTAR VEÍCULOS DISPONÍVEIS

### Identificação
UC-01: Consultar veículos disponíveis

### Função
Permitir que o usuário consulte, no mapa, os veículos disponíveis para uso, visualizando localização e nível de bateria.

### Atores
Usuário.

### Pré-condição
- O usuário deve ter acesso ao aplicativo.
- O sistema deve possuir veículos cadastrados.
- Os veículos devem estar com localização registrada.

### Pós-condição
- A lista de veículos disponíveis é exibida ao usuário.
- O usuário pode escolher um veículo para reservar ou desbloquear.

### Fluxo principal
1. O usuário acessa a opção de consultar veículos disponíveis.
2. O sistema identifica a área/localização consultada.
3. O sistema busca os veículos com estado “Disponível”.
4. O sistema consulta a localização e o nível de bateria dos veículos.
5. O sistema exibe os veículos disponíveis no mapa.

### Fluxo alternativo
- Nenhum veículo disponível: o sistema informa que não há veículos disponíveis na região.
- Falha ao obter localização: o sistema informa que não foi possível carregar o mapa ou a localização dos veículos.

---

## UC-02: RESERVAR VEÍCULO

### Identificação
UC-02: Reservar veículo

### Função
Permitir que o usuário reserve um veículo disponível por até 5 minutos antes de iniciar a viagem.

### Atores
Usuário.

### Pré-condição
- O usuário deve estar autenticado no sistema.
- O veículo escolhido deve estar disponível.
- O veículo deve possuir bateria suficiente para uso.

### Pós-condição
- O veículo fica com estado “Reservado”.
- A reserva fica vinculada ao usuário por tempo limitado.

### Fluxo principal
1. O usuário seleciona um veículo disponível no mapa.
2. O usuário solicita a reserva do veículo.
3. O sistema verifica se o veículo ainda está disponível.
4. O sistema cria a reserva.
5. O sistema altera o estado do veículo para “Reservado”.
6. O sistema informa que a reserva foi realizada com sucesso.

### Fluxo alternativo
- Veículo indisponível: o sistema informa que o veículo não pode mais ser reservado.
- Reserva expirada: após 5 minutos, o sistema cancela a reserva e altera o veículo para “Disponível”.

---

## UC-03: DESBLOQUEAR VEÍCULO

### Identificação
UC-03: Desbloquear veículo

### Função
Permitir que o usuário desbloqueie um veículo via QR Code para iniciar uma viagem.

### Atores
Usuário e Firmware do Veículo.

### Pré-condição
- O usuário deve estar autenticado.
- O veículo deve estar disponível ou reservado pelo próprio usuário.
- O QR Code do veículo deve ser válido.

### Pós-condição
- O veículo é desbloqueado.
- O estado do veículo passa para “Em Uso”.
- Uma nova viagem é iniciada.

### Fluxo principal
1. O usuário seleciona a opção de desbloquear veículo.
2. O usuário realiza a leitura do QR Code.
3. O sistema valida o veículo correspondente ao QR Code.
4. O sistema verifica a disponibilidade do veículo.
5. O sistema solicita ao firmware a liberação da trava.
6. O firmware libera o veículo.
7. O sistema altera o estado do veículo para “Em Uso”.
8. O sistema inicia a viagem.

### Fluxo alternativo
- QR Code inválido: o sistema informa que o código não corresponde a um veículo válido.
- Veículo indisponível: o sistema informa que o desbloqueio não pode ser realizado.
- Falha no firmware: o sistema informa que não foi possível liberar a trava.

---

## UC-04: REALIZAR VIAGEM

### Identificação
UC-04: Realizar viagem

### Função
Permitir que o usuário utilize o veículo durante o trajeto, com registro periódico de localização GPS.

### Atores
Usuário.

### Pré-condição
- O veículo deve estar desbloqueado.
- Deve existir uma viagem em andamento.
- O veículo deve estar com estado “Em Uso”.

### Pós-condição
- A viagem permanece registrada no sistema.
- As posições GPS são associadas à viagem.
- O tempo de uso é contabilizado para cobrança.

### Fluxo principal
1. O usuário inicia o deslocamento com o veículo.
2. O sistema mantém a viagem ativa.
3. O sistema registra a posição GPS do veículo durante o uso.
4. O sistema atualiza a localização do veículo.
5. O sistema verifica se há zona com limite de velocidade.
6. O sistema mantém o acompanhamento da viagem até o encerramento.

### Fluxo alternativo
- Perda temporária de GPS: o sistema continua a viagem e tenta atualizar a localização novamente.
- Veículo entra em zona com limite: o sistema aciona o caso de uso “Aplicar limites de velocidade”.

---

## UC-05: APLICAR LIMITES DE VELOCIDADE

### Identificação
UC-05: Aplicar limites de velocidade

### Função
Permitir que o sistema aplique limite eletrônico de velocidade quando o veículo estiver em zonas específicas, como parques ou áreas de grande circulação.

### Atores
Firmware do Veículo.

### Pré-condição
- A viagem deve estar em andamento.
- O veículo deve estar em uma zona com limite de velocidade definido.
- O firmware deve estar disponível para receber comandos.

### Pós-condição
- O limite de velocidade é aplicado ao veículo.
- O veículo passa a operar conforme a regra da zona.

### Fluxo principal
1. O sistema identifica a localização atual do veículo.
2. O sistema verifica se a localização pertence a uma zona com limite de velocidade.
3. O sistema consulta o limite definido para a zona.
4. O sistema envia o limite ao firmware do veículo.
5. O firmware aplica o limite eletrônico de velocidade.
6. O sistema mantém a viagem em andamento.

### Fluxo alternativo
- Veículo fora de zona limitada: o sistema não aplica restrição adicional.
- Falha de comunicação com firmware: o sistema registra a falha e mantém o monitoramento.

---

## UC-06: ENCERRAR VIAGEM

### Identificação
UC-06: Encerrar viagem

### Função
Permitir que o usuário finalize a viagem, validando se o veículo foi estacionado em área permitida antes da cobrança.

### Atores
Usuário.

### Pré-condição
- O usuário deve possuir uma viagem em andamento.
- O veículo deve estar em uso.
- A localização GPS deve estar disponível para validação.

### Pós-condição
- A viagem é encerrada.
- O valor da viagem é calculado.
- O pagamento é iniciado.
- O veículo volta ao estado adequado.

### Fluxo principal
1. O usuário solicita o encerramento da viagem.
2. O sistema consulta a localização atual do veículo.
3. O sistema verifica se o veículo está em área permitida para estacionamento.
4. O sistema calcula o tempo total de uso.
5. O sistema calcula o valor da viagem.
6. O sistema aciona o pagamento.
7. O sistema encerra a viagem.
8. O sistema altera o estado do veículo para “Disponível”.

### Fluxo alternativo
- Estacionamento em área proibida: o sistema recusa o encerramento e informa o usuário.
- Falha ao obter GPS: o sistema informa que não foi possível validar o local de estacionamento.
- Pagamento recusado: o sistema informa a falha e solicita nova tentativa.

---

## UC-07: EFETUAR PAGAMENTO

### Identificação
UC-07: Efetuar pagamento

### Função
Permitir que o valor da viagem seja pago por cartão de crédito ou carteira digital por meio de gateway de pagamento.

### Atores
Usuário e Gateway de Pagamento.

### Pré-condição
- A viagem deve estar encerrada ou em processo de encerramento.
- O valor da viagem deve ter sido calculado.
- O usuário deve possuir método de pagamento válido.

### Pós-condição
- O pagamento é aprovado ou recusado.
- O resultado do pagamento fica registrado no sistema.

### Fluxo principal
1. O sistema apresenta o valor da viagem ao usuário.
2. O usuário confirma o método de pagamento.
3. O sistema cria o registro de pagamento.
4. O sistema envia os dados ao gateway de pagamento.
5. O gateway processa a transação.
6. O gateway retorna o resultado.
7. O sistema registra o pagamento como aprovado.
8. O sistema exibe a confirmação ao usuário.

### Fluxo alternativo
- Pagamento recusado: o sistema informa a recusa e solicita outro método.
- Falha de comunicação com o gateway: o sistema informa que o pagamento não pôde ser processado.

---

## UC-08: REPORTAR DEFEITO

### Identificação
UC-08: Reportar defeito

### Função
Permitir que o usuário informe problemas encontrados em um veículo, possibilitando abertura de ordem de serviço.

### Atores
Usuário.

### Pré-condição
- O veículo deve estar cadastrado no sistema.
- O usuário deve identificar o veículo com defeito.

### Pós-condição
- O defeito é registrado.
- O veículo pode ser marcado para manutenção.
- Uma ordem de serviço pode ser gerada.

### Fluxo principal
1. O usuário seleciona a opção de reportar defeito.
2. O usuário informa o veículo e descreve o problema.
3. O sistema registra o defeito informado.
4. O sistema altera o estado do veículo para “Manutenção”, quando necessário.
5. O sistema gera uma ordem de serviço.
6. O sistema confirma o registro ao usuário.

### Fluxo alternativo
- Descrição incompleta: o sistema solicita que o usuário informe mais detalhes.
- Veículo não encontrado: o sistema informa que o veículo não pôde ser identificado.

---

## UC-09: GERENCIAR FROTA

### Identificação
UC-09: Gerenciar frota

### Função
Permitir que o administrador cadastre, consulte e atualize os veículos da frota.

### Atores
Administrador.

### Pré-condição
- O administrador deve estar autenticado.
- O administrador deve possuir permissão de gestão.

### Pós-condição
- Os dados da frota são cadastrados ou atualizados.
- Os veículos ficam disponíveis para uso conforme seu estado.

### Fluxo principal
1. O administrador acessa a área de gerenciamento de frota.
2. O administrador informa ou altera os dados do veículo.
3. O sistema valida os dados informados.
4. O sistema cadastra ou atualiza o veículo.
5. O sistema registra o tipo do veículo, como bicicleta ou patinete.
6. O sistema confirma a operação.

### Fluxo alternativo
- Dados inválidos: o sistema informa os campos que precisam ser corrigidos.
- Veículo já cadastrado: o sistema informa a duplicidade e impede novo cadastro com o mesmo identificador.

---

## UC-10: GERENCIAR ZONAS OPERACIONAIS

### Identificação
UC-10: Gerenciar zonas operacionais

### Função
Permitir que o administrador cadastre e altere zonas de estacionamento, áreas proibidas, estações de alta demanda e zonas com limite de velocidade.

### Atores
Administrador.

### Pré-condição
- O administrador deve estar autenticado.
- O administrador deve possuir permissão para alterar zonas operacionais.

### Pós-condição
- As regras da zona são salvas no sistema.
- O sistema passa a usar essas regras em viagens, estacionamentos e limites de velocidade.

### Fluxo principal
1. O administrador acessa a área de zonas operacionais.
2. O administrador seleciona cadastrar ou alterar uma zona.
3. O administrador informa o tipo da zona.
4. O administrador define a área geográfica da zona.
5. O administrador informa o limite de velocidade, quando aplicável.
6. O sistema valida os dados.
7. O sistema salva a zona operacional.

### Fluxo alternativo
- Área inválida: o sistema informa que a delimitação da zona precisa ser corrigida.
- Zona sobreposta: o sistema alerta o administrador sobre conflito com outra zona.

---

## UC-11: ACOMPANHAR VIAGENS

### Identificação
UC-11: Acompanhar viagens

### Função
Permitir que o administrador consulte o histórico de viagens realizadas no sistema.

### Atores
Administrador.

### Pré-condição
- O administrador deve estar autenticado.
- Devem existir viagens registradas no sistema.

### Pós-condição
- O histórico de viagens é exibido ao administrador.
- Os dados podem ser usados para análise operacional.

### Fluxo principal
1. O administrador acessa a opção de acompanhar viagens.
2. O sistema solicita ou permite filtros de consulta.
3. O administrador informa período, região ou veículo, se desejar.
4. O sistema busca as viagens correspondentes.
5. O sistema exibe os dados das viagens.
6. O administrador visualiza informações como veículo, usuário, duração e valor.

### Fluxo alternativo
- Nenhuma viagem encontrada: o sistema informa que não há registros para os filtros selecionados.
- Filtro inválido: o sistema solicita correção dos critérios informados.

---

## UC-12: GERAR RELATÓRIOS OPERACIONAIS

### Identificação
UC-12: Gerar relatórios operacionais

### Função
Permitir que o administrador gere relatórios de utilização por região, faturamento diário e alertas de veículos parados há mais de 24 horas.

### Atores
Administrador.

### Pré-condição
- O administrador deve estar autenticado.
- Devem existir dados de viagens, pagamentos ou veículos para análise.

### Pós-condição
- O relatório operacional é gerado.
- O administrador pode visualizar os indicadores do sistema.

### Fluxo principal
1. O administrador acessa a opção de relatórios operacionais.
2. O administrador seleciona o tipo de relatório.
3. O administrador informa o período ou filtros desejados.
4. O sistema consulta viagens, pagamentos e veículos.
5. O sistema processa os dados.
6. O sistema gera o relatório.
7. O sistema exibe o relatório ao administrador.

### Fluxo alternativo
- Sem dados no período: o sistema informa que não há informações suficientes para gerar o relatório.
- Erro no processamento: o sistema informa falha na geração e mantém os dados inalterados.

---

## UC-13: MONITORAR FROTA EM TEMPO REAL

### Identificação
UC-13: Monitorar frota em tempo real

### Função
Permitir que a equipe operacional acompanhe localização, bateria e estado dos veículos em tempo real.

### Atores
Equipe Operacional e Administrador.

### Pré-condição
- Os veículos devem estar cadastrados.
- Os veículos devem enviar dados de localização, bateria e estado.
- O ator deve estar autenticado no sistema.

### Pós-condição
- A frota é exibida com sua situação atual.
- Veículos com bateria crítica ou defeito podem gerar ordem de serviço.

### Fluxo principal
1. A equipe operacional acessa o monitoramento da frota.
2. O sistema consulta os veículos cadastrados.
3. O sistema exibe localização, bateria e estado dos veículos.
4. O sistema identifica veículos com bateria baixa ou defeito.
5. O sistema destaca veículos que exigem atenção.
6. A equipe operacional acompanha a situação da frota.

### Fluxo alternativo
- Veículo com bateria abaixo de 10%: o sistema pode acionar a geração de ordem de serviço.
- Veículo sem comunicação: o sistema exibe alerta de ausência de atualização.

---

## UC-14: GERAR ORDEM DE SERVIÇO

### Identificação
UC-14: Gerar ordem de serviço

### Função
Permitir que o sistema ou a equipe operacional gere uma ordem de serviço para manutenção ou recolhimento de veículo.

### Atores
Equipe Operacional.

### Pré-condição
- O veículo deve estar cadastrado.
- Deve existir motivo para atendimento, como defeito reportado ou bateria abaixo de 10%.

### Pós-condição
- A ordem de serviço é aberta.
- O veículo fica associado à ordem.
- A equipe operacional pode atender a ocorrência.

### Fluxo principal
1. A equipe operacional identifica um veículo que precisa de atendimento.
2. A equipe solicita a geração da ordem de serviço.
3. O sistema registra o veículo e o motivo da ordem.
4. O sistema altera o estado do veículo para “Manutenção”, quando aplicável.
5. O sistema abre a ordem de serviço.
6. O sistema confirma a criação da ordem.

### Fluxo alternativo
- Ordem automática: o sistema gera a ordem ao identificar bateria abaixo de 10% ou defeito reportado.
- Veículo já possui ordem aberta: o sistema informa que já existe atendimento pendente.

---

## UC-15: RECOLHER VEÍCULO

### Identificação
UC-15: Recolher veículo

### Função
Permitir que a equipe operacional registre o recolhimento de um veículo para manutenção, recarga ou retirada de circulação.

### Atores
Equipe Operacional.

### Pré-condição
- O veículo deve possuir ordem de serviço aberta ou necessidade de recolhimento.
- A equipe operacional deve estar autenticada.

### Pós-condição
- O veículo passa para o estado “Recolhido”.
- A ordem de serviço pode ser concluída.
- O veículo deixa de aparecer como disponível para usuários.

### Fluxo principal
1. A equipe operacional acessa a ordem de serviço ou seleciona o veículo.
2. A equipe informa que o veículo será recolhido.
3. O sistema altera o estado do veículo para “Recolhido”.
4. O sistema registra a ação da equipe operacional.
5. O sistema conclui ou atualiza a ordem de serviço.
6. O sistema confirma o recolhimento.

### Fluxo alternativo
- Veículo não encontrado: o sistema informa que não foi possível localizar o veículo.
- Ordem não encontrada: o sistema permite registrar o recolhimento manualmente ou solicita criação de ordem de serviço.