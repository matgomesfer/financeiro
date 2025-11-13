# 💰 Aplicativo Financeiro

Um aplicativo completo para controle financeiro pessoal, onde você pode gerenciar suas receitas, gastos e dívidas de forma simples e intuitiva.

## 🚀 Funcionalidades

- **Dashboard**: Visualize seu saldo atual, total de receitas, gastos e dívidas pendentes
- **Receitas**: Registre todas as suas entradas de dinheiro
- **Gastos**: Controle seus gastos com categorias opcionais
- **Dívidas**: Gerencie suas dívidas, acompanhe o progresso de pagamento e marque como pagas

## 📦 Instalação

1. Instale as dependências:
```bash
npm install
```

2. Inicie o servidor de desenvolvimento:
```bash
npm run dev
```

3. Abra o navegador em `http://localhost:5173`

## 🛠️ Tecnologias

- React 18
- TypeScript
- Vite
- Lucide React (ícones)
- LocalStorage (persistência de dados)

## 💾 Armazenamento

Todos os dados são salvos localmente no navegador usando LocalStorage. Seus dados permanecem privados e não são enviados para nenhum servidor.

## 📱 Responsivo

O aplicativo é totalmente responsivo e funciona bem em dispositivos móveis, tablets e desktops.

## 🚀 Deploy para Vercel

### Método 1: Via Interface Web (Recomendado)

1. Acesse [vercel.com](https://vercel.com) e faça login
2. Clique em "Add New Project"
3. Conecte seu repositório Git (GitHub/GitLab/Bitbucket)
4. O Vercel detectará automaticamente o projeto Vite
5. Clique em "Deploy" e aguarde

### Método 2: Via CLI

```bash
# Instale o Vercel CLI
npm install -g vercel

# Faça login
vercel login

# Deploy
vercel

# Para produção
vercel --prod
```

O projeto já está configurado com `vercel.json` para deploy automático.

