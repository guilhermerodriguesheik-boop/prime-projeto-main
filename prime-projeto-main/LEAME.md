
# 🚛 PRIME GROUP - Instruções para Rodar Localmente

Este projeto foi desenvolvido para funcionar como um Web App (PWA) e está configurado para rodar localmente com **Vite** e **React**.

## 📋 Pré-requisitos
- **Node.js** (v18 ou superior) instalado no seu computador.
- Um editor de código (como o **VS Code**).

## 🚀 Como Iniciar

1. **Extraia os arquivos**: Se você usou o script `setup_projeto.py`, os arquivos já estarão na pasta.
2. **Abra o Terminal**: Navegue até a pasta do projeto.
3. **Instale as dependências**:
   ```bash
   npm install
   ```
4. **Inicie o servidor de desenvolvimento**:
   ```bash
   npm run dev
   ```
5. **Acesse o App**: O terminal mostrará um link (geralmente `http://localhost:5173`). Abra-o no seu navegador.

## 📱 Transformando em App de Celular (APK)
Este projeto usa a estrutura compatível com **Capacitor**. Para gerar um APK:
1. Instale o Capacitor: `npm install @capacitor/core @capacitor/cli @capacitor/android`
2. Inicialize: `npx cap init`
3. Adicione o Android: `npx cap add android`
4. Gere o build: `npm run build`
5. Sincronize: `npx cap copy`
6. Abra no Android Studio: `npx cap open android`

## 💾 Armazenamento

- **Sem configuração:** os dados ficam no **LocalStorage** do navegador (modo local). O header mostra "Local Mode".
- **Com Supabase:** os dados são carregados e salvos na nuvem. O header mostra "Online".

### Como ativar a base de dados online (Supabase)

1. Crie uma conta e um projeto em [supabase.com](https://supabase.com).
2. No dashboard do projeto, vá em **SQL Editor** e execute o conteúdo do arquivo `supabase/migrations/00001_initial_schema.sql` (copia e cola o SQL inteiro e rode).
3. Em **Project Settings** > **API**, copie:
   - **Project URL**
   - **anon public** (chave pública)
4. Na pasta do projeto, crie o arquivo `.env.local` (copie de `.env.example`) e preencha:
   ```
   VITE_SUPABASE_URL=https://xxxxx.supabase.co
   VITE_SUPABASE_ANON_KEY=eyJhbGc...
   ```
5. Reinicie o app (`npm run dev`). Na primeira vez com a base vazia, o app carregará vazio; use normalmente e os dados passarão a ser salvos online.
