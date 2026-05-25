Atue como um Engenheiro de Software Full-Stack Sênior e Especialista em UI/UX. Seu objetivo é criar um clone completo, funcional e responsivo do Twitter (X), utilizando as melhores práticas de codificação, segurança e performance. 

O aplicativo deve incluir o Frontend, Backend e Banco de Dados 

Implemente as seguintes funcionalidades divididas por módulos:

### 1. Autenticação e Perfil de Usuário
- Registro e Login de usuários (e-mail/senha e OAuth se disponível).
- Perfil do Usuário personalizável: Foto de avatar, capa (banner), nome de exibição, @username único, bio, localização e link para site.
- Contador em tempo real de "Seguindo" e "Seguidores".
- Abas no perfil: "Posts", "Respostas", "Curtidas" e "Mídia".

### 2. O Feed e Criação de Posts (Tweets)
- Feed Principal dividido em duas abas: "Para você" (algoritmo baseado em quem o usuário segue) e "Seguindo" (ordem cronológica inversa).
- Caixa de Criação de Post: Limite de 280 caracteres, suporte a upload de imagens/vídeos, emojis e suporte a Threads (fios de posts).
- Funcionalidades do Post:
  - Curtir (com animação de coração).
  - Retweet (Repost) e Quote Tweet (Repost com comentário).
  - Responder/Comentar (criando árvores de conversas).
  - Botão de Compartilhar (copiar link).
  - Contador visual para cada uma dessas interações.

### 3. Sistema de Conexões e Gráfico Social
- Botão de "Seguir/Deixar de seguir" em perfis e cards de usuários.
- Sistema de sugestão de usuários para seguir ("Quem seguir") na barra lateral.

### 4. Mensagens Diretas (DMs) e Tempo Real
- Sistema de chat privado entre usuários (DMs).
- Suporte a mensagens de texto e envio de mídia.
- Atualização em tempo real (WebSockets ou similar) com indicador de "digitando" e status de leitura.

### 5. Notificações e Busca
- Aba de Notificações dividida em: "Tudo" e "Menções".
- Notificar o usuário em tempo real sobre: Novas curtidas, retweets, comentários, novos seguidores e menções (@).
- Barra de Busca global: Permite buscar por usuários (@) ou palavras-chave em posts.
- Seção "O que está acontecendo" (Trending Topics): Listar as hashtags mais utilizadas na plataforma no momento.

### 6. Interface e UX (Design System)
- Layout clássico em 3 colunas para Desktop: Sidebar esquerda (Navegação), Feed Central (Conteúdo), Sidebar direita (Busca, Trends, Quem Seguir).
- Layout responsivo para Mobile (Sidebar vira menu colapsável ou barra inferior).
- Modo Escuro (Dark Mode) automático/manual.
- Scroll infinito (Infinite Scroll) para o feed e sistema de "Pull to Refresh" no mobile.

