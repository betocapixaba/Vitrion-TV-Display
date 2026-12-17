# Vitrion — Modelo lógico de dados (rascunho técnico)

Este modelo é independente do fornecedor de banco. A implementação física só deve começar depois de validar a estratégia de autenticação, banco e armazenamento e de escrever testes para as regras de autorização.

## Entidades

### organizations
- `id`: identificador estável.
- `name`, `status`, `createdAt`, `updatedAt`.
- Representa a conta/empresa cliente e é a fronteira primária de isolamento.

### organizationMembers
- `id`, `organizationId`, `userId`, `role`, `status`, `createdAt`.
- Papéis iniciais: `owner`, `admin`, `editor`, `viewer`.
- O vínculo é explícito; pertencer a uma organização não concede acesso a outra.

### platformAdmins
- `userId`, `role`, `status`, `createdAt`.
- Identidade administrativa global separada das permissões de cliente.
- Concessão de privilégios globais deve ser restrita e auditável.

### establishments
- `id`, `organizationId`, `name`, `address`, `timezone`, `status`, `createdAt`, `updatedAt`.
- Uma organização pode possuir vários estabelecimentos.
- Cada estabelecimento pertence a exatamente uma organização.

### screens
- `id`, `organizationId`, `establishmentId`, `name`, `platform`, `status`, `pairingState`, `lastHeartbeatAt`, `createdAt`, `updatedAt`.
- O player mantém um identificador local estável.
- Pareamento remoto deve usar código temporário, expirável e de uso limitado; não confiar apenas em um código permanente no cliente.

### mediaAssets
- `id`, `organizationId`, `establishmentId` (opcional quando compartilhada pela organização), `storageKey`, `originalName`, `mimeType`, `sizeBytes`, `checksum`, `status`, `createdBy`, `createdAt`.
- O arquivo binário fica no serviço de armazenamento; o banco guarda metadados e a chave do objeto.
- Acesso ao objeto deve validar a organização e permissões do usuário.

### playlists
- `id`, `organizationId`, `establishmentId` (opcional), `name`, `version`, `status`, `transition`, `defaultDurationSeconds`, `updatedAt`.
- Playlists compartilhadas pela organização podem ser associadas a várias telas autorizadas.

### playlistItems
- `id`, `playlistId`, `mediaAssetId`, `order`, `durationSeconds`, `fitMode`, `scheduleId` (opcional), `updatedAt`.
- Ordem e referências explícitas permitem gerar um manifesto versionado para o player.

### schedules
- `id`, `organizationId`, `name`, `timezone`, `daysOfWeek`, `startTime`, `endTime`, `enabled`.
- A interpretação do horário deve usar o fuso do estabelecimento ou regra explicitamente definida, nunca depender implicitamente do fuso do computador administrativo.

### screenAssignments
- `id`, `organizationId`, `screenId`, `playlistId`, `effectiveFrom`, `effectiveUntil`, `priority`, `status`.
- Mantém o vínculo entre tela e conteúdo, com histórico de vigência.

### subscriptions
- `id`, `organizationId`, `planId`, `status`, `startDate`, `renewalDate`, `gracePeriodEndsAt`, `cancellationEffectiveAt`.
- Estado comercial deve ser separado do estado técnico da tela.
- Regras de tolerância, revisão contratual e cancelamento devem seguir as decisões comerciais aprovadas, sem suspensão silenciosa antes da data aplicável.

### auditEvents
- `id`, `organizationId` (opcional para eventos globais), `actorUserId`, `action`, `targetType`, `targetId`, `occurredAt`, `metadata`.
- Eventos de segurança, permissões, publicação, alterações comerciais e exclusão devem ser rastreáveis.
- O cliente não pode editar ou apagar os próprios registros de auditoria.

## Invariantes de autorização

1. Toda consulta ou mutação de dado de cliente deve ser limitada à organização autorizada no servidor ou nas regras do serviço.
2. Nunca aceitar `organizationId`, `role` ou `platformAdmin` fornecidos pelo navegador como prova de autorização.
3. Verificar a relação entre organização, estabelecimento, tela, playlist e mídia em cada operação.
4. Um usuário de uma organização não pode enumerar IDs nem ler arquivos de outra organização.
5. A criação e o uso de pareamento devem ser validados no servidor, com expiração, limite de tentativas e consumo atômico.
6. Operações administrativas globais exigem papel global explícito e trilha de auditoria.
7. Exclusões devem respeitar dependências, retenção e histórico contratual; preferir arquivamento controlado quando necessário.
8. O player recebe somente o manifesto e os ativos necessários às telas a que foi associado.

## Manifesto de publicação para o player

A distribuição deve gerar um manifesto versionado contendo:
- identificador da tela e playlist atribuída;
- versão e instante de publicação;
- itens ordenados, tipo, URL/chave de mídia, checksum e duração;
- regras de programação e fuso horário;
- política de atualização e fallback.

O player deve validar a versão e os dados recebidos, baixar ativos em segundo plano, confirmar integridade e só então ativar a nova versão. A versão anterior deve permanecer utilizável até a nova publicação estar pronta, preservando a operação offline.

## Questões que permanecem abertas para a implementação

- Escolha final entre Firestore, Realtime Database ou outro banco para dados operacionais.
- Estratégia de backend confiável para pareamento, convites, papéis globais, operações privilegiadas e auditoria.
- Limites de tamanho, formatos e política de retenção dos arquivos de mídia.
- Política final de compartilhamento de mídias entre estabelecimentos da mesma organização.

Não ativar acesso remoto até que essas decisões estejam refletidas em regras restritivas e testes negativos de acesso cruzado.
