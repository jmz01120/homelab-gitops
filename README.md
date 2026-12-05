# homelab-gitops

Dépôt GitOps (Argo CD + Traefik) du homelab.

## Mealie — `https://mealie.jmz01.org`

```
apps/mealie.yaml          # Application Argo CD
workloads/mealie/         # Deployment, PVC 5 Gi (SQLite), Service, IngressRoute Traefik
```

### Avant de synchroniser

1. **Route Cloudflare Tunnel** (Zero Trust → Networks → Tunnels → tunnel →
   Public hostnames / Routes → Add) : subdomain `mealie`, domain `jmz01.org`,
   service `HTTP` → `traefik.kube-system.svc.cluster.local:80` (cloudflared dans
   le cluster) ou `<IP de Traefik>:80` (cloudflared hors cluster). Cloudflare crée lui-même
   l'enregistrement DNS `mealie.jmz01.org` et gère le certificat HTTPS.
   Mealie est totalement indépendant de `homeassistant.jmz01.org`.
2. **Traefik** : l'IngressRoute écoute sur l'entrypoint `web` (HTTP), sans certificat :
   le HTTPS est géré par Cloudflare.
3. **StorageClass** : le PVC utilise la classe par défaut du cluster.

### Déploiement

⚠️ Le cluster possède déjà une Application Argo CD `root` (app-of-apps) :
ne jamais créer ici d'Application nommée `root`. Mealie doit être référencé
depuis l'app-of-apps existante.

### Premier accès

`changeme@example.com` / `MyPassword` — à changer immédiatement
(l'inscription publique est désactivée).
