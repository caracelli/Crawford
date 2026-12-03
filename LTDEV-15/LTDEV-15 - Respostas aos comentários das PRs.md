# LTDEV-15 – Respostas aos comentários do William

Cada resposta vai no próprio comentário (botão "Reply"). Os comentários gerais vão como comentário da PR.

---

## Backend – PR #387

### 1. `ClaimSituationService.cs:364` – "remover e deixar o isAutomaticDistribution default false"
> Ajustado. Ficou uma assinatura só, `Register(model, needsIntegration, needsSendEmail = true, isAutomaticDistribution = false)`, e a sobrecarga de 3 parâmetros saiu.

### 2. `IClaimSituationService.cs:16` – "remover a linha e adicionar como isAutomaticDistribution = false"
> Ajustado. A interface tem só o `Register` com `isAutomaticDistribution = false`.

### 3. `ClaimSituationPeruService.cs:247` – "remover e deixar o isAutomaticDistribution default false"
> Ajustado também no Peru e na Argentina (`ClaimSituationArgentinaService`), com a mesma assinatura da interface.

### 4. `MailMessageClaimParameterService.cs:48` – "padronizar a ordem dos parametros"
> Ajustado. Campos, parâmetros do construtor e atribuições seguem agora a mesma ordem (settings, mapper, eventBus, authProvider e os repositórios), todas com `this.`.

### 5. `ParameterActivityAreaAdjusterService.cs:66` – "Guid.Empty por HasValue"
> Ajustado com a sugestão: `obj.Adjuster != null && obj.Adjuster.UniqueId.HasValue`.

### 6. `ParameterActivityAreaAdjusterService.cs:163` – Guid vazio na consulta de duplicidade
> Ajustado. A verificação de duplicidade só roda quando Ramo e Regulador estão preenchidos (`UniqueId.HasValue` nos dois). Com um dos campos vazio, a consulta nem é feita e a tela mostra só as mensagens de obrigatório, então não chega mais Guid vazio ou nulo no SQL. Testei o par repetido (é bloqueado) e os campos vazios (só aparecem as mensagens de obrigatório).

### 7. `ParameterDistributionClaimService.cs:51` – "ajustar formatacao"
> Ajustado. O construtor ficou com um parâmetro por linha.

### 8. `ClaimMainAdjusterRequest.cs:15` – "mover para Types.cs sugestao ClaimMainAdjusterRequestStatus"
> Ajustado. O enum foi para `Types.ClaimMainAdjusterRequestStatus` (Pending = 1, Approved = 2, Rejected = 3), e o `ClaimService` e o `ClaimMainAdjusterRequestRepository` passaram a usá-lo.

### 9. `ValidationClaimService.cs:32` – "aqui acho que deveria ser um booleano do GroupUser"
> Ajustado. Criei `usr.GroupUser.CanChangeMainAdjuster` (BIT, default 0), e a validação passou a ler esse campo do grupo do usuário. A permissão por componente saiu. O script liga o campo, só quando ele é criado, nos grupos que já tinham a permissão antiga, então ninguém perde acesso. Na tela de Grupo de usuário entrou o checkbox "Pode trocar o Regulador Principal?". Testei ligado e desligado.

### 10. `ClaimService.cs:1111` – "duvida, se a distribuicao falhar, deve prosseguir?"
> Sim, foi uma decisão intencional. A distribuição não pode impedir o cadastro do sinistro. Se não houver regra, o regulador continua sendo escolhido manualmente, como hoje. Se houver regra mas nenhum regulador disponível (ou outra distribuição estiver em andamento), o sinistro é cadastrado, fica com quem cadastrou e recebe uma observação com o motivo (ex.: "nenhum regulador ativo no cargo X com acesso à operação"). Assim o gestor vê o caso e redistribui manualmente. Testei os dois cenários.

### 11. `ClaimService.cs:1425` – variável usada só na `MainAdjusterChangeMessage`
> Ajustado como sugerido. O campo `_mainAdjusterChangeReason` saiu, e o motivo vai por parâmetro: `ChangeMainAdjuster(model, comments = null)` → `ExecuteChangeMainAdjuster(claim, comments)` → `MainAdjusterChangeMessage(nome, comments)`. A troca direta passa o motivo digitado, e a aprovação do pedido passa o motivo do pedido. O override da Argentina foi ajustado junto. Testei que o motivo continua chegando na observação do sinistro.

### Comentário geral da revisão
> Todos os pontos foram ajustados nesta atualização. A questão da hierarquia ficou no PR do frontend (#358), com o mesmo ajuste refletido aqui: a regra de distribuição passou a gravar o `RoleId` (cargo) no lugar do `HierarchyLevel`, e a coluna `RoleX.HierarchyLevel` saiu.

---

## Frontend – PR #358

### 12. `hierarchies.ts:12` – "estas hierarquias deveriam vir do banco?"
> Ajustado. A lista fixa saiu. Alinhei com o Marco: a senioridade usada na distribuição já está no próprio cargo cadastrado (`RoleX`, ex.: Regulador de Sinistros Júnior / Pleno / Sênior), e é ela que acompanha a estimativa de prejuízo. Por isso a regra de distribuição agora aponta direto para o cargo (`RoleId`), e o combo da tela lista os cargos ativos do país, vindos do banco. Não foi preciso criar uma tabela nova de hierarquia, e a coluna `RoleX.HierarchyLevel` saiu. Para os outros países, basta cadastrar os cargos de regulador por senioridade na tela de Cargos.

### 13. `role-list.component.ts:120` – "isso deveria vir ja do backend preenchido pelo banco"
> Resolvido com o item anterior. O trecho que montava o nome do nível no front saiu junto com o nível. Na tela de regras, o nome do cargo vem pronto do backend (`roleName`, com join no `RoleX`). Na tela de Cargos ficou só a tradução dos rótulos fixos da posição hierárquica (1 Presidente a 5 Demais cargos), que é só texto de tela.

### 14. `parameter-activity-area-adjuster-list/i18n/br.ts:12` – "remover e utilizar somente o COMMON.BUTTON.ADD"
> Ajustado. O bloco `BUTTON` local saiu dos 8 idiomas, e a tela usa `COMMON.BUTTON.ADD`.

### 15. `parameter-distribution-claim-list/i18n/br.ts:17` – usar `COMMON.BUTTON.ADD` e levar o filtro para o @brscloud
> Ajustado. A tela usa `COMMON.BUTTON.ADD`. O "Filtrar" não existia no comum, então criei `COMMON.BUTTON.FILTER` em `@brscloud/translates` nos 8 idiomas e tirei o bloco local.

### Comentário geral – "verificar se este projeto esta atualizado com a main"
> Atualizado. Fiz o merge da main mais recente. O único conflito foi no `claim-basic` (4 arquivos alterados também pelo LTDEV-110, de apólice), resolvido mantendo as duas mudanças. Testei a tela do sinistro depois do merge.

### Comentário geral – "verificar as traduções de Ramo em espanhol"
> Ajustado. Padronizei para "Ramo" nos 6 idiomas em espanhol (ar, cl, co, es, mx, pe): menu "Ramo X Regulador", título "Parametrización de Ramo X Regulador", rótulo e mensagem de obrigatório ("¡El ramo es obligatorio!") e "Descripción del ramo" no sinistro. Não sobrou nenhum "Rama".

### Comentário geral – "Veja com os meninos sobre as Hierarquias… CRUD básico de hierarquia"
> Conversei com o Marco: a hierarquia que a distribuição precisa é a senioridade do cargo, que já está cadastrada no `RoleX` (o nome do cargo traz o Júnior/Pleno/Sênior). Por isso, em vez de um CRUD novo de hierarquia, a regra aponta direto para o cargo, e a tela de Cargos (que entrou neste PR) serve como o cadastro. Detalhes no comentário do `hierarchies.ts`.
