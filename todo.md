# Lemon Papper - TODO

## Funcionalidades Principais
- [x] Implementar Home Screen com listagem de bandas
- [x] Implementar barra de busca com filtro por nome e genero
- [x] Implementar sistema de favoritos com AsyncStorage
- [x] Criar Favorites Screen com listagem de bandas favoritadas
- [x] Implementar Tab Navigation (Home e Favoritos)
- [x] Criar icones para tab bar
- [x] Aplicar paleta de cores (verde neon #39FF14 e fundo preto)
- [x] Implementar feedback visual ao pressionar botoes
- [x] Gerar logo do aplicativo
- [x] Atualizar app.config.ts com branding

## Testes
- [ ] Testar busca por nome de banda
- [ ] Testar busca por gênero
- [ ] Testar adicionar/remover favoritos
- [ ] Testar persistência de favoritos
- [ ] Testar navegação entre abas
- [ ] Testar responsividade em diferentes tamanhos de tela


## Central de Monitoramento (100%)

### Backend de Coleta de Dados
- [x] Criar tabelas de analytics no banco de dados (eventos, erros, performance)
- [x] Implementar endpoints para coleta de eventos do app
- [x] Implementar endpoints para coleta de erros e exceções
- [x] Implementar endpoints para coleta de métricas de performance
- [x] Implementar endpoints para coleta de dados de uso (sessões, usuários)
- [x] Criar sistema de agregação de dados em tempo real

### Dashboard Web de Monitoramento
- [x] Criar projeto web para a central de monitoramento
- [x] Implementar página de visão geral (overview)
- [x] Implementar gráficos de usuários ativos
- [x] Implementar gráficos de bandas mais buscadas
- [x] Implementar gráficos de bandas mais favoritadas
- [x] Implementar gráficos de performance (tempo de resposta)
- [x] Implementar gráficos de erros e exceções
- [x] Implementar filtros por período (hoje, 7 dias, 30 dias)
- [x] Implementar mapa de calor de atividades
- [x] Implementar logs em tempo real

### Integração no App Lemon Papper
- [x] Adicionar coleta de eventos de busca
- [x] Adicionar coleta de eventos de favoritos
- [x] Adicionar coleta de eventos de navegação
- [x] Adicionar coleta de métricas de performance
- [x] Adicionar tratamento e envio de erros
- [x] Adicionar coleta de dados de sessão do usuário
- [x] Implementar fila de eventos offline

### Testes e Validação
- [x] Testar coleta de eventos
- [x] Testar coleta de erros
- [x] Testar coleta de performance
- [x] Testar dashboard em tempo real
- [x] Testar filtros e agregações


## Melhorias na Central de Monitoramento

### Autenticação no Dashboard
- [ ] Criar tabela de usuários admin no banco de dados
- [ ] Implementar endpoint de login com JWT
- [ ] Implementar endpoint de logout
- [ ] Adicionar proteção de rotas no dashboard
- [ ] Criar página de login no dashboard
- [ ] Adicionar persistência de sessão com localStorage
- [ ] Implementar refresh token

### Alertas em Tempo Real
- [ ] Criar tabela de configuração de alertas
- [ ] Implementar endpoint para criar alertas
- [ ] Implementar endpoint para listar alertas
- [ ] Criar sistema de monitoramento de métricas
- [ ] Implementar notificações por email
- [ ] Implementar notificações por Slack
- [ ] Adicionar UI para gerenciar alertas no dashboard
- [ ] Implementar histórico de alertas disparados

### Exportação de Relatórios
- [ ] Implementar geração de PDF com gráficos
- [ ] Implementar exportação para CSV
- [ ] Criar endpoint para download de relatórios
- [ ] Adicionar filtros de período na exportação
- [ ] Adicionar UI para download no dashboard
- [ ] Implementar agendamento de relatórios
- [ ] Adicionar envio de relatórios por email


## Sistema de Adição de Bandas Customizadas

### Backend
- [x] Criar tabela de bandas customizadas no banco de dados
- [x] Implementar endpoint para criar nova banda
- [x] Implementar endpoint para listar bandas customizadas
- [x] Implementar endpoint para editar banda
- [x] Implementar endpoint para deletar banda
- [x] Adicionar validação de dados

### Frontend
- [x] Criar tela de adição de banda (modal/sheet)
- [x] Implementar formulário com campos (nome, gênero, região)
- [x] Adicionar validação de formulário
- [x] Implementar feedback visual (loading, sucesso, erro)
- [x] Criar tela de gerenciamento de bandas customizadas
- [x] Integrar bandas customizadas na listagem principal

### Funcionalidades
- [x] Permitir adicionar banda com nome e região
- [x] Permitir editar banda existente
- [x] Permitir deletar banda
- [x] Sincronizar com servidor
- [x] Persistir localmente com AsyncStorage
