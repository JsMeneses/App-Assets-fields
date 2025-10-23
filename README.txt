ULSM • IT Asset & Facilities (PWA)
==================================

Como instalar no telemóvel (Android e iOS)
------------------------------------------
1) Aloja estes ficheiros num servidor HTTPS (pode ser GitHub Pages, Netlify, Vercel ou o teu Service Apps se servir ficheiros estáticos).
2) Abre a URL no telemóvel.
3) Android/Chrome: Menu ⋮ > "Adicionar ao ecrã inicial".
   iOS/Safari: Partilhar > "Adicionar ao Ecrã Principal".
4) A app instala-se como aplicação standalone (sem barra do browser) e funciona offline básico.

Estrutura
---------
- index.html               -> App completa (SPA) mobile-first
- manifest.webmanifest     -> Metadados da PWA
- sw.js                    -> Service Worker (cache simples)
- icons/icon-192.png       -> Ícone 192x192
- icons/icon-512.png       -> Ícone 512x512

Opcional: Empacotar como app nativa
-----------------------------------
Usa Capacitor:
  npm create @capacitor/app@latest
  # copia index.html, manifest.webmanifest, sw.js e icons/ para a pasta 'app' gerada
  npx cap add android
  npx cap add ios
  npx cap open android  (Android Studio) / npx cap open ios (Xcode)

Depois compila o APK/IPA para instalar no telemóvel.

Liga ao teu DataSource
----------------------
- Substitui o objeto MOCK no index.html pelos dados do teu endpoint.
- Ou chama um endpoint REST e preenche a UI antes de chamar render*().