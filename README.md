# Fina — Suas Finanças 💖

Aplicativo PWA de controle financeiro pessoal (versão 6).

## Estrutura do projeto

```
FINA-APP/
├── assets/        # Imagens do app (logo)
├── css/           # styles.css — todos os estilos do app
├── fonts/         # Fontes Montserrat (400, 600, 700, 800, 900)
├── icons/         # Ícones do PWA (192, 512, apple-touch, favicon)
├── js/
│   ├── fonts-loader.js   # Pré-carregamento das fontes
│   ├── app.js            # Lógica principal do aplicativo
│   └── main.js           # Registro do service worker, modais e utilidades
├── index.html     # Página principal
├── manifest.json  # Manifesto do PWA
└── sw.js          # Service worker (offline: rede primeiro, cache como reserva)
```

## Como rodar

O app precisa ser servido por um servidor HTTP (por causa do service worker):

```
npx serve .
# ou
python3 -m http.server 8080
```

Depois abra http://localhost:8080 no navegador. No celular, use "Adicionar à tela inicial" para instalar como PWA.

## Funcionalidades

- Login e perfil com foto (crop de avatar)
- Transações com categorias personalizadas e limites mensais
- Metas, dívidas, parcelas e cartões
- Funciona offline (PWA com service worker)
- Suporte via WhatsApp
