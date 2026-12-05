# homelab-gitops

Dépôt GitOps (Argo CD + Traefik) du homelab.

## Mealie — `https://mealie.jmz01.org`

```
bootstrap/root-app.yaml   # app-of-apps Argo CD (à appliquer une fois)
apps/mealie.yaml          # Application Argo CD
workloads/mealie/         # Deployment, PVC 5 Gi (SQLite), Service, IngressRoute Traefik
```

### Avant de synchroniser

1. **Route Cloudflare Tunnel** (Zero Trust → Networks → Tunnels → tunnel →
   Public hostnames / Routes → Add) : subdomain `mealie`, domain `jmz01.org`,
   service = l'entrée de Traefik dans le cluster. Cloudflare crée lui-même
   l'enregistrement DNS `mealie.jmz01.org` et gère le certificat HTTPS.
   Mealie est totalement indépendant de `homeassistant.jmz01.org`.
2. **Cert resolver Traefik** : l'IngressRoute utilise `certResolver: letsencrypt` ;
   adapter si ton resolver porte un autre nom.
3. **StorageClass** : le PVC utilise la classe par défaut du cluster.

### Déploiement

```sh
kubectl apply -n argocd -f bootstrap/root-app.yaml
```

Argo CD suit la branche `main`.

### Premier accès

`changeme@example.com` / `MyPassword` — à changer immédiatement
(l'inscription publique est désactivée).
