# 🍋 Lemon Papper

Um aplicativo mobile inovador para descoberta e compartilhamento de bandas brasileiras. Explore, favoritize e adicione suas bandas favoritas à comunidade.

## ✨ Funcionalidades

### 🏠 Home Screen
- **Listagem de Bandas** - Visualize bandas padrão e customizadas
- **Busca em Tempo Real** - Filtre por nome da banda ou gênero musical
- **Favoritos** - Salve suas bandas favoritas localmente com AsyncStorage
- **Interface Intuitiva** - Design limpo com paleta verde neon (#39FF14)

### ❤️ Favoritos
- **Gerenciamento de Favoritos** - Visualize todas as suas bandas favoritadas
- **Sincronização** - Dados persistem entre sessões
- **Remoção Rápida** - Remova favoritos com um toque

### ➕ Adicionar Banda
- **Formulário Completo** - Nome, gênero, estado e região
- **27 Estados Brasileiros** - Seleção completa com nomes e códigos
- **5 Regiões** - Norte, Nordeste, Centro-Oeste, Sudeste, Sul
- **19 Gêneros** - Rock, Indie, Rap, MPB, Sertanejo e mais
- **Descrição Opcional** - Adicione detalhes sobre a banda
- **Sincronização com Servidor** - Bandas são salvas no banco de dados

### 📊 Central de Monitoramento (Dashboard)
- **Analytics em Tempo Real** - Monitore uso do app
- **Gráficos de Performance** - Tempo de resposta, erros e exceções
- **Estatísticas de Uso** - Bandas mais buscadas, mais favoritadas
- **Filtros por Período** - 24h, 7 dias, 30 dias
- **Logs em Tempo Real** - Acompanhe eventos do app

### 🔔 Alertas
- **Notificações Automáticas** - Receba alertas de eventos críticos
- **Configuração Flexível** - Defina thresholds e condições
- **Múltiplos Canais** - Email, Slack (extensível)

### 📄 Relatórios
- **Exportação de Dados** - PDF, CSV, JSON
- **Agendamento** - Daily, weekly, monthly, on-demand
- **Filtros Customizados** - Personalize seus relatórios

## 🛠️ Tech Stack

### Frontend
- **React Native 0.81** - Framework mobile
- **Expo SDK 54** - Plataforma de desenvolvimento
- **TypeScript 5.9** - Type safety
- **NativeWind 4** - Tailwind CSS para React Native
- **Expo Router 6** - Navegação
- **AsyncStorage** - Persistência local

### Backend
- **Express.js** - Servidor web
- **tRPC** - RPC type-safe
- **MySQL 2** - Banco de dados
- **Drizzle ORM** - Query builder
- **Node.js** - Runtime

### Ferramentas
- **Vitest** - Testes unitários
- **Vite** - Build tool
- **pnpm** - Package manager

## 📱 Telas

| Tela | Descrição |
|------|-----------|
| **Home** | Listagem de bandas com busca |
| **Favoritos** | Bandas favoritadas pelo usuário |
| **Adicionar Banda** | Formulário para adicionar nova banda |
| **Dashboard** | Monitoramento e analytics |

## 🚀 Como Começar

### Pré-requisitos
- Node.js 18+
- pnpm
- Expo Go (para testar no celular)

### Instalação

```bash
# Clonar repositório
git clone https://github.com/ichrissilva7/lemon-papper.git
cd lemon-papper

# Instalar dependências
pnpm install

# Configurar banco de dados
pnpm db:push

# Iniciar desenvolvimento
pnpm dev
```

### Acessar o App

- **Web**: http://localhost:8081
- **Mobile**: Escaneie o QR code com Expo Go
- **Dashboard**: http://localhost:8081/dashboard

## 📊 Estrutura do Banco de Dados

### Tabelas Principais

**customBands**
- id, name, genre, state, region, description, isVerified, createdBy, createdAt, updatedAt

**events** (Analytics)
- id, sessionId, eventType, eventData, createdAt

**errors** (Analytics)
- id, sessionId, errorType, message, stack, screen, severity, createdAt

**sessions** (Analytics)
- id, sessionId, appVersion, platform, osVersion, deviceModel, startTime, endTime

**alerts**
- id, name, description, metricType, condition, threshold, notificationChannels, isActive

**reports**
- id, name, description, format, schedule, recipientEmails, filters, lastGenerated

**dashboardUsers**
- id, email, passwordHash, name, role, isActive, lastLogin

## 🧪 Testes

```bash
# Executar testes
pnpm test

# Testes com cobertura
pnpm test -- --coverage
```

## 📝 API Endpoints

### Custom Bands
- `POST /api/trpc/customBands.create` - Criar banda
- `GET /api/trpc/customBands.getAll` - Listar todas
- `GET /api/trpc/customBands.getVerified` - Listar verificadas
- `GET /api/trpc/customBands.search` - Buscar
- `PUT /api/trpc/customBands.update` - Atualizar
- `DELETE /api/trpc/customBands.delete` - Deletar

### Analytics
- `POST /api/trpc/analytics.logEvent` - Registrar evento
- `POST /api/trpc/analytics.logError` - Registrar erro
- `GET /api/trpc/analytics.getDashboardSummary` - Resumo
- `GET /api/trpc/analytics.getTopSearches` - Buscas populares
- `GET /api/trpc/analytics.getTopFavorites` - Favoritos populares

## 🎨 Design

### Paleta de Cores
- **Primary**: Verde Neon `#39FF14`
- **Background**: Preto `#000000`
- **Surface**: Cinza Escuro `#1a1a1a`
- **Text**: Branco `#FFFFFF`

### Tipografia
- **Heading**: Bold, 28-32px
- **Body**: Regular, 14-16px
- **Caption**: Regular, 12-13px

## 🔐 Segurança

- **Validação de Entrada** - Todos os campos validados
- **Sanitização** - Proteção contra XSS
- **HTTPS** - Comunicação criptografada
- **Autenticação** - Sistema de login (extensível)

## 📈 Roadmap

- [ ] Autenticação com OAuth
- [ ] Fotos de bandas
- [ ] Perfil de banda detalhado
- [ ] Integração com Spotify
- [ ] Recomendações personalizadas
- [ ] Chat comunitário
- [ ] Eventos de bandas
- [ ] Integração com redes sociais

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 👨‍💻 Autor

**ichrissilva7** - Desenvolvedor

## 📞 Suporte

Para suporte, abra uma issue no GitHub ou entre em contato através das redes sociais.

## 🙏 Agradecimentos

- Expo team pelo excelente framework
- React Native community
- Tailwind CSS team
- Drizzle ORM contributors

---

**Versão**: 1.0.0  
**Última atualização**: Fevereiro 2026  
**Status**: ✅ Em desenvolvimento ativo
