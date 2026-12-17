# Vitrion — Fundação da Plataforma

## Estado e continuidade

- Nome de trabalho atual: **Vitrion**. A marca poderá ser alterada futuramente sem exigir mudança dos identificadores internos do sistema.
- Repositório existente: `betocapixaba/Vitrion-TV-Display`.
- Base de trabalho desta etapa: branch `feature/vitrion-platform-foundation`, criada a partir de `fix/video-playback-resume`.
- Não substituir nem reiniciar o player existente. As mudanças na plataforma devem preservar compatibilidade com os dispositivos Fire TV já instalados.

## O que já existe na base inspecionada

- Aplicação web em React + TypeScript + Vite.
- Player com cache e persistência local via IndexedDB.
- Recuperação do estado de reprodução e suporte a programação horária.
- Estrutura inicial do painel administrativo, com navegação para visão geral, telas, playlists, mídia, estabelecimentos, campanhas e configurações.
- Gestão de telas existente com persistência local no navegador.
- Interface de contrato para sincronização remota (`IRemoteSyncAdapter`) e adaptador atual em modo local/standby.
- Validador de variáveis públicas de configuração Firebase.

## Limites identificados — não tratar como funcionalidades concluídas

- O adaptador atual não é uma integração real com nuvem: heartbeat, ativação e leitura de playlists operam em modo local/standby.
- A gestão administrativa de telas usa armazenamento local do navegador; não representa uma base multiusuário compartilhada.
- Estabelecimentos e biblioteca de mídia ainda apresentam áreas de estrutura/placeholder, sem fluxo completo de cadastro e upload remoto.
- A configuração Firebase inspecionada apenas valida variáveis; não inicializa Firebase nem conecta Authentication, banco de dados ou Storage.
- O manifesto de dependências inspecionado não inclui o SDK Firebase.
- A branch de trabalho contém 13 commits à frente de `main`; não fazer merge automático sem build, testes e validação física do player.

## Arquitetura-alvo da plataforma

1. **Identidade e acesso:** autenticação real; papéis separados para administrador da plataforma e usuários do estabelecimento.
2. **Isolamento multiempresa:** cada organização/estabelecimento só pode consultar e alterar os próprios dados, telas, mídias e programações.
3. **Dados centrais:** cadastro de organizações, estabelecimentos, usuários, telas, pareamentos, mídias, playlists, programações, contratos/planos e auditoria.
4. **Armazenamento de mídia:** imagens e vídeos em armazenamento de objetos; metadados e referências no banco de dados.
5. **Distribuição ao player:** sincronização remota versionada, com cache local e reprodução offline preservados.
6. **Administração da plataforma:** gestão global de clientes, estabelecimentos, telas, permissões, planos, suporte e trilha de auditoria.
7. **Portal do cliente:** acesso restrito à própria organização para gerenciar tabelas de preços, imagens, playlists e telas autorizadas.

## Sequência de implementação

### F0 — Preservação e validação da base
- Manter a branch de trabalho separada de `main`.
- Identificar os testes e comandos de build existentes.
- Validar o estado do player e revisar as alterações ainda não integradas.
- Nenhuma alteração de backend deve comprometer o modo offline atual.

### F1 — Modelo de dados e segurança
- Definir entidades, relações, identificadores estáveis e regras de propriedade por organização.
- Definir autenticação e papéis.
- Definir regras de acesso do banco e do armazenamento antes de habilitar acesso de clientes.
- Nunca colocar credenciais administrativas ou chaves privadas no frontend.

### F2 — Administração global e organizações
- Implementar cadastro e gestão de organizações e estabelecimentos.
- Implementar convites/usuários e permissões.
- Registrar alterações relevantes em auditoria.

### F3 — Portal do estabelecimento
- Login e isolamento por organização.
- Biblioteca de mídia e editor de tabelas de preços.
- Playlists e programação por tela.

### F4 — Sincronização e publicação
- Integrar o adaptador remoto ao backend real.
- Publicar atualizações versionadas ao player.
- Preservar cache, recuperação, funcionamento offline e compatibilidade com Fire TV.

### F5 — Validação e lançamento
- Testes automatizados, regras de segurança, concorrência e recuperação.
- Matriz de validação física dos modelos Fire TV suportados.
- Só então escolher domínio, hospedagem e estratégia de publicação.

## Decisões de segurança e operação

- O cliente nunca recebe acesso global nem pode escolher livremente um identificador de outra organização.
- A autorização deve ser aplicada no servidor/regras do serviço, não apenas escondendo telas no frontend.
- Uploads devem validar tipo, tamanho e autorização; links e metadados devem respeitar o escopo da organização.
- Alterações de conteúdo devem gerar versões para sincronização confiável com os players.
- O WordPress.com gratuito não será usado como backend da aplicação; poderá ser considerado futuramente apenas para conteúdo institucional, se fizer sentido.
- Nenhuma contratação de domínio ou hospedagem é necessária durante a etapa de desenvolvimento e validação local.

## Critério de conclusão desta fundação

A fundação estará pronta quando o modelo de dados e os limites de acesso estiverem definidos, o backend estiver integrado com regras restritivas testadas, e o player existente continuar funcionando sem regressões.
