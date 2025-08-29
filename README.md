# Espelho estático de https://training-app-8.preview.emergentagent.com/

Este repositório contém um espelho **estático** gerado com `wget`.
Não inclui backend, bases de dados ou o código-fonte original (apenas o HTML/CSS/JS que o browser recebe).

## Publicação no GitHub Pages
1. No GitHub: Settings → Pages → Build and deployment: **Deploy from a branch**
2. Branch: `main`, Folder: `/root`, **Save**
3. URL: `https://missionariopt.github.io/treinosgui/`

### Notas
- `.nojekyll` evita interferências do Jekyll.
- `404.html` garante fallback de rotas (SPA) para `index.html`.
- Partes que dependam de login/APIs privadas podem não funcionar.
