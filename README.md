# HailFiles-Database

Banco de dados do **HailFiles** — centraliza metadados de apps, ícones e screenshots. Os binários grandes (APKs, etc.) **não** ficam aqui: eles são referenciados por URL externa (CDN, GitHub Releases, etc.).

A UI principal (`HailFiles-M3-Expressive`) consome este repo em **modo lazy**: só baixa o `index.json` no início e, quando o usuário abre a tela de detalhes de um app, baixa apenas o `apps/<id>.json` daquele app. Assim o usuário nunca baixa o banco de dados inteiro.

## Estrutura

```
HailFiles-Database/
├── index.json              ← índice leve (lista mínima de todos os apps)
├── apps/
│   └── <id>.json           ← dados completos de cada app (1 arquivo por app)
├── icons/
│   └── <id>.png            ← ícone do app (usado na lista)
└── screenshots/
    └── <id>-1.png          ← screenshots mostradas na tela de detalhes
```

## Por que essa estrutura?

| Arquivo | Tamanho aprox. | Quando é baixado |
|---|---|---|
| `index.json` | ~1 KB por app | 1x ao abrir a home |
| `apps/<id>.json` | ~1-2 KB por app | só quando o usuário abre os detalhes |
| `icons/<id>.png` | ~4 KB por ícone | lazy `<img loading="lazy">` na lista |
| `screenshots/<id>-*.png` | 50-500 KB cada | só na tela de detalhes |

Mesmo com 1.000 apps no banco, o usuário que só abre a home baixa ~1 MB (`index.json` + ícones visíveis). Quem abrir detalhes de 5 apps baixa ~5 KB extras (`apps/<id>.json`) + ~1-2 MB em screenshots. **O repositório inteiro nunca é baixado.**

## Esquema

### `index.json`

```jsonc
{
  "version": 1,                  // schema version (bump quando mudar o formato)
  "updated": "2025-06-25",       // data da última atualização do índice
  "apps": [
    {
      "id": "casa-preta",        // identificador único (slug)
      "name": "Casa Preta",      // nome exibido
      "category": "apps",        // "apps" | "music" | "gallery" | outro
      "icon": "icons/casa-preta.png",   // caminho relativo neste repo
      "version": "1.9.16",
      "size": "2.2 MB",
      "updated": "2025-06-25"
    }
  ]
}
```

### `apps/<id>.json`

```jsonc
{
  "id": "casa-preta",
  "name": "Casa Preta",
  "version": "1.9.16",
  "description": "Descrição curta (1 linha).",
  "longDescription": "Descrição longa, vários parágrafos. Suporta quebra de linha \\n.",
  "icon": "icons/casa-preta.png",
  "file": "https://buzzheavier.com/...",
  "mirrors": [
    {
      "id": "buzzheavier",
      "label": "BuzzHeavier",
      "url": "https://buzzheavier.com/...",
      "type": "direct"
    },
    {
      "id": "gofile",
      "label": "Gofile",
      "url": "https://gofile.io/d/...",
      "type": "direct"
    }
  ],
  "size": "2.2 MB",
  "category": "apps",
  "updated": "2025-06-25",
  "author": "Casa Preta",
  "downloads": 0,
  "minAndroid": "Android 8.0+",
  "requiresShizuku": true,
  "permissions": ["Internet", "Armazenamento"],
  "changelog": [
    {
      "version": "1.9.16",
      "date": "2025-06-25",
      "changes": ["Correção X", "Melhoria Y"]
    }
  ],
  "screenshots": [
    "screenshots/casa-preta-1.png",
    "screenshots/casa-preta-2.png"
  ],
  "tags": ["multimídia", "filmes"],
  "language": "Português",
  "website": "",
  "sourceCode": ""
}
```

## Onde hospedar os APKs?

O campo `file` em `apps/<id>.json` aceita **qualquer URL HTTPS pública**. Para redundância, use também o campo `mirrors` (array de objetos `{id, label, url, type}`) — a UI mostra um botão primário para `file` e botões secundários para cada mirror.

Recomendações de hosts:

1. **GitHub Releases** deste mesmo repo (`HailFiles-Database`):
   - Vantagem: tudo no mesmo lugar, versionamento automático
   - Limite: 2 GB por arquivo
2. **GitHub Releases** de um repo separado (ex.: `HailFiles-Releases`):
   - Vantagem: separa binários de metadados
3. **CDN externa** (Cloudflare R2, Backblaze B2, AWS S3, Bunny CDN):
   - Vantagem: melhor performance global, sem rate limit
4. **File sharing services** (BuzzHeavier, Gofile, Mega, etc.):
   - Vantagem: gratuitos, sem setup
   - Desvantagem: links podem expirar, rate limits, anúncios
   - Recomendado usar 2+ serviços como mirrors para redundância

**Nunca commite APKs neste repo.** Use URLs externas.

## URLs canônicas (raw)

A UI consome os arquivos deste repo via GitHub raw:

```
https://raw.githubusercontent.com/kardeiro/HailFiles-Database/main/index.json
https://raw.githubusercontent.com/kardeiro/HailFiles-Database/main/apps/<id>.json
https://raw.githubusercontent.com/kardeiro/HailFiles-Database/main/icons/<id>.png
https://raw.githubusercontent.com/kardeiro/HailFiles-Database/main/screenshots/<id>-N.png
```

O cache do `raw.githubusercontent.com` é de ~5 minutos. Para invalidar imediatamente, faça commit + push e aguarde.

## Cache e atualizações

- A UI faz cache do `index.json` em `localStorage` por **1 hora** (configurável em `HailFiles-UI`).
- Para forçar atualização, o usuário pode usar o botão "Atualizar" no menu da top app bar.
- O campo `updated` em `index.json` é só informativo — a UI não usa para invalidar cache.

## Como o usuário não baixa o repo inteiro

A UI busca arquivos individualmente via HTTP `fetch()`:

1. **Home**: `fetch(index.json)` → para cada app visível, `<img src="icons/<id>.png" loading="lazy">`. Só os ícones que entram no viewport são baixados.
2. **Detalhes de um app**: `fetch(apps/<id>.json)` → só baixa o JSON daquele app. As screenshots são `<img loading="lazy">`, então só carregam quando o usuário scrolla.
3. **Download do APK**: o link `<a href="https://...apk" download>` aponta diretamente para a URL externa — não passa por este repo.

Em nenhum momento o navegador do usuário baixa o repo inteiro (`.git` ou zip). Mesmo o `git clone` é desnecessário — apenas HTTP fetch de arquivos individuais.

## Licença

Mesma do projeto HailFiles.
