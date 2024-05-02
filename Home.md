Pessoa desenvolvedora, seja bem-vindx ao Atomic Theme 👋

Comece com este tutorial para lançar seu projeto em 5 minutos. Vamos construir essa startup, RÁPIDO ⚡️

1. No seu terminal 📟, execute os seguintes comandos um por um:
terminal

```
git clone https://github.com/Marc-Lou-Org/ship-fast.git [NOME_DO_SEU_APLICATIVO]
cd [NOME_DO_SEU_APLICATIVO]
git checkout supabase
npm install
git remote remove origin
npm run dev
```

O Atomic Theme ⚛️ requer Node 18.17 ou superior. 

Digite node -v no seu terminal para verificar a versão.

O `branch` principal é usado para os recursos padrão Clerk/DecapCMS/NextJS/Netlify. A branch `vercel` é usado para o servidor Vercel. A branch `gatsby` faz uso da tecnologia Clerk/DecapCMS/GatsbyJS/Netlify


2. Abra http://localhost:3000 para ver seu site. E voilà!


3. Renomeie .env.example para .env.local 🔐

Arquivo .env
Renomeie o arquivo .env.example para .env.local. Altere NEXTAUTH_SECRET para qualquer outra coisa. O conteúdo do arquivo deve parecer com isto:

env.local 

```
NEXT_PUBLIC_GA_TRACKING=
NEXT_PUBLIC_RECAPTCHA_SITE_KEY=
NEXT_PUBLIC_RECAPTCHA_SECRET_KEY=
SENDGRID_API_KEY=
```

Agora siga em frente e siga este tutorial para colocar sua startup ao vivo em 5 minutos!