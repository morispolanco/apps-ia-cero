# Aplicaciones Web de Inteligencia Artificial que Puedes Hacer Sin Gastar un Solo Centavo

Plataforma desplegable en **Vercel** con 30 proyectos de aplicaciones web de IA que se construyen y lanzan con **Q0.00 / US$0.00** usando exclusivamente capas gratuitas (Vercel/Cloudflare Pages, Gemini/OpenRouter `:free`/Groq, Web Speech API y almacenamiento en navegador o Supabase/Upstash free tier). Cada blueprint completo (arquitectura + stack Q0 + prompt maestro + plan de monetización) se vende en exclusiva (1 de 1) por **Q250.00 GTQ** vía **Stripe Checkout**.

## Despliegue en Vercel
1. Sube la carpeta raíz completa del ZIP (`api/`, `public/`, `private_plans/`, `package.json`, `vercel.json`).
2. Configura `STRIPE_SECRET_KEY` y `SITE_URL` en *Environment Variables*.
3. Conecta **Upstash Redis** en la pestaña *Storage* para marcar permanentemente cada plano como `VENDIDO` al descargarse.
4. Haz **Redeploy** y prueba `https://tu-dominio.vercel.app/api/status`.
