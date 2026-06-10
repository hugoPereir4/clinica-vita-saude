# 🏥 Clínica Vita Saúde

Landing page conceitual para clínica de saúde, desenvolvida como projeto de portfólio Full Stack. O objetivo é demonstrar o desenvolvimento de uma solução WordPress profissional onde o cliente final consegue editar o conteúdo pelo painel sem conhecimento técnico.

## 📌 Status

🚧 Projeto conceitual — em desenvolvimento.

### Etapas

- ✅ Planejamento (requisitos, wireframe, repositório)
- ✅ Ambiente e base (LocalWP, WordPress, Astra Child Theme, Elementor, ACF)
- 🚧 Estrutura de dados com ACF
- 🚧 Layout com Elementor
- 🚧 Personalização com JavaScript
- 🚧 Funcionalidades (WhatsApp, formulário, mapa)
- 🚧 Finalização (SEO, otimização, documentação)

## 🛠️ Stack

- WordPress 7.0
- Astra Child Theme
- Elementor Free
- Advanced Custom Fields (ACF) Free
- JavaScript (ES6+)
- PHP 8.2

## ✅ Funcionalidades

- Landing page single-page com navegação por âncoras
- Seções: Hero, Serviços, Sobre, Depoimentos, Localização e Contato
- Campos de conteúdo editáveis via painel do WordPress (ACF)
- Botão flutuante de WhatsApp
- Formulário de contato com validação
- Embed do Google Maps
- Animações e interações customizadas em JavaScript
- Layout responsivo

## ⚙️ Como rodar localmente

**Pré-requisitos:** LocalWP instalado

1. Clone o repositório
2. Crie um novo site no LocalWP
3. Copie o conteúdo do repositório para a pasta `app/public/` do site criado
4. Ative o tema **Astra Child** em Aparência → Temas
5. Instale os plugins: Elementor Free e Advanced Custom Fields

## 📁 Estrutura do repositório

Apenas o tema filho é versionado — plugins e tema pai são instalados via painel.

```
wp-content/
└── themes/
    └── astra-child/
        ├── style.css
        ├── functions.php
        └── assets/
            ├── css/
            └── js/
README.md
REQUISITOS.md
.gitignore
```

## 💡 Decisões técnicas

- **Tema filho em vez de tema pai editado** — isola as customizações de atualizações do Astra
- **ACF para gerenciamento de conteúdo** — permite que o cliente edite textos e imagens pelo painel sem tocar em código
- **Single-page com âncoras** — landing page de conversão não deve dispersar o visitante com múltiplas páginas
- **JS customizado no tema filho** — garante controle real sobre interações sem depender exclusivamente do Elementor