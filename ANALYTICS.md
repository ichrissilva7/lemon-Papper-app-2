# Central de Monitoramento - Documentação Completa

## 🎯 Visão Geral

A central de monitoramento do Lemon Papper fornece **100% de cobertura** de analytics, rastreando:

- **Eventos de Usuário**: Buscas, favoritos, navegação
- **Performance**: Tempo de resposta, uso de memória
- **Erros**: Exceções, crashes, validações
- **Sessões**: Duração, dispositivo, plataforma
- **Agregações**: Dados consolidados por período

## 📊 Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                    Lemon Papper App                         │
│  (iOS/Android/Web - React Native + Expo)                   │
└────────────────┬────────────────────────────────────────────┘
                 │ Envia eventos
                 ▼
┌─────────────────────────────────────────────────────────────┐
│                    Backend API (tRPC)                       │
│  - Endpoints de coleta de dados                            │
│  - Validação e processamento                               │
│  - Agregação de dados                                      │
└────────────────┬────────────────────────────────────────────┘
                 │ Armazena
                 ▼
┌─────────────────────────────────────────────────────────────┐
│                   PostgreSQL Database                       │
│  - events, performanceMetrics, errors                      │
│  - userSessions, searchAnalytics, favoriteAnalytics        │
│  - dailyAggregates                                         │
└─────────────────────────────────────────────────────────────┘
                 │ Consulta
                 ▼
┌─────────────────────────────────────────────────────────────┐
│              Dashboard Web (React + Recharts)               │
│  - Gráficos em tempo real                                  │
│  - KPIs e métricas                                         │
│  - Filtros por período                                     │
└─────────────────────────────────────────────────────────────┘
```

## 🗄️ Estrutura do Banco de Dados

### Tabelas de Coleta

#### `events`
Rastreia todos os eventos do usuário.

```sql
CREATE TABLE events (
  id INT PRIMARY KEY AUTO_INCREMENT,
  sessionId VARCHAR(64) NOT NULL,
  eventType ENUM('app_open', 'app_close', 'search', 'favorite_add', 'favorite_remove', 'screen_view', 'error'),
  eventData JSON,
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### `performanceMetrics`
Rastreia métricas de performance do app.

```sql
CREATE TABLE performanceMetrics (
  id INT PRIMARY KEY AUTO_INCREMENT,
  sessionId VARCHAR(64) NOT NULL,
  metricType ENUM('api_response_time', 'screen_load_time', 'memory_usage', 'battery_drain'),
  value DECIMAL(10, 2) NOT NULL,
  unit VARCHAR(32) NOT NULL,
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### `errors`
Rastreia erros e exceções.

```sql
CREATE TABLE errors (
  id INT PRIMARY KEY AUTO_INCREMENT,
  sessionId VARCHAR(64) NOT NULL,
  errorType VARCHAR(255) NOT NULL,
  message TEXT NOT NULL,
  stack TEXT,
  screen VARCHAR(255),
  severity ENUM('low', 'medium', 'high', 'critical') DEFAULT 'medium',
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### `userSessions`
Rastreia sessões de usuário.

```sql
CREATE TABLE userSessions (
  id INT PRIMARY KEY AUTO_INCREMENT,
  sessionId VARCHAR(64) NOT NULL UNIQUE,
  deviceId VARCHAR(255),
  platform ENUM('ios', 'android', 'web') NOT NULL,
  appVersion VARCHAR(32),
  osVersion VARCHAR(32),
  startTime TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  endTime TIMESTAMP,
  duration INT,
  eventCount INT DEFAULT 0,
  errorCount INT DEFAULT 0,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### `searchAnalytics`
Rastreia buscas realizadas.

```sql
CREATE TABLE searchAnalytics (
  id INT PRIMARY KEY AUTO_INCREMENT,
  sessionId VARCHAR(64) NOT NULL,
  query VARCHAR(255) NOT NULL,
  resultsCount INT NOT NULL,
  selectedResult VARCHAR(255),
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### `favoriteAnalytics`
Rastreia favoritos adicionados/removidos.

```sql
CREATE TABLE favoriteAnalytics (
  id INT PRIMARY KEY AUTO_INCREMENT,
  sessionId VARCHAR(64) NOT NULL,
  bandId VARCHAR(64) NOT NULL,
  bandName VARCHAR(255) NOT NULL,
  action ENUM('added', 'removed') NOT NULL,
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### `dailyAggregates`
Agregações diárias para performance.

```sql
CREATE TABLE dailyAggregates (
  id INT PRIMARY KEY AUTO_INCREMENT,
  date VARCHAR(10) NOT NULL,
  totalSessions INT DEFAULT 0,
  totalEvents INT DEFAULT 0,
  totalErrors INT DEFAULT 0,
  avgSessionDuration DECIMAL(10, 2),
  topSearches JSON,
  topFavorites JSON,
  platformBreakdown JSON,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 🔌 Endpoints de Analytics

### Coleta de Dados

#### `POST /api/trpc/analytics.logEvent`
Registra um evento.

```json
{
  "input": {
    "sessionId": "session-123456789",
    "eventType": "search",
    "eventData": {
      "query": "rock",
      "resultsCount": 5
    }
  }
}
```

#### `POST /api/trpc/analytics.logError`
Registra um erro.

```json
{
  "input": {
    "sessionId": "session-123456789",
    "errorType": "NetworkError",
    "message": "Failed to fetch data",
    "stack": "...",
    "severity": "high"
  }
}
```

#### `POST /api/trpc/analytics.createSession`
Cria uma nova sessão.

```json
{
  "input": {
    "sessionId": "session-123456789",
    "platform": "ios",
    "appVersion": "1.0.0"
  }
}
```

#### `POST /api/trpc/analytics.endSession`
Finaliza uma sessão.

```json
{
  "input": {
    "sessionId": "session-123456789",
    "duration": 3600,
    "eventCount": 42,
    "errorCount": 2
  }
}
```

### Consulta de Dados

#### `GET /api/trpc/analytics.getDashboardSummary`
Retorna resumo do dashboard.

```json
{
  "result": {
    "data": {
      "totalSessions": 150,
      "totalEvents": 2500,
      "totalErrors": 15,
      "topSearches": [
        { "query": "rock", "count": 45 },
        { "query": "indie", "count": 38 }
      ],
      "topFavorites": [
        { "bandId": "1", "bandName": "Os Urbanos", "count": 120 }
      ],
      "avgResponseTime": 245.5
    }
  }
}
```

#### `GET /api/trpc/analytics.getTopSearches`
Retorna buscas mais populares.

```json
{
  "result": {
    "data": [
      { "query": "rock", "count": 45 },
      { "query": "indie", "count": 38 },
      { "query": "rap", "count": 32 }
    ]
  }
}
```

#### `GET /api/trpc/analytics.getTopFavorites`
Retorna bandas mais favoritadas.

```json
{
  "result": {
    "data": [
      { "bandId": "1", "bandName": "Os Urbanos", "count": 120 },
      { "bandId": "2", "bandName": "Luz Submersa", "count": 95 }
    ]
  }
}
```

#### `GET /api/trpc/analytics.getErrorStats`
Retorna estatísticas de erros.

```json
{
  "result": {
    "data": [
      { "severity": "low", "count": 5 },
      { "severity": "medium", "count": 8 },
      { "severity": "high", "count": 2 }
    ]
  }
}
```

## 📱 Integração no App

### Usando o Hook `useAnalytics`

```typescript
import { useAnalytics } from '@/hooks/use-analytics';

export default function MyScreen() {
  const { logEvent, logSearch, logFavorite, logError } = useAnalytics();

  const handleSearch = (query: string) => {
    logSearch(query, resultsCount);
  };

  const handleFavorite = (band: Band) => {
    logFavorite(band.id, band.name, 'added');
  };

  const handleError = (error: Error) => {
    logError('SearchError', error.message, error.stack);
  };

  return (
    // Component JSX
  );
}
```

### Eventos Automáticos

- `app_open`: Disparado quando o app é aberto
- `app_close`: Disparado quando o app é fechado
- `screen_view`: Disparado ao navegar para uma tela
- `search`: Disparado quando o usuário busca
- `favorite_add`: Disparado quando um favorito é adicionado
- `favorite_remove`: Disparado quando um favorito é removido
- `error`: Disparado quando um erro ocorre

## 📊 Dashboard

O dashboard está disponível em `/dashboard` e fornece:

### KPIs
- Sessões ativas
- Total de eventos
- Total de erros
- Tempo médio de resposta

### Gráficos
- Buscas mais populares (gráfico de barras)
- Bandas mais favoritadas (gráfico de barras)
- Distribuição de erros (gráfico de pizza)

### Filtros
- Últimas 24 horas
- Últimos 7 dias
- Últimos 30 dias

### Auto-atualização
Os dados são atualizados a cada 30 segundos automaticamente.

## 🔒 Segurança

- Todos os endpoints de analytics são públicos (`publicProcedure`)
- Dados sensíveis não são coletados (senhas, tokens)
- IDs de sessão são gerados aleatoriamente
- Dados são agregados por período para privacidade

## 📈 Próximas Melhorias

- [ ] Autenticação no dashboard
- [ ] Alertas em tempo real
- [ ] Exportação de relatórios
- [ ] Comparação de períodos
- [ ] Análise de funil
- [ ] Segmentação de usuários
- [ ] Previsões com ML
- [ ] Integração com Slack/Email

## 🚀 Deployment

### Backend
O backend está integrado ao projeto Lemon Papper e é deployado junto com o app.

### Dashboard
Para fazer deploy do dashboard:

```bash
cd dashboard
npm run build
# Copiar arquivos de dist para servidor web
```

## 📞 Suporte

Para dúvidas ou problemas com a central de monitoramento, consulte a documentação do servidor em `server/README.md`.
