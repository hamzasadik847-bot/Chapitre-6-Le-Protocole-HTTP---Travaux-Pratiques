# 📘 Correction — Chapitre 6 : Le Protocole HTTP

> Module : Réseaux & Web  
> Étudiant : Hamza SADIK

---

## Table des matières

- TP 1 — Exploration avec les DevTools
- TP 2 — Maîtrise de cURL
- TP 3 — API REST avec JavaScript
- TP 4 — Analyse des Headers de Sécurité
- TP 5 — Cache HTTP
- Exercices Récapitulatifs

---

## TP 1 — Exploration avec les DevTools

### 1.2 Observer une requête simple

Étapes effectuées :
1. Ouverture de Chrome → F12 → onglet Network
2. Activation de "Preserve log"
3. Navigation vers `https://httpbin.org/get`
4. Clic sur la requête dans la liste

---

> ❓ Question : Quel est le code de statut ?

✅ Réponse :  
Le code de statut est `200 OK`.  
Cela signifie que le serveur a bien reçu la requête et a pu y répondre sans erreur.

---

> ❓ Question : Quels headers de requête sont envoyés ?

✅ Réponse :  
Les headers suivants sont envoyés automatiquement par le navigateur :

```
Host: httpbin.org
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Encoding: gzip, deflate, br
Accept-Language: fr-FR,fr;q=0.9,en;q=0.8
Connection: keep-alive
```

| Header | Rôle |
|--------|------|
| `Host` | Identifie le serveur cible |
| `User-Agent` | Décrit le navigateur et le système utilisé |
| `Accept` | Types de contenu acceptés en réponse |
| `Accept-Encoding` | Algorithmes de compression supportés |
| `Accept-Language` | Langue préférée de l'utilisateur |
| `Connection` | Maintien de la connexion TCP active |

---

> ❓ Question : Quel est le Content-Type de la réponse ?

✅ Réponse :  
Le Content-Type de la réponse est `application/json`.  
httpbin retourne un objet JSON qui décrit la requête qu'il a reçue (headers, IP, URL, etc.).

---

### 1.3 Tester différentes méthodes — Tableau récapitulatif

Remplissez le tableau :

| URL | Méthode | Code | Content-Type |
|-----|---------|------|--------------|
| `httpbin.org/get` | GET | `200 OK` | `application/json` |
| `httpbin.org/post` | POST | `200 OK` | `application/json` |
| `httpbin.org/status/201` | GET | `201 Created` | `text/html; charset=utf-8` |

---

### 1.4 Observer les codes de statut

Résultats obtenus pour chaque URL :

| URL testée | Méthode | Code obtenu | Signification |
|------------|---------|-------------|---------------|
| `httpbin.org/status/200` | GET | `200 OK` | Requête réussie |
| `httpbin.org/status/404` | GET | `404 Not Found` | Ressource introuvable |
| `httpbin.org/status/500` | GET | `500 Internal Server Error` | Erreur côté serveur |
| `httpbin.org/redirect/3` | GET | `302 → 302 → 302 → 200` | 3 redirections puis succès |

> 💡 Analyse : Les codes `2xx` = succès, `3xx` = redirection, `4xx` = erreur client, `5xx` = erreur serveur.

---

## TP 2 — Maîtrise de cURL

### 2.1 Requête GET simple

Commandes exécutées :
```bash
curl https://httpbin.org/get
curl -i https://httpbin.org/get
curl -v https://httpbin.org/get
```

---

> ❓ Question : Quelle est la différence entre `-i` et `-v` ?

✅ Réponse :

| Option | Ce qu'elle affiche | Quand l'utiliser |
|--------|-------------------|-----------------|
| `-i` | Les headers de la réponse + le corps | Vérifier rapidement les en-têtes renvoyés par le serveur |
| `-v` | Tout : connexion TCP, handshake TLS, headers de requête ET de réponse | Déboguer une connexion qui échoue |

Exemple concret :
```bash
# -i : on voit uniquement la réponse du serveur
curl -i https://httpbin.org/get
# → HTTP/2 200
# → content-type: application/json
# → { ... corps JSON ... }

# -v : on voit tout l'échange, y compris ce que le client envoie
curl -v https://httpbin.org/get
# → * Trying 54.208.x.x:443...
# → * SSL connection using TLSv1.3
# → > GET /get HTTP/2            ← requête envoyée
# → > Host: httpbin.org
# → < HTTP/2 200                 ← réponse reçue
# → < content-type: application/json
```

> En résumé : `-i` montre la réponse, `-v` montre tout l'échange dans les deux sens.

---

### 2.5 Exercice avancé — Commande cURL complète

Consigne : Écrire une commande cURL qui :
1. Envoie une requête POST à `https://httpbin.org/post`
2. Avec le header `Content-Type: application/json`
3. Avec le header `X-Custom-Header: MonHeader`
4. Avec le body `{"action": "test", "value": 42}`
5. Affiche les headers de réponse

✅ Réponse :

```bash
curl -X POST https://httpbin.org/post \
     -H "Content-Type: application/json" \
     -H "X-Custom-Header: MonHeader" \
     -d '{"action": "test", "value": 42}' \
     -D -
```

Explication de chaque option :

| Option | Rôle |
|--------|------|
| `-X POST` | Force la méthode HTTP POST |
| `-H "Content-Type: application/json"` | Déclare que le corps est du JSON |
| `-H "X-Custom-Header: MonHeader"` | Ajoute un header personnalisé |
| `-d '{"action": "test", "value": 42}'` | Définit le corps de la requête |
| `-D -` | Affiche les headers de réponse dans le terminal |

Réponse attendue de httpbin :
```json
{
  "headers": {
    "Content-Type": "application/json",
    "X-Custom-Header": "MonHeader"
  },
  "json": {
    "action": "test",
    "value": 42
  },
  "method": "POST"
}
```

---

## TP 3 — API REST avec JavaScript

### Exercice pratique

Consigne : Créer une fonction `fetchWithRetry(url, options, maxRetries)` qui :
1. Effectue une requête HTTP
2. En cas d'erreur 5xx, réessaie jusqu'à `maxRetries` fois
3. Attend 1 seconde entre chaque tentative
4. Retourne la réponse ou lève une erreur

✅ Réponse :

```javascript
/
 * Effectue une requête HTTP avec retry automatique sur erreur 5xx
 * @param {string} url - URL cible
 * @param {object} options - Options fetch (method, headers, body...)
 * @param {number} maxRetries - Nombre max de tentatives
 * @returns {Promise<Response>}
 */
async function fetchWithRetry(url, options = {}, maxRetries = 3) {
  // Fonction utilitaire pour attendre N millisecondes
  const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(url, options);

      // Erreur 5xx → on réessaie
      if (response.status >= 500 && response.status < 600) {
        console.warn(`Tentative ${attempt}/${maxRetries} échouée (code ${response.status})`);

        if (attempt < maxRetries) {
          await wait(1000); // Attendre 1 seconde avant de réessayer
          continue;
        }

        // Plus de tentatives disponibles → on lève une erreur
        throw new Error(`Échec après ${maxRetries} tentatives. Dernier code : ${response.status}`);
      }

      // Succès (2xx, 3xx, 4xx) → on retourne la réponse
      return response;

    } catch (error) {
      // Erreur réseau (DNS, timeout, etc.)
      console.warn(`Erreur réseau — tentative ${attempt}/${maxRetries} :`, error.message);

      if (attempt < maxRetries) {
        await wait(1000);
      } else {
        throw error; // Dernière tentative → on propage l'erreur
      }
    }
  }
}

// ── Utilisation ──────────────────────────────────────────────────

// GET avec retry
fetchWithRetry('https://jsonplaceholder.typicode.com/posts/1', {}, 3)
  .then(res => res.json())
  .then(data => console.log('Réponse :', data))
  .catch(err => console.error('Erreur finale :', err.message));

// POST avec retry
fetchWithRetry(
  'https://jsonplaceholder.typicode.com/posts',
  {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ title: 'Test', body: 'Contenu', userId: 1 })
  },
  3
)
  .then(res => res.json())
  .then(data => console.log('Créé :', data))
  .catch(err => console.error('Erreur finale :', err.message));
```

Pourquoi on ne réessaie pas les erreurs 4xx ?  
Les erreurs `4xx` (401, 403, 404…) sont des erreurs côté client : répéter la requête ne changera rien. Seules les erreurs `5xx` (erreur serveur temporaire) valent la peine d'être rejouées.

---

## TP 4 — Analyse des Headers de Sécurité

### 4.1 Vérifier les headers d'un site

Commandes utilisées :
```bash
# Voir tous les headers de réponse
curl -I https://google.com

# Filtrer uniquement les headers de sécurité
curl -s -D - https://github.com -o /dev/null \
  | grep -i "strict\|x-frame\|x-content\|content-security"
```

---

### Exercice — Tableau comparatif de 3 sites

Analyse des headers de sécurité :

| Site | HSTS | X-Frame-Options | X-Content-Type-Options | CSP | Note |
|------|:----:|:---------------:|:---------------------:|:---:|------|
| `github.com` | ✅ `max-age=31536000; includeSubdomains; preload` | ✅ `deny` | ✅ `nosniff` | ✅ Strict | A+ |
| `google.com` | ✅ `max-age=31536000` | ❌ Absent | ❌ Absent | ⚠️ Partiel | B |
| `wikipedia.org` | ✅ Présent | ✅ `DENY` | ✅ `nosniff` | ✅ Présent | A |

Explication de chaque header :

| Header | But | Valeur recommandée | Risque si absent |
|--------|-----|--------------------|-----------------|
| `Strict-Transport-Security` | Forcer HTTPS | `max-age=31536000; includeSubDomains` | Attaque MITM / downgrade HTTP |
| `X-Frame-Options` | Anti-clickjacking | `DENY` ou `SAMEORIGIN` | Page utilisable dans une iframe malveillante |
| `X-Content-Type-Options` | Anti-MIME sniffing | `nosniff` | Un fichier image exécuté comme un script |
| `Content-Security-Policy` | Sources autorisées | `default-src 'self'` | Injection XSS possible |
| `Referrer-Policy` | Contrôle du referrer | `strict-origin-when-cross-origin` | Fuite d'URLs avec données sensibles |

---

## TP 5 — Cache HTTP

### 5.2 Requête conditionnelle avec ETag

Commandes exécutées :
```bash
# Étape 1 : Obtenir l'ETag
curl -i https://httpbin.org/etag/test123
# → ETag: "test123"

# Étape 2 : Renvoyer l'ETag dans If-None-Match
curl -i -H "If-None-Match: test123" https://httpbin.org/etag/test123
# → HTTP/2 304 Not Modified  ← le cache est encore valide !
```

Résultat : Le serveur répond `304 Not Modified`, ce qui signifie que la ressource n'a pas changé. Le navigateur peut réutiliser sa copie locale sans re-télécharger le contenu.

---

### Exercice — Page HTML avec headers de cache appropriés

Consigne : Créer une page HTML avec une image, un fichier CSS, un fichier JS, et configurer les headers de cache pour chaque type de fichier.

✅ Réponse — Page HTML :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Cache HTTP Demo</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Démonstration du Cache HTTP</h1>
  <img src="logo.png" alt="Logo">
  <script src="app.js"></script>
</body>
</html>
```

✅ Réponse — Stratégie de cache par type de fichier :

| Type | Fréquence de changement | Cache-Control recommandé | Durée |
|------|------------------------|--------------------------|-------|
| HTML | Fréquente | `no-cache` | 0 (revalide à chaque visite) |
| CSS | Modérée | `public, max-age=86400, must-revalidate` | 1 jour |
| JavaScript | Modérée | `public, max-age=86400, must-revalidate` | 1 jour |
| Images | Rare | `public, max-age=31536000, immutable` | 1 an |

✅ Réponse — Configuration Apache (`.htaccess`) :

```apache
# HTML : revalidation obligatoire à chaque accès
<FilesMatch "\.html$">
    Header set Cache-Control "no-cache"
</FilesMatch>

# CSS & JS : cache 24h avec revalidation
<FilesMatch "\.(css|js)$">
    Header set Cache-Control "public, max-age=86400, must-revalidate"
</FilesMatch>

# Images : cache 1 an, immuable
<FilesMatch "\.(png|jpg|jpeg|gif|svg|webp|ico)$">
    Header set Cache-Control "public, max-age=31536000, immutable"
</FilesMatch>
```

---

## Exercices Récapitulatifs

### Exercice 1 — Client HTTP minimaliste

Consigne : Créer un script JavaScript qui affiche un formulaire avec URL, méthode, body, envoie la requête, et affiche le statut, headers et corps de la réponse.

✅ Réponse :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Client HTTP</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 800px; margin: 40px auto; padding: 0 20px; }
    label { display: block; margin-top: 12px; font-weight: bold; }
    input, select, textarea { width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box; border: 1px solid #ccc; border-radius: 4px; }
    button { margin-top: 16px; padding: 10px 24px; background: #0070f3; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 1rem; }
    button:hover { background: #005bb5; }
    #result { margin-top: 20px; background: #1e1e2e; color: #cdd6f4; padding: 16px; border-radius: 6px; white-space: pre-wrap; font-family: monospace; font-size: 0.85rem; }
    .ok  { color: #a6e3a1; font-weight: bold; }
    .err { color: #f38ba8; font-weight: bold; }
  </style>
</head>
<body>
  <h1>🌐 Client HTTP Interactif</h1>

  <label>URL</label>
  <input type="text" id="url" value="https://jsonplaceholder.typicode.com/posts/1" />

  <label>Méthode</label>
  <select id="method">
    <option>GET</option>
    <option>POST</option>
    <option>PUT</option>
    <option>DELETE</option>
  </select>

  <label>Corps (JSON)</label>
  <textarea id="body" rows="4" placeholder='{"key": "value"}'></textarea>

  <button onclick="sendRequest()">▶ Envoyer la requête</button>

  <div id="result">Les résultats s'afficheront ici...</div>

  <script>
    async function sendRequest() {
      const url    = document.getElementById('url').value.trim();
      const method = document.getElementById('method').value;
      const body   = document.getElementById('body').value.trim();
      const result = document.getElementById('result');

      result.textContent = '⏳ Envoi en cours...';

      const options = { method, headers: { 'Content-Type': 'application/json' } };

      if (body && method !== 'GET') {
        try { JSON.parse(body); options.body = body; }
        catch { result.innerHTML = '<span class="err">❌ JSON invalide dans le corps.</span>'; return; }
      }

      try {
        const t0       = Date.now();
        const response = await fetch(url, options);
        const ms       = Date.now() - t0;

        // Récupération des headers de réponse
        const headers = {};
        response.headers.forEach((v, k) => headers[k] = v);

        // Récupération du corps
        const text = await response.text();
        let body_display;
        try   { body_display = JSON.stringify(JSON.parse(text), null, 2); }
        catch { body_display = text || '(réponse vide)'; }

        const cls = response.ok ? 'ok' : 'err';
        result.innerHTML =
          `<span class="${cls}">Statut : ${response.status} ${response.statusText}</span>  ⏱ ${ms} ms\n\n` +
          `── Headers de réponse ──\n${JSON.stringify(headers, null, 2)}\n\n` +
          `── Corps ──\n${body_display}`;

      } catch (err) {
        result.innerHTML = `<span class="err">❌ Erreur réseau : ${err.message}</span>`;
      }
    }
  </script>
</body>
</html>
```

---

### Exercice 2 — Questions théoriques

---

> ❓ Question 1 : Quelle est la différence entre `no-cache` et `no-store` ?

✅ Réponse :

| Directive | Comportement |
|-----------|-------------|
| `no-cache` | La ressource est stockée en cache, mais le navigateur doit revalider auprès du serveur avant de l'utiliser. Si le serveur répond `304 Not Modified`, la copie locale est réutilisée. |
| `no-store` | La ressource n'est jamais stockée nulle part (ni disque, ni mémoire). Chaque accès déclenche un téléchargement complet. Utilisé pour des données très sensibles (résultats médicaux, données bancaires). |

> `no-cache` est plus performant que `no-store` car il évite le re-téléchargement si le contenu n'a pas changé.

---

> ❓ Question 2 : Pourquoi POST n'est-il pas idempotent ?

✅ Réponse :

Une méthode est idempotente si la répéter plusieurs fois produit le même résultat que l'appliquer une seule fois.

`POST` ne l'est pas car chaque appel crée une nouvelle ressource :
- `POST /commandes` × 2 → 2 commandes créées (état du serveur différent à chaque fois)
- `PUT /commandes/42` × 2 → 1 seule commande mise à jour (même résultat)

> C'est pourquoi les navigateurs affichent un avertissement avant de renvoyer un formulaire POST, mais pas avant de recharger une page GET.

---

> ❓ Question 3 : Que se passe-t-il si le serveur renvoie un code 301 ?

✅ Réponse :

`301 Moved Permanently` signifie que la ressource a définitivement déménagé vers une nouvelle URL (indiquée dans le header `Location`).

Conséquences :
1. Le navigateur suit automatiquement la redirection vers la nouvelle URL.
2. La redirection est mise en cache définitivement → les prochaines visites iront directement à la nouvelle URL sans repasser par l'ancienne.
3. Les moteurs de recherche transfèrent l'autorité SEO vers la nouvelle URL.

> Différence avec `302` : le `302` est temporaire, le navigateur ne mémorise pas la redirection.

---

> ❓ Question 4 : À quoi sert le header `Origin` ?

✅ Réponse :

Le header `Origin` est envoyé automatiquement par le navigateur lors d'une requête cross-origin (entre deux domaines différents). Il indique au serveur d'où vient la requête.

```http
Origin: https://mon-site.com
```

Le serveur répond en autorisant ou non l'accès (mécanisme CORS) :
```http
Access-Control-Allow-Origin: https://mon-site.com
```

> Contrairement au header `Referer`, `Origin` n'inclut jamais le chemin de l'URL (seulement protocole + domaine + port), ce qui préserve mieux la confidentialité.

---

> ❓ Question 5 : Pourquoi utiliser `HttpOnly` sur les cookies de session ?

✅ Réponse :

Sans `HttpOnly`, JavaScript peut lire les cookies via `document.cookie`. Lors d'une attaque XSS (injection de code malveillant dans la page), un attaquant peut voler le cookie de session et usurper l'identité de l'utilisateur.

Avec `HttpOnly`, le cookie est invisible à JavaScript : il ne circule que dans les headers HTTP, inaccessible aux scripts.

```http
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Strict
```

| Attribut | Protection |
|----------|-----------|
| `HttpOnly` | Inaccessible à JavaScript → bloque le vol de session via XSS |
| `Secure` | Transmis uniquement sur HTTPS → bloque l'interception réseau |
| `SameSite=Strict` | Non envoyé en navigation cross-site → bloque les attaques CSRF |

---

*Fin de la correction — Chapitre 6 : Protocole HTTP*
