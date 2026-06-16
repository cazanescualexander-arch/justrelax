# justrelax.md

Landing page pentru campania **JustRelax** — inițiativă duală de brand și HR a RELAXE (relaxe.md).

## Structură

```
/
└── index.html    # Single-page landing, zero dependențe externe (doar Google Fonts)
```

## Scopul paginii

- **Brand:** Asociază starea de relaxare cu brandul RELAXE fără a vinde direct
- **HR:** Atrage talente prin mesajul „lucrează unde te simți bine"
- Redirect blând spre [relaxe.md](https://relaxe.md) prin cele două butoane CTA

## Deployment

### Opțiunea 1 — GitHub Pages (recomandat, gratuit)
1. Push pe branch `main`
2. Settings → Pages → Source: `main` / `/ (root)`
3. Adaugă domeniu custom: `justrelax.md`
4. Activează HTTPS

### Opțiunea 2 — Cloudflare Pages
1. Conectează repo GitHub
2. Build command: *(gol)*
3. Output directory: `/`
4. Adaugă domeniu custom în Cloudflare DNS

## Configurare DNS pentru justrelax.md

```
Type    Name    Value
A       @       185.199.108.153   (GitHub Pages IP)
A       @       185.199.109.153
A       @       185.199.110.153
A       @       185.199.111.153
CNAME   www     <username>.github.io
```

---

Produs de [STEREXPERT IMPEX SRL](https://relaxe.md) · Chișinău, Moldova
