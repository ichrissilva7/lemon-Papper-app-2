# Design do Aplicativo Lemon Papper

## Visão Geral
O Lemon Papper é um aplicativo móvel para descobrir e favoritar bandas brasileiras. A interface segue os padrões do iOS Human Interface Guidelines, otimizada para uso com uma mão em orientação retrato (9:16).

## Paleta de Cores
- **Primária**: #39FF14 (Lime/Verde Neon) - Marca distintiva
- **Fundo**: #000000 (Preto) - Fundo principal
- **Superfície**: #1a1a1a (Cinza Escuro) - Cards e superfícies
- **Texto Primário**: #39FF14 (Verde Neon) - Títulos e destaques
- **Texto Secundário**: #FFFFFF (Branco) - Conteúdo principal
- **Texto Terciário**: #777777 (Cinza) - Informações secundárias

## Telas Necessárias

### 1. Home Screen (Listagem de Bandas)
**Conteúdo Principal:**
- Header com título "🍋 Lemon Papper" em verde neon
- Barra de busca com placeholder "Buscar banda ou gênero..."
- Lista de bandas em cards
- Cada card exibe: nome da banda, gênero, estado e botão de favoritar

**Funcionalidades:**
- Busca em tempo real por nome de banda ou gênero
- Toggle de favoritar/desfavoritar
- Feedback visual ao pressionar cards e botões

### 2. Favorites Screen (Bandas Favoritas)
**Conteúdo Principal:**
- Header com título "Favoritos"
- Lista de bandas marcadas como favoritas
- Mesmo layout de cards da Home Screen
- Mensagem vazia quando nenhuma banda é favoritada

**Funcionalidades:**
- Exibir apenas bandas favoritadas
- Remover de favoritos com um toque
- Sincronizar com a Home Screen em tempo real

## Fluxos de Usuário Principais

### Fluxo 1: Descobrir Bandas
1. Usuário abre o app → Home Screen
2. Visualiza lista completa de bandas
3. Pode buscar por nome ou gênero
4. Vê detalhes da banda (nome, gênero, estado)

### Fluxo 2: Favoritar Banda
1. Usuário vê uma banda na Home Screen
2. Toca no botão "Favoritar"
3. Botão muda para "Remover dos Favoritos"
4. Banda é adicionada à aba Favoritos

### Fluxo 3: Gerenciar Favoritos
1. Usuário navega para a aba Favoritos
2. Vê lista de bandas favoritadas
3. Pode remover de favoritos com um toque
4. Lista atualiza em tempo real

## Componentes de Interface

### Card de Banda
- Fundo: #1a1a1a com borderRadius 12
- Nome: Texto #39FF14, fontSize 18, fontWeight bold
- Gênero: Texto #FFFFFF
- Estado: Texto #777777
- Botão: Fundo #39FF14, texto preto, borderRadius 8, padding 8

### Barra de Busca
- Fundo: #1a1a1a
- Texto: #FFFFFF
- Placeholder: #777777
- borderRadius: 10
- Padding: 12

### Navegação
- Tab bar com duas abas: Home e Favoritos
- Ícones: house.fill (Home), heart.fill (Favoritos)
- Cor ativa: #39FF14
- Cor inativa: #777777

## Padrões de Interação

### Feedback de Pressão
- Botões: scale 0.97 + haptic light
- Cards: opacity 0.7 ao pressionar
- Ícones: opacity 0.6 ao pressionar

### Animações
- Transições suaves entre telas (200ms)
- Fade in/out ao adicionar/remover favoritos
- Nenhuma animação complexa ou excessiva

## Considerações de Acessibilidade
- Contraste suficiente entre texto e fundo
- Tamanhos de toque mínimos de 44x44 pontos
- Fontes legíveis (fontSize mínimo 14)
- Suporte a dark mode nativo
