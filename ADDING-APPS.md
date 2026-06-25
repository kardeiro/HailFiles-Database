# Como adicionar novos apps sem perder os existentes

Este guia mostra como adicionar novos apps ao banco de dados do HailFiles **sem nunca sobrescrever ou apagar** os apps já cadastrados. Siga exatamente os passos abaixo.

> Repositório de banco de dados: [`kardeiro/HailFiles-Database`](https://github.com/kardeiro/HailFiles-Database)
>
> Repositório da UI: [`kardeiro/HailFiles-M3-Expressive`](https://github.com/kardeiro/HailFiles-M3-Expressive)

---

## Índice

1. [Princípios importantes](#1-princípios-importantes)
2. [Visão geral do fluxo](#2-visão-geral-do-fluxo)
3. [Passo a passo seguro](#3-passo-a-passo-seguro)
4. [Onde hospedar o APK (arquivo grande)](#4-onde-hospedar-o-apk-arquivo-grande)
5. [Esquema dos arquivos JSON](#5-esquema-dos-arquivos-json)
6. [Erros comuns e como evitá-los](#6-erros-comuns-e-como-evitá-los)
7. [Checklist final](#7-checklist-final)

---

## 1. Princípios importantes

- **Cada app vive em arquivos próprios.** Nunca edite vários apps no mesmo arquivo — o HailFiles usa **um arquivo JSON por app** (`apps/<id>.json`), então adicionar um novo app é só **criar um novo arquivo**, sem mexer nos demais.
- **O índice (`index.json`) lista todos os apps.** Você só precisa **acrescentar uma linha** no array `apps` — não remova nem reordene as existentes.
- **APKs nunca entram no repo.** Eles ficam em URLs externas (GitHub Releases, CDN, etc.). O repo só guarda metadados + ícones + screenshots.
- **Use IDs únicos e estáveis.** O `id` (slug) é a chave de tudo: nome do arquivo, nome do ícone, URL de detalhes. Depois de criar, **nunca mude** o `id` — senão o app some e os links quebram.

---

## 2. Visão geral do fluxo

```
┌─────────────────────────────────────────────────────────────┐
│  1. Hospedar o APK em URL externa  (GitHub Release / CDN)   │
│         → https://.../meu-app-1.0.0.apk                     │
└─────────────────────────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────────────────────────┐
│  2. Adicionar ícone + screenshots em HailFiles-Database     │
│         → icons/<id>.png                                    │
│         → screenshots/<id>-1.png ...                        │
└─────────────────────────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────────────────────────┐
│  3. Criar apps/<id>.json  (arquivo NOVO, não edita outros)  │
│         → preencha todos os campos, inclusive a URL do APK  │
└─────────────────────────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────────────────────────┐
│  4. Adicionar UMA linha no array apps[] do index.json       │
│         → só id/name/category/icon/version/size/updated     │
└─────────────────────────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────────────────────────┐
│  5. Commit + push  →  aparece automaticamente na UI         │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Passo a passo seguro

### Passo 3.1 — Escolha o `id` (slug) do app

Regras:
- Apenas **letras minúsculas, números e hífens**. Sem espaços, sem acentos, sem `_`.
- Exemplos válidos: `casa-preta`, `spotify-lite`, `my-app-v2`.
- Exemplos inválidos: `Casa Preta`, `casa_preta`, `CasaPreta`, `casa-preta!`.

### Passo 3.2 — Hospede o APK e copie a URL

Suba o `.apk` em um destes:

- **GitHub Releases** do `HailFiles-Database`:
  - Vá em https://github.com/kardeiro/HailFiles-Database/releases/new
  - Tag: `v1.0.0-<id>-<versao>` (ex.: `v1.0.0-casa-preta-1.9.16`)
  - Anexe o APK
  - Copie a URL final — algo como `https://github.com/kardeiro/HailFiles-Database/releases/download/v1.0.0-casa-preta-1.9.16/casa-preta-1.9.16.apk`
- **CDN externa** (Cloudflare R2, Bunny, etc.): faça upload e copie a URL pública.

Guarde a URL — você vai colar no campo `file` do JSON.

### Passo 3.3 — Adicione o ícone e os screenshots

Coloque os arquivos no repo:

```
HailFiles-Database/
├── icons/
│   └── <id>.png                ← 512×512 PNG, idealmente < 50 KB
└── screenshots/
    ├── <id>-1.png              ← 720×1280 ou maior
    ├── <id>-2.png
    └── <id>-3.png              ← opcional, quantas quiser
```

- Ícone: **PNG quadrado**, preferencialmente 512×512. Use [tinypng.com](https://tinypng.com) para comprimir.
- Screenshots: **PNG ou JPG**, proporção retrato (9:16) ou paisagem. O nome segue o padrão `<id>-<numero>.png` (1, 2, 3...).

### Passo 3.4 — Crie `apps/<id>.json` (arquivo NOVO)

Crie o arquivo `apps/<id>.json` no repo. **Não copie nem edite nenhum outro `apps/*.json` existente** — o novo app vive sozinho neste arquivo.

Copie o template abaixo e preencha:

```json
{
  "id": "<id>",
  "name": "Nome do App",
  "version": "1.0.0",
  "description": "Descrição curta de 1 linha — aparece na lista.",
  "longDescription": "Descrição longa, vários parágrafos. Aparece só na tela de detalhes. Use \\n para quebrar linhas.",
  "icon": "icons/<id>.png",
  "file": "https://github.com/kardeiro/HailFiles-Database/releases/download/v1.0.0-<id>-1.0.0/<id>-1.0.0.apk",
  "size": "5.4 MB",
  "category": "apps",
  "updated": "2025-06-25",
  "author": "Autor ou empresa",
  "downloads": 0,
  "minAndroid": "Android 7.0+",
  "permissions": [
    "Internet",
    "Armazenamento",
    "Câmera"
  ],
  "changelog": [
    {
      "version": "1.0.0",
      "date": "2025-06-25",
      "changes": [
        "Versão inicial",
        "Outra mudança importante"
      ]
    }
  ],
  "screenshots": [
    "screenshots/<id>-1.png",
    "screenshots/<id>-2.png"
  ],
  "tags": ["categoria1", "categoria2"],
  "language": "Português"
}
```

> **Dica**: Para validar o JSON, cole em https://jsonlint.com antes de commitar.

### Passo 3.5 — Adicione **uma linha** ao `index.json`

Abra `index.json` no repo. Você verá algo como:

```json
{
  "version": 1,
  "updated": "2025-06-25",
  "apps": [
    {
      "id": "casa-preta",
      "name": "Casa Preta",
      "category": "apps",
      "icon": "icons/casa-preta.png",
      "version": "1.9.16",
      "size": "2.2 MB",
      "updated": "2025-06-25"
    }
  ]
}
```

**Adicione uma nova entrada no array `apps`** (depois da última, com vírgula). Não remova nada.

```json
{
  "version": 1,
  "updated": "2025-06-26",
  "apps": [
    {
      "id": "casa-preta",
      "name": "Casa Preta",
      "category": "apps",
      "icon": "icons/casa-preta.png",
      "version": "1.9.16",
      "size": "2.2 MB",
      "updated": "2025-06-25"
    },
    {
      "id": "meu-novo-app",
      "name": "Meu Novo App",
      "category": "apps",
      "icon": "icons/meu-novo-app.png",
      "version": "1.0.0",
      "size": "5.4 MB",
      "updated": "2025-06-26"
    }
  ]
}
```

> Atualize também o campo `updated` no topo (`"updated": "2025-06-26"`) com a data de hoje.

### Passo 3.6 — Commit + push

```bash
git add icons/<id>.png screenshots/<id>-*.png apps/<id>.json index.json
git commit -m "feat: add <id> v<versao>"
git push origin main
```

A UI do HailFiles vai pegar o novo app em até 5 minutos (cache do GitHub raw) ou imediatamente se o usuário clicar em "Atualizar" na top app bar.

---

## 4. Onde hospedar o APK (arquivo grande)

| Opção | Pró | Contra |
|---|---|---|
| **GitHub Releases** (mesmo repo) | Simples, gratuito, versionado | Limite 2 GB/arquivo |
| **GitHub Releases** (repo separado) | Separa binários de metadados | Mais um repo para gerenciar |
| **Cloudflare R2** | CDN global, sem egresso, barato | Requer configuração |
| **Backblaze B2** | Mais barato que S3 | Egresso limitado |
| **AWS S3 + CloudFront** | Mais robusto | Mais caro, mais setup |

Para começar, use **GitHub Releases** — é grátis e suficiente para a maioria dos casos.

---

## 5. Esquema dos arquivos JSON

### `index.json` (entrada mínima — ~150 bytes por app)

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | ✅ | Slug único (ex.: `casa-preta`) |
| `name` | string | ✅ | Nome exibido |
| `category` | string | ✅ | `apps` / `music` / `gallery` / outro |
| `icon` | string | ✅ | Caminho relativo: `icons/<id>.png` |
| `version` | string | ✅ | Versão exibida (ex.: `1.9.16`) |
| `size` | string | ✅ | Tamanho exibido (ex.: `2.2 MB`) |
| `updated` | string (YYYY-MM-DD) | ✅ | Data da última atualização |

### `apps/<id>.json` (detalhes completos)

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | ✅ | Mesmo `id` do `index.json` |
| `name` | string | ✅ | Nome exibido |
| `version` | string | ✅ | Versão |
| `description` | string | ✅ | Descrição curta (lista) |
| `longDescription` | string | ➖ | Descrição longa (detalhes). Suporta `\n` |
| `icon` | string | ✅ | `icons/<id>.png` |
| `file` | string (URL) | ✅ | URL externa do APK (botão primário) |
| `mirrors` | object[] | ➖ | Lista de mirrors: `{id, label, url, type}` |
| `size` | string | ✅ | Tamanho |
| `category` | string | ✅ | Categoria |
| `updated` | string | ✅ | Data |
| `author` | string | ➖ | Autor |
| `downloads` | number | ➖ | Contagem (informativo) |
| `minAndroid` | string | ➖ | Ex.: `Android 5.0+` |
| `requiresShizuku` | boolean | ➖ | `true` se o app precisa do Shizuku |
| `permissions` | string[] | ➖ | Lista de permissões |
| `changelog` | object[] | ➖ | Histórico de versões |
| `screenshots` | string[] | ➖ | Caminhos das screenshots |
| `tags` | string[] | ➖ | Tags para busca |
| `language` | string | ➖ | Idioma principal |
| `website` | string (URL) | ➖ | Site oficial do app |
| `sourceCode` | string (URL) | ➖ | Repositório de código fonte |

#### Formato do `mirrors`

```json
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
]
```

- `id` deve ser único dentro do array (slug).
- `label` é o texto exibido no botão.
- `type` pode ser `direct` (download direto) ou `page` (página intermediária com botão de download).
- A UI mostra o `file` como botão primário (filled) e cada mirror como botão secundário (outline). Se `file` não existir, o primeiro mirror vira o botão primário.

---

## 6. Erros comuns e como evitá-los

### ❌ Erro: "Apaguei um app sem querer"

**Causa**: Você editou o `index.json` e removeu uma entrada por engano, ou sobrescreveu o `apps/<outro-id>.json`.

**Solução**: Sempre use `git add` em arquivos específicos:
```bash
git add apps/meu-novo-app.json   # ✅ só este arquivo
# git add apps/                   # ❌ NUNCA — pode sobrescrever
```

Se acontecer, reverta com:
```bash
git log apps/<id-afetado>.json    # veja o último commit bom
git checkout <commit-sha> -- apps/<id-afetado>.json
git commit -m "fix: restore <id>"
```

### ❌ Erro: "JSON inválido"

**Causa**: Vírgula faltando/sobrando, aspas não escapadas.

**Solução**: Sempre valide em https://jsonlint.com antes de commitar. Use um editor com lint de JSON (VSCode, por exemplo, mostra erro em tempo real).

### ❌ Erro: "O app não aparece na UI"

**Causas possíveis**:
1. Esqueceu de adicionar a entrada no `index.json`.
2. O `id` no `apps/<id>.json` difere do `id` no `index.json`.
3. O caminho do `icon` está errado (deve ser `icons/<id>.png`, relativo ao repo).
4. Cache do GitHub raw (5 min) — abra em aba anônima ou clique em "Atualizar" na UI.
5. A UI está em cache (`localStorage`) — pode levar até 1 hora.

### ❌ Erro: "O ícone não carrega"

**Causas**:
- Caminho errado no JSON (deve ser `icons/<id>.png`).
- O arquivo não foi commitado (rode `git status`).
- O nome do arquivo tem espaços ou acentos (use apenas `<id>.png`).

### ❌ Erro: "O APK não baixa"

**Causas**:
- A URL no campo `file` está quebrada ou expirou.
- O GitHub Release está como rascunho (draft).
- O host externo bloqueia hotlink.

**Solução**: Abra a URL do `file` direto no navegador. Se baixar, está OK.

### ❌ Erro: "Commit de APK gigante"

**Nunca** faça `git add *.apk` ou `git add .` na raiz do repo se houver APKs soltos. Sempre hospede APKs em Releases / CDN e referencie por URL.

Se já commitou por engano:
```bash
git rm --cached <arquivo>.apk
echo "*.apk" >> .gitignore
git add .gitignore
git commit -m "chore: stop tracking APKs"
```

Para remover do histórico (se for grande):
```bash
git filter-repo --invert-paths --path <arquivo>.apk
# ou use BFG Repo-Cleaner
```

---

## 7. Checklist final

Antes de commitar um novo app, verifique:

- [ ] O `id` é único e segue o padrão (`a-z0-9-`).
- [ ] O APK está hospedado em URL HTTPS pública e **não** foi commitado no repo.
- [ ] O ícone `icons/<id>.png` existe e é PNG quadrado (preferencialmente 512×512).
- [ ] As screenshots seguem o padrão `<id>-1.png`, `<id>-2.png`, etc.
- [ ] O arquivo `apps/<id>.json` foi criado (não copiou nenhum outro).
- [ ] O JSON passou em https://jsonlint.com.
- [ ] Uma nova entrada foi **adicionada** ao array `apps` em `index.json` (sem remover nenhuma existente).
- [ ] O campo `updated` no topo do `index.json` foi atualizado para a data de hoje.
- [ ] `git add` foi feito apenas nos arquivos específicos (não `git add .`).
- [ ] Commit + push realizados.

Depois de seguir este checklist, o novo app aparece automaticamente na UI em até 5 minutos.
