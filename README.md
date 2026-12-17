# Jin — API publique pour les modèles Ollama locaux

Ollama (hôte, :11434) → Caddy (auth Bearer, :8080) → Cloudflare Tunnel (HTTPS public)

## Commandes

```bash
docker compose up -d                     # proxy local seulement (http://localhost:8080)
docker compose --profile public up -d    # + tunnel public
./test.sh [URL] [MODELE]                 # vérifie auth + chat
docker compose --profile public down     # tout arrêter
```

URL publique fixe : `https://api.jin-robot.casa` (tunnel Cloudflare nommé, token dans `.env` : `TUNNEL_TOKEN`). Le hostname public pointe vers `http://localhost:8080` et se règle dans le tableau de bord Cloudflare (Tunnels → jin → Published applications).

Coupure réseau (5G) : le tunnel a un healthcheck (`cloudflared tunnel ready`) et passe « unhealthy » après ~2 min sans connexion. Le conteneur `tunnel-watchdog` le redémarre alors dès que Cloudflare redevient joignable (`docker logs jin-tunnel-watchdog-1` pour voir les redémarrages).

## Interface de chat (Symfony, dossier `web/`)

http://localhost:8000 : choix du modèle, conversation avec réponses en streaming (Markdown, réflexion des modèles qui raisonnent).
Colonne de gauche : conversations enregistrées, mises à jour automatiquement après chaque échange et classables en dossiers (fichiers JSON dans `web/var/share/prod/conversations/`).
Bouton 🌐 de la zone de saisie : **recherche web**. Le modèle peut alors appeler deux outils, `web_search` (via SearXNG, service `searxng` sur `127.0.0.1:8888`) et `fetch_url` (lecture d'une page, réseau local interdit), puis répond en citant ses sources. Les modèles sans appel de fonctions (phi4…) répondent sans chercher.
Bouton 📎 (ou glisser-déposer, ou coller) : **fichiers joints**. Le serveur en extrait le texte (PDF, Word `.docx`, OpenDocument `.odt`, et tout fichier texte : md, csv, json, code…), 20 Mo et 100 000 caractères max. par fichier (au-delà, seul le début est lu). Le texte part avec le message et est enregistré avec la conversation ; rien n'est gardé côté serveur. Les PDF scannés (images sans texte) ne sont pas lisibles.
**Images** (png, jpeg, webp, gif…) : réduites à 1 536 px dans le navigateur puis envoyées telles quelles aux modèles qui savent les lire (gemma4, qwen3.6, mistral…, détectés via `/api/show`). Les autres modèles répondent sans les voir, avec un avertissement. Les images sont enregistrées dans le JSON de la conversation.
Bouton 🖼 : **génération d'images** avec Z-Image-Turbo (service `imagegen`, GPU 0, `127.0.0.1:8890`). Les modèles chargés dans Ollama sont déchargés avant chaque image (la VRAM ne suffit pas pour les deux) ; le modèle de chat se recharge au message suivant.
Bouton 🎤 : **dictée**. Maintiens le bouton appuyé pendant que tu parles et relâche pour terminer, ou clique pour commencer et re-clique pour terminer (5 min max.) : l'enregistrement est transcrit par Whisper large-v3-turbo (service `speech`, sur CPU, `127.0.0.1:8891`) en français ou en anglais (bouton FR/EN à côté du micro, mémorisé), et le texte s'insère dans la zone de saisie, à relire avant d'envoyer. Rien ne quitte la machine. Le navigateur n'autorise le micro qu'en HTTPS (ngrok) ou sur `localhost`.
Elle passe par Caddy (`localhost:8080`) avec le même token, donc fonctionne même si le tunnel est coupé.

Protégée par mot de passe (utilisateur `lucien`, 5 essais par minute et par IP). Tourne en mode `prod`.

```bash
./set-password.sh                                               # définir / changer le mot de passe
docker compose --profile ngrok up -d                            # exposer l'interface sur NGROK_DOMAIN (.env)
docker compose up -d web                                        # démarrer l'interface
docker compose up -d speech                                      # dictée (≈ 1,6 Go téléchargés au 1er démarrage)
docker compose --profile images up -d imagegen                  # génération d'images (NVIDIA Container Toolkit requis, ≈ 20 Go téléchargés au 1er démarrage)
docker run --rm -u 1000:1000 -v $PWD/web:/app -w /app php:8.5-cli php bin/phpunit   # tests
```

Le token est dans `.env` (`API_TOKEN`). Après l'avoir changé : `docker compose up -d --force-recreate caddy`.

## Utilisation (API compatible OpenAI)

```python
from openai import OpenAI
client = OpenAI(base_url="https://api.jin-robot.casa/v1", api_key="<API_TOKEN>")
client.chat.completions.create(model="gemma4:12b", messages=[{"role": "user", "content": "Salut"}])
```

### Embeddings

Servis par Ollama sur la même API (`/v1/embeddings` compatible OpenAI, ou `/api/embed`), rien à démarrer en plus.

| Modèle | Taille | Dimensions | Usage |
|---|---|---|---|
| `bge-m3` | ≈ 1,2 Go | 1024 | multilingue (français), bon choix par défaut |
| `qwen3-embedding` | ≈ 4,7 Go (8B) | 4096 | multilingue, plus précis, plus lent |
| `nomic-embed-text` | 274 Mo | 768 | anglais ; préfixer `search_query: ` / `search_document: ` |

```python
client.embeddings.create(model="bge-m3", input=["Bonjour", "Salut"])
```

```bash
curl https://api.jin-robot.casa/api/embed -H "Authorization: Bearer $API_TOKEN" \
  -d '{"model":"bge-m3","input":"Bonjour"}'
```

Ne pas mélanger les modèles : des vecteurs produits par deux modèles différents ne sont pas comparables.
