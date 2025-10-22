# Formulário Premium - Sistema de Qualificação de Leads

## Visão Geral
Plataforma completa para criar formulários personalizados, qualificar clientes e gerenciar reuniões de negócios. Aplicação full-stack construída com Vite, React, TypeScript, Express e PostgreSQL.

## Tecnologias
- **Frontend**: Vite + React + TypeScript + shadcn/ui + Tailwind CSS + Wouter
- **Backend**: Express.js + TypeScript
- **Database**: PostgreSQL (Neon) com Drizzle ORM
- **Estilo**: Tailwind CSS com componentes shadcn/ui + Design System Premium

## Design Premium Implementado
### Paleta de Cores Luxuosa
- **Roxo Profundo**: `#2D1B4E` (cor principal premium)
- **Azul Real**: `#1E40AF` e `#3B82F6` (destaques)
- **Dourado**: `#F5C842` (acentos de luxo)
- **Gradientes**: Múltiplos gradientes sutis para profundidade visual

### Efeitos Visuais Premium
- **Glassmorphism**: Backdrop blur (12-20px) em cards e sidebar
- **Sombras Luxuosas**: Box-shadows em múltiplas camadas com glow effects
- **Animações Suaves**: fadeIn, slideUp, scaleIn, glow (definidas em index.css)
- **Transições**: Hover effects em todos os elementos interativos

### Componentes Redesenhados
- **Botões**: Gradientes animados, sombras luminosas, hover effects
- **Cards**: Glassmorphism com bordas sutis e sombras profundas
- **Sidebar**: Design moderno com badges premium e indicadores de página ativa
- **Tipografia**: Hierarquia clara com títulos grandes e impactantes
- **Hero Sections**: Títulos gigantes com gradientes de texto (roxo para dourado)

## Estrutura do Projeto
```
├── client/               # Frontend React
│   ├── src/
│   │   ├── components/  # Componentes React
│   │   ├── pages/       # Páginas da aplicação
│   │   ├── lib/         # Utilitários e helpers
│   │   └── integrations/ # Integrações (Supabase)
├── server/              # Backend Express
│   ├── index.ts        # Servidor principal
│   ├── routes.ts       # Rotas da API
│   ├── db.ts           # Configuração do banco
│   └── storage.ts      # Camada de dados
├── shared/             
│   └── schema.ts       # Schema compartilhado (Drizzle)
└── supabase/           # Migrações do banco
```

## Configuração do Ambiente Replit

### Vite Configuration
O projeto está configurado para funcionar no ambiente proxy do Replit:
- `allowedHosts: true`: **CRÍTICO** - Permite TODOS os hosts do Replit (domínios dinâmicos)
- HMR configurado com WSS e porta 443
- Servidor rodando em `0.0.0.0:5000`
- Porta 5000 é obrigatória (única porta não bloqueada por firewall no Replit)

### Tailwind CSS Configuration
Configurado corretamente para compilar classes do Tailwind:
- Content paths ajustados para `./client/src/**/*.{ts,tsx,js,jsx}`
- Suporta todas as classes premium customizadas
- Compila automaticamente em modo desenvolvimento

### Banco de Dados
O projeto usa PostgreSQL do Replit com variável de ambiente `DATABASE_URL`. As tabelas são:
- `forms`: Formulários criados
- `form_submissions`: Respostas dos formulários
- `form_templates`: Templates de design

### Instalação de Dependências
O projeto usa `--legacy-peer-deps` devido a conflitos entre `date-fns` v4 e `react-day-picker`:
```bash
npm install --legacy-peer-deps
```

## Desenvolvimento
```bash
npm run dev          # Inicia servidor de desenvolvimento (porta 5000)
npm run build        # Build para produção
npm run db:push      # Sincroniza schema com o banco
```

## Deploy
Configurado para deploy autoscale no Replit:
- Build: `npm run build`
- Run: `npm start` (NODE_ENV=production)

## Funcionalidades Principais
1. **Criar Formulários**: Interface drag-and-drop para criar formulários personalizados
2. **Sistema de Pontuação**: Qualificação de leads baseada em respostas
3. **Templates de Design**: Personalização visual completa
4. **Dashboard**: Análise de dados e submissões
5. **Compartilhamento**: Links públicos para formulários

## Notas Importantes
- Roteamento usa Wouter (não React Router)
- Supabase é usado apenas para storage de imagens (configuração stub no momento)
- A aplicação está em português brasileiro
- HMR pode ter pequenos delays devido ao ambiente de proxy

## Últimas Atualizações

**22 de outubro de 2025 - Página de Configurações do Supabase:**
- ✅ **Página de Configurações Completa** implementada em `/configuracoes`
- ✅ **Context do Supabase** para gerenciar credenciais dinamicamente
- ✅ **Interface para configurar**:
  - URL do projeto Supabase
  - Chave anônima (anon key)
  - Botão "Testar Conexão" para validar credenciais
  - Botão "Salvar Configurações" (salva no localStorage)
  - Botão "Limpar" para remover configurações
- ✅ **Instruções integradas**:
  - Como encontrar as credenciais no painel Supabase
  - SQL completo para criar as tabelas necessárias
- ✅ **Cliente Supabase dinâmico** que usa credenciais configuradas ou fallback
- ✅ **Design premium** mantendo o estilo roxo/dourado da plataforma

**22 de outubro de 2025 - Navegação com Header de Páginas:**
- Criado header principal com navegação entre duas páginas principais
- **Página Formulário**: Contém toda a plataforma com sidebar e funcionalidades
- **Página WhatsApp**: Nova página (estrutura criada, pronta para conteúdo)
- Navegação funcionando perfeitamente entre as seções

## Data da Importação
22 de outubro de 2025 - Fresh GitHub Import para Replit

## Status - Importação Replit Concluída ✅
✅ Configuração completa para Replit
✅ Dependências instaladas (com --legacy-peer-deps)
✅ Servidor rodando na porta 5000
✅ Banco de dados PostgreSQL conectado (DATABASE_URL configurado)
✅ Schema do banco sincronizado (npm run db:push)
✅ Frontend funcionando com componentes shadcn/ui
✅ Workflow configurado: `npm run dev` na porta 5000
✅ Deploy configurado para autoscale (build + npm start)
✅ .gitignore criado para Node.js
✅ Production mode implementado (server/index.ts detecta NODE_ENV)
✅ allowedHosts: true configurado no vite.config.ts (crítico para Replit)
✅ Aplicação testada e funcionando perfeitamente
✅ Design premium roxo/dourado carregado corretamente

## Notas da Configuração Replit

### ⚠️ CORREÇÃO CRÍTICA - "Blocked request"
**Problema:** Vite bloqueia requisições com erro "This host is not allowed"
**Solução Permanente Aplicada:**
```typescript
// vite.config.ts - NUNCA REMOVER allowedHosts!
server: {
  host: "0.0.0.0",
  port: 5000,
  allowedHosts: true,  // ← ESSENCIAL! Permite todos os domínios dinâmicos do Replit
  hmr: { clientPort: 443, protocol: 'wss' }
}
```
Esta configuração `allowedHosts: true` é **OBRIGATÓRIA** porque o Replit usa domínios dinâmicos que mudam a cada deploy/export. Sem isso, você verá erros de "Blocked request".

### Outras Configurações
- Vite configurado para `host: "0.0.0.0"` e `port: 5000`
- HMR configurado com WSS na porta 443
- DATABASE_URL configurado com certificados auto-assinados aceitos (`pipelineTLS: false`)
- Instalação de dependências requer `--legacy-peer-deps` devido a conflitos de versão do date-fns
- Workflow configurado para `npm run dev` na porta 5000

### 🔧 Correção de Upload de Logo
**Problema:** Erro ENOENT ao fazer upload de logo - pasta não existia  
**Solução Aplicada em server/routes.ts:**
```typescript
import fs from "fs";

const uploadsDir = path.join(__dirname, "..", "client", "public", "uploads", "logos");
if (!fs.existsSync(uploadsDir)) {
  fs.mkdirSync(uploadsDir, { recursive: true });
}
```
A pasta agora é criada automaticamente ao iniciar o servidor, garantindo que uploads funcionem sem erros.

### 🎨 Campos de Input para Códigos de Cores
**Melhoria:** Adicionados campos de texto editáveis para códigos de cores  
**Localização:** client/src/components/design/ColorPicker.tsx  
**Funcionalidade:**
- Cada seletor de cor agora tem um campo de input ao lado do botão visual
- Você pode digitar ou colar códigos HSL diretamente (ex: `hsl(221, 83%, 53%)`)
- Facilita copiar e aplicar a mesma cor em múltiplos campos
- Sincronização bidirecional: mudanças no seletor visual atualizam o input e vice-versa
- Validação automática do formato HSL

### 📋 Templates Prontos - Fresh Import (22 de outubro de 2025)
**Status:** Templates inseridos com sucesso no banco de dados PostgreSQL

**Templates Disponíveis:**
1. ✅ **Template Moderno Azul** - Design profissional com tons de azul (Inter)
2. ✅ **Template Roxo Premium** - Design luxuoso com paleta roxa e dourada (Poppins)
3. ✅ **Template Verde Natureza** - Design clean com tons de verde (Roboto)
4. ✅ **Template Laranja Vibrante** - Design energético com tons de laranja (Montserrat)

**Como Usar:**
1. Acesse a página "Criar formulário" (`/admin`)
2. Clique na aba **"Templates"** (ao lado de "Perguntas" e "Design")
3. Escolha um dos 4 templates disponíveis
4. Clique em "Usar Template" para aplicar o design e perguntas prontas

**API Endpoint:** `GET /api/templates` - Funcionando perfeitamente ✅

Todos os templates incluem:
- Configuração completa de design (cores, tipografia, espaçamento)
- Perguntas prontas com sistema de pontuação
- Podem ser aplicados na aba "Templates" ao criar um formulário


## Avisos
- **HMR DESABILITADO**: O Hot Module Replacement foi desabilitado porque causava recarregamentos constantes no Replit
- Para ver mudanças no código, você precisa recarregar a página manualmente (F5)
- Em produção, o servidor usa `serveStatic()` automaticamente quando NODE_ENV=production
- Dependências instaladas com `npm install --legacy-peer-deps` devido a conflitos do date-fns v4
