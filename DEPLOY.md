# 🚀 Guia de Deploy para Vercel

## Opção 1: Deploy via Interface Web (Mais Fácil)

1. **Acesse o Vercel:**
   - Vá para https://vercel.com
   - Faça login ou crie uma conta (pode usar GitHub, GitLab, Bitbucket ou email)

2. **Conecte seu repositório:**
   - Clique em "Add New Project"
   - Se seu código estiver no GitHub/GitLab/Bitbucket, conecte o repositório
   - O Vercel detectará automaticamente que é um projeto Vite

3. **Configure o projeto:**
   - Framework Preset: Vite (deve ser detectado automaticamente)
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`

4. **Deploy:**
   - Clique em "Deploy"
   - Aguarde o build completar
   - Seu site estará online em alguns minutos!

## Opção 2: Deploy via CLI

1. **Instale o Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Faça login:**
   ```bash
   vercel login
   ```

3. **Inicialize o Git (se ainda não fez):**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

4. **Faça o deploy:**
   ```bash
   vercel
   ```
   
   - Siga as instruções no terminal
   - Para produção, use: `vercel --prod`

## ⚙️ Configurações Automáticas

O arquivo `vercel.json` já está configurado com:
- Build Command: `npm run build`
- Output Directory: `dist`
- Framework: Vite

O Vercel detectará automaticamente essas configurações.

## 📝 Notas Importantes

- O Vercel oferece deploy automático a cada push no repositório conectado
- O site será acessível via HTTPS automaticamente
- Você receberá uma URL única (ex: `seu-projeto.vercel.app`)
- Pode configurar um domínio personalizado depois

## 🔗 Links Úteis

- Dashboard Vercel: https://vercel.com/dashboard
- Documentação: https://vercel.com/docs

