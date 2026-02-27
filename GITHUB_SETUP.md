# Integração com GitHub - Lemon Papper

Este documento contém as instruções para fazer push do projeto Lemon Papper para o GitHub.

## Pré-requisitos

1. **Conta GitHub** - Você já tem: `ichrissilva7`
2. **Git instalado** - Já está configurado no projeto
3. **Token de Acesso Pessoal (PAT)** - Crie em: https://github.com/settings/tokens

## Passos para Fazer Push

### 1. Criar Repositório no GitHub

1. Acesse https://github.com/new
2. Preencha os dados:
   - **Repository name**: `lemon-papper` (ou o nome que preferir)
   - **Description**: `Aplicativo mobile para descoberta de bandas brasileiras`
   - **Visibility**: Escolha entre `Public` ou `Private`
   - **Initialize repository**: Deixe desmarcado (já temos commits locais)

3. Clique em "Create repository"

### 2. Adicionar Remote do GitHub

Após criar o repositório, você receberá um URL. Execute no terminal:

```bash
cd /home/ubuntu/lemon-papper

# Remover remote antigo
git remote remove origin

# Adicionar novo remote do GitHub
git remote add origin https://github.com/ichrissilva7/lemon-papper.git

# Verificar se foi adicionado
git remote -v
```

### 3. Fazer Push para GitHub

```bash
cd /home/ubuntu/lemon-papper

# Fazer push da branch main
git branch -M main
git push -u origin main
```

Quando solicitado, use:
- **Username**: `ichrissilva7`
- **Password**: Cole seu Personal Access Token (PAT)

## Criar Token de Acesso Pessoal

1. Acesse https://github.com/settings/tokens
2. Clique em "Generate new token" → "Generate new token (classic)"
3. Preencha:
   - **Note**: `Lemon Papper Push`
   - **Expiration**: Escolha um período (ex: 90 dias)
   - **Scopes**: Marque `repo` (acesso completo a repositórios)
4. Clique em "Generate token"
5. **Copie o token** (você não poderá vê-lo novamente)

## Após o Push

Seu repositório estará em: `https://github.com/ichrissilva7/lemon-papper`

### Próximas ações recomendadas:

1. **Adicionar README.md** - Descrever o projeto
2. **Adicionar LICENSE** - Escolher uma licença (MIT, Apache 2.0, etc)
3. **Configurar GitHub Actions** - CI/CD para testes automáticos
4. **Adicionar Issues e Discussions** - Para gerenciar features e bugs

## Estrutura do Projeto

```
lemon-papper/
├── app/                    # Telas e rotas do app
│   └── (tabs)/
│       ├── index.tsx       # Home Screen
│       ├── favorites.tsx   # Favoritos Screen
│       └── add-band.tsx    # Adicionar Banda Screen
├── components/             # Componentes reutilizáveis
├── server/                 # Backend (tRPC, APIs)
├── drizzle/               # Migrações do banco de dados
├── hooks/                 # Hooks customizados
├── lib/                   # Utilitários
├── assets/                # Imagens e ícones
├── dashboard/             # Dashboard de monitoramento
└── package.json           # Dependências
```

## Troubleshooting

**Erro: "fatal: remote origin already exists"**
```bash
git remote remove origin
git remote add origin https://github.com/ichrissilva7/lemon-papper.git
```

**Erro: "Permission denied (publickey)"**
- Use HTTPS ao invés de SSH
- Verifique se seu token PAT está correto

**Erro: "fatal: 'origin' does not appear to be a 'git' repository"**
```bash
git remote -v  # Verificar remotes configurados
git remote add origin https://github.com/ichrissilva7/lemon-papper.git
```

## Dúvidas?

Para mais informações sobre GitHub, consulte:
- https://docs.github.com/pt/get-started
- https://docs.github.com/pt/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token
