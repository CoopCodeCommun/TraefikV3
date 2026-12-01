<p align="center">
  <img src="https://raw.githubusercontent.com/traefik/traefik/master/docs/content/assets/img/traefik.logo.png" alt="Traefik" width="300"/>
</p>

<h1 align="center">Traefik v3 — Wildcard SSL avec OVH, Gandi et CrowdSec</h1>

<p align="center">
  <strong>Certificats wildcard Let's Encrypt + reverse proxy + protection anti-bot, clé en main avec Docker Compose.</strong>
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> &bull;
  <a href="#architecture">Architecture</a> &bull;
  <a href="#tutoriel-pas-à-pas">Tutoriel</a> &bull;
  <a href="#dépannage">Dépannage</a> &bull;
  <a href="#commandes-utiles">Commandes</a>
</p>

---

## Fonctionnalités

| | |
|---|---|
| **Wildcard SSL** | Certificats `*.votre-domaine.fr` automatiques via DNS-01 |
| **Multi-provider** | OVH et Gandi sur le même Traefik, simultanément |
| **Hôte simple** | Certificats classiques via TLS challenge (n'importe quel registrar) |
| **CrowdSec** | Blocage automatique des IPs malveillantes (brute force, CVE, scans) |
| **Docker-native** | Découverte automatique des conteneurs via labels |
| **Logs** | Access logs JSON + rotation quotidienne (7 jours) |
| **Prêt pour la prod** | Socket Docker read-only, tokens restreints, secrets hors du git |

---

## Quick Start

### Without Wildcard :

```bash
# 1. Cloner le dépot
git clone https://github.com/CoopCodeCommun/TraefikV3.git
cd TraefikV3

# 2. Créer le réseau Docker
docker network create frontend

# 3. Préparer les dossiers
mkdir -p letsencrypt traefik_logs
cp traefik_dynamic_exemple.yml traefik_dynamic.yml

# 4. Configurer CrowdSec (voir étape 4 du tuto)
docker compose up -d
docker exec crowdsec cscli collections install crowdsecurity/traefik
docker exec crowdsec cscli bouncers add traefik-bouncer
# → copier la clé dans traefik_dynamic.yml, puis :
docker compose restart crowdsec traefik
```

### Widlcard : 

```bash
# 1. Cloner le dépot
git clone https://github.com/CoopCodeCommun/TraefikV3.git
cd TraefikV3

# 2. Créer le réseau Docker
docker network create frontend

# 3. Préparer les dossiers
mkdir -p wildcard_conf/letsencrypt wildcard_conf/traefik_logs
cp traefik_dynamic_exemple.yml wildcard_conf/traefik_dynamic.yml

# 4. Créer le .env à partir de l'exemple, puis renseigner les clés API
#    (voir la section "Configurer le .env" ci-dessous)
cp wildcard_conf/env.example wildcard_conf/.env
nano wildcard_conf/.env

# 5. Lancer
cd wildcard_conf && docker compose up -d

# 6. Configurer CrowdSec (voir étape 4 du tuto)
docker exec crowdsec cscli collections install crowdsecurity/traefik
docker exec crowdsec cscli bouncers add traefik-bouncer
# → copier la clé dans traefik_dynamic.yml, puis :
docker compose restart crowdsec traefik
```

---

## Prérequis

- Un serveur Linux avec **Docker** et **Docker Compose** installés
- Un ou plusieurs noms de domaine gérés chez **OVH** et/ou **Gandi** (pour les wildcards)
- Optionnellement, un ou plusieurs domaines hébergés ailleurs (pour les hôtes simples)
- Les **enregistrements DNS** pointant vers l'IP de votre serveur :

```dns
# Pour un wildcard (OVH ou Gandi)
votre-domaine.fr.       IN A     <IP_DU_SERVEUR>
*.votre-domaine.fr.     IN A     <IP_DU_SERVEUR>

# Pour un hôte simple (n'importe quel registrar)
sous-domaine.autre.fr.  IN A     <IP_DU_SERVEUR>
```

- Les ports **80** et **443** ouverts depuis Internet

---

## Tutoriel pas à pas

### Étape 1 — Créer les tokens API

<details>
<summary><strong>1A — Token OVH (cliquer pour déplier)</strong></summary>

Traefik utilise l'API OVH pour créer des enregistrements TXT dans votre zone DNS (challenge DNS-01).

#### Ouvrir la page de création

Remplacez `VOTRE_DOMAINE` dans l'URL ci-dessous puis ouvrez-la dans votre navigateur :

```
https://eu.api.ovh.com/createToken/?POST=/domain/zone/VOTRE_DOMAINE/*&DELETE=/domain/zone/VOTRE_DOMAINE/*
```

> **Note :** La console API OVH (https://eu.api.ovh.com/console/) fonctionne sous Chrome mais peut poser problème sous Firefox.

Connectez-vous avec vos identifiants OVH (ceux du Manager).

#### Remplir le formulaire

| Champ | Valeur |
|-------|--------|
| **Application name** | `traefik-acme-dns01` |
| **Application description** | `Traefik DNS-01 challenge for wildcard certs` |
| **Validity** | **Unlimited** |
| **Rights** | Pré-remplis via l'URL (2 lignes, voir ci-dessous) |
| **Restricted IPs** | L'IP de votre serveur (recommandé en production, vide pour un test) |

**Rights** (pré-remplis grâce à l'URL) :

| Method | Path |
|--------|------|
| `POST` | `/domain/zone/VOTRE_DOMAINE/*` |
| `DELETE` | `/domain/zone/VOTRE_DOMAINE/*` |

Ce sont les permissions **minimales** nécessaires. Traefik (via la lib Lego) découvre la zone DNS par requête SOA, il n'a pas besoin de `GET` ni de `PUT`. Le token est ainsi restreint à un seul domaine et ne peut pas toucher aux autres zones DNS de votre compte OVH.

**Restricted IPs** : en renseignant l'IP du serveur, le token ne sera utilisable que depuis cette machine. Recommandé en production.

Cliquer **"Create"**.

#### Récupérer les 3 clés

La page affiche **3 valeurs à noter immédiatement** (affichées une seule fois) :

- **Application Key** → `OVH_APPLICATION_KEY`
- **Application Secret** → `OVH_APPLICATION_SECRET`
- **Consumer Key** → `OVH_CONSUMER_KEY`

#### Points d'attention OVH

- **Validity = Unlimited** — sinon le token expire et les renouvellements automatiques de certificats échouent silencieusement.
- **Permissions restreintes au domaine** (`/domain/zone/VOTRE_DOMAINE/*`) et pas `/domain/zone/*` — un token trop large donne accès à toutes les zones DNS du compte.
- **L'endpoint doit correspondre** à votre compte : `ovh-eu` pour l'Europe (défaut), `ovh-ca` pour le Canada, etc.

#### Supprimer un token OVH existant

Si vous avez déjà créé un token trop permissif ou compromis, supprimez-le :

1. Allez sur https://eu.api.ovh.com/console/ (Chrome recommandé)
2. Connectez-vous avec vos identifiants OVH
3. Dans la section `/me/api/credential` :
   - `GET /me/api/credential` → liste des IDs de credentials
   - `GET /me/api/credential/{credentialId}` → détails pour identifier le bon
   - `DELETE /me/api/credential/{credentialId}` → révoque le Consumer Key
4. Pour supprimer l'application entièrement (Application Key + Secret + tous les Consumer Keys) :
   - `GET /me/api/application` → liste des IDs
   - `DELETE /me/api/application/{applicationId}`

</details>

<details>
<summary><strong>1B — Token Gandi (cliquer pour déplier)</strong></summary>

Gandi utilise des jetons d'accès personnel (PAT) pour l'authentification API. La variable d'environnement attendue par Traefik est `GANDIV5_PERSONAL_ACCESS_TOKEN`.

#### Ouvrir la page de création

Sur https://admin.gandi.net :
1. Menu gauche → **Organisations**
2. Sélectionner votre organisation
3. Onglet **Partage**
4. En bas → **Créer un jeton d'accès personnel**

#### Remplir le formulaire

| Champ | Valeur |
|-------|--------|
| **Nom du jeton d'accès personnel** | `traefik-acme-dns01` |
| **Expire dans** | **1 an** |
| **Ressources du jeton d'accès** | **Restreint aux produits sélectionnés** → sélectionner votre domaine |

**Permissions allouées au jeton d'accès** — activer uniquement dans la section **Domaines** :

| Permission | Activer |
|------------|---------|
| **Gérer la configuration technique des domaines** | oui |

Cela active automatiquement **Voir et renouveler les domaines** (dépendance requise). Laisser tout le reste désactivé (Organisation, Facturation, Web Hosting, Cloud, Certificats SSL).

Cliquer **Créer** puis copier le token immédiatement (affiché une seule fois).

#### Points d'attention Gandi

- **Expiration max = 1 an** — pas d'option illimitée chez Gandi. Il faudra renouveler le token avant expiration, sinon les renouvellements de certificats échoueront silencieusement. Mettez un rappel dans votre agenda.
- **Restreindre au domaine** — en choisissant "Restreint aux produits sélectionnés", le token ne peut agir que sur le(s) domaine(s) choisi(s).
- **LiveDNS requis** — le domaine doit utiliser les nameservers Gandi (`ns1.gandi.net`). C'est le cas par défaut pour les domaines Gandi récents.

#### Supprimer un jeton Gandi existant

Sur https://admin.gandi.net → **Organisations** → votre org → **Partage** → trouver le jeton dans la liste → cliquer l'icone **poubelle**.

</details>

---

### Étape 2 — Configurer le fichier `.env`

Le dépot fournit un modèle. Copiez-le dans `wildcard_conf/.env`, puis remplacez les valeurs :

```bash
cp wildcard_conf/env.example wildcard_conf/.env
nano wildcard_conf/.env
```

Le fichier attend :

| Variable | Rôle |
|----------|------|
| `OVH_APPLICATION_KEY`, `OVH_APPLICATION_SECRET`, `OVH_CONSUMER_KEY`, `OVH_ENDPOINT` | Clés API OVH (DNS-01) |
| `GANDIV5_PERSONAL_ACCESS_TOKEN` | Token PAT Gandi (DNS-01) |
| `DOMAIN`, `DOMAIN_REGEX` | Domaine OVH et sa regex de sous-domaines |
| `DOMAIN_GANDI`, `DOMAIN_GANDI_REGEX` | Domaine Gandi et sa regex |
| `DOMAIN_SIMPLE` | Hôte simple en TLS challenge (optionnel) |

> Si vous n'utilisez qu'un seul provider (OVH ou Gandi), laissez les variables de l'autre vides ou omettez-les. De même, `DOMAIN_SIMPLE` est optionnel.

> **Le `.env` est obligatoire.** Traefik le charge via `env_file`, donc Docker Compose refuse de démarrer la stack si le fichier est absent (`env file ... not found`). C'est voulu : sans clés API, le challenge DNS-01 échouerait de toute façon, mais silencieusement.

**`DOMAIN_REGEX`** : c'est la regex qui matche tous les sous-domaines. Échappez les `.` et `-` avec `\`, et terminez par `$$` — sans le double `$`, Docker Compose tenterait d'interpréter le `$` comme le début d'une variable. La valeur reste littéralement `...$$` dans le label, ce qui est sans effet : en regex Go, deux ancres de fin consécutives équivalent à une seule.

| Domaine | `DOMAIN_REGEX` |
|---------|-------------|
| `example.com` | `^.+\.example\.com$$` |
| `mon-site.fr` | `^.+\.mon\-site\.fr$$` |
| `sub.domain.org` | `^.+\.sub\.domain\.org$$` |

---

### Étape 3 — Préparer l'infrastructure

```bash
# Créer le réseau Docker (si pas déjà fait)
docker network create frontend

# Créer les dossiers nécessaires
mkdir -p wildcard_conf/letsencrypt wildcard_conf/traefik_logs

# Copier le template de configuration dynamique (il est à la racine du dépot)
cp traefik_dynamic_exemple.yml wildcard_conf/traefik_dynamic.yml
```

---

### Étape 4 — Configurer CrowdSec

#### 4.1 Lancer le stack

```bash
cd wildcard_conf
docker compose up -d
```

Trois conteneurs démarrent :
- `traefik-wildcard` — le reverse proxy (ports 80/443)
- `crowdsec` — l'analyseur de logs (pas de port exposé)
- `logrotate` — rotation quotidienne des logs (7 jours de rétention)
- `traefik-access` — relais du journal d'accès vers la supervision (voir ci-dessous)

**Supervision.** Traefik écrit ses requêtes dans `traefik_logs/access.log` (fichier lu par CrowdSec). Le conteneur `traefik-access` relit ce fichier et recopie chaque nouvelle ligne sur sa sortie ; l'agent de supervision de l'hôte (Vector, installé une fois par serveur, voir le dépôt `stack-service`, `hote/README.md`) la ramasse, reconnaît le label `supervision.format=traefik-json` et envoie les requêtes découpées en champs (IP, hôte, chemin sans `?…`, statut, durée) dans le flux `acces_web` d'OpenObserve. Aucun réseau, lecture seule ; sans agent sur l'hôte, il ne sert à rien mais ne gêne pas. Les requêtes bloquées par le bouncer CrowdSec y apparaissent en `statut=403`. Ajout sur une stack en place, sans couper Traefik : `docker compose up -d traefik-access`.

Traefik attend que CrowdSec soit **healthy** avant de démarrer (`depends_on: service_healthy`), pour que le plugin bouncer trouve le LAPI dès la première requête. Au tout premier lancement, CrowdSec télécharge son hub : comptez jusqu'à 30 secondes avant que Traefik ne démarre. Vérifiez l'état avec :

```bash
docker compose ps          # colonne STATUS : "(healthy)" attendu sur traefik et crowdsec
```

Les sondes utilisées : `traefik healthcheck --ping` (d'où le `ping: {}` dans `traefik.yml`) et `cscli lapi status`.

#### 4.2 Installer la collection Traefik dans CrowdSec

```bash
docker exec crowdsec cscli collections install crowdsecurity/traefik
```

Cela installe les parsers pour les logs Traefik et les scénarios de détection (brute force, CVE, probing, etc.).

#### 4.3 Créer le bouncer et récupérer la clé API

```bash
docker exec crowdsec cscli bouncers add traefik-bouncer
```

La commande affiche une clé API — **notez-la immédiatement**, elle n'est affichée qu'une seule fois.

#### 4.4 Injecter la clé dans la configuration dynamique

Éditez `wildcard_conf/traefik_dynamic.yml` et remplacez la valeur de `crowdsecLapiKey` par la clé obtenue :

```yaml
http:
  middlewares:
    crowdsec:
      plugin:
        crowdsec-bouncer-traefik-plugin:
          enabled: true
          logLevel: INFO
          crowdsecLapiKey: VOTRE_CLE_BOUNCER_ICI
          crowdsecLapiHost: crowdsec:8080
          crowdsecAppsecEnabled: false
          crowdsecAppsecHost: crowdsec:7422
          crowdsecAppsecFailureBlock: true
          crowdsecAppsecUnreachableBlock: true
```

#### 4.5 Redémarrer le stack

```bash
docker compose restart crowdsec traefik
```

Le redémarrage est nécessaire pour que :
- CrowdSec charge les nouvelles collections
- Traefik recharge le plugin bouncer avec la bonne clé API

---

### Étape 5 — Lancer le service de test

Le dossier `tests/` contient un service `whoami` qui répond à toutes les requêtes avec les headers reçus. Les routeurs sont configurés via des labels Docker Compose.

```bash
cd tests
docker compose --env-file ../.env up -d
```

> `--env-file ../.env` est nécessaire car les labels Docker Compose utilisent les variables `DOMAIN`, `DOMAIN_REGEX`, `DOMAIN_GANDI`, `DOMAIN_GANDI_REGEX` et `DOMAIN_SIMPLE` définies dans le `.env` du dossier parent.

Vérifiez la bonne interpolation des variables :

```bash
docker compose --env-file ../.env config
```

Trois routeurs sont configurés sur le même service whoami :
- **app-ovh** — certificat wildcard via `le-ovh` (DNS-01 OVH)
- **app-gandi** — certificat wildcard via `le-gandi` (DNS-01 Gandi)
- **app-simple** — certificat hôte simple via `le-alpn` (TLS challenge)

---

### Étape 6 — Vérifier

#### Certificats

```bash
# Certificat wildcard OVH
echo | openssl s_client -connect VOTRE_DOMAINE_OVH:443 \
  -servername VOTRE_DOMAINE_OVH 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName

# Certificat wildcard Gandi
echo | openssl s_client -connect VOTRE_DOMAINE_GANDI:443 \
  -servername VOTRE_DOMAINE_GANDI 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName

# Certificat hôte simple
echo | openssl s_client -connect VOTRE_DOMAINE_SIMPLE:443 \
  -servername VOTRE_DOMAINE_SIMPLE 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

Pour un **certificat wildcard**, vous devez voir :
```
subject=CN = votre-domaine.fr
issuer=C = US, O = Let's Encrypt, CN = R13
notBefore=...
notAfter=...
X509v3 Subject Alternative Name:
    DNS:*.votre-domaine.fr, DNS:votre-domaine.fr
```

Pour un **certificat hôte simple**, vous devez voir :
```
subject=CN = sous-domaine.autre.fr
issuer=C = US, O = Let's Encrypt, CN = R13
notBefore=...
notAfter=...
X509v3 Subject Alternative Name:
    DNS:sous-domaine.autre.fr
```

<details>
<summary><strong>Autres commandes openssl utiles</strong></summary>

```bash
# Voir la chaîne de certificats complète
echo | openssl s_client -connect VOTRE_DOMAINE:443 \
  -servername VOTRE_DOMAINE -showcerts 2>/dev/null

# Vérifier la date d'expiration uniquement
echo | openssl s_client -connect VOTRE_DOMAINE:443 \
  -servername VOTRE_DOMAINE 2>/dev/null \
  | openssl x509 -noout -dates

# Tester un sous-domaine spécifique (le certificat wildcard doit couvrir)
echo | openssl s_client -connect VOTRE_DOMAINE:443 \
  -servername test.VOTRE_DOMAINE 2>/dev/null \
  | openssl x509 -noout -subject -ext subjectAltName
```

</details>

#### Service whoami

```bash
# Domaine OVH — apex et sous-domaine
curl -sk https://votre-domaine-ovh.fr
curl -sk https://test.votre-domaine-ovh.fr

# Domaine Gandi — apex et sous-domaine
curl -sk https://votre-domaine-gandi.fr
curl -sk https://nimportequoi.votre-domaine-gandi.fr

# Hôte simple
curl -sk https://sous-domaine.autre.fr
```

Les cinq doivent répondre avec les headers whoami.

#### CrowdSec

```bash
# Vérifier que les logs sont bien lus et parsés
docker exec crowdsec cscli metrics

# Vérifier que le bouncer communique
docker exec crowdsec cscli bouncers list

# Lister les décisions (bans) — vide au départ
docker exec crowdsec cscli decisions list
```

**Scénario maison `codecommun/sonde-secrets`**
(`crowdsec/scenarios/codecommun-sondes-secrets.yaml`, monté dans les deux
variantes) : il bannit une IP **dès sa première
requête** sur un fichier de secrets ou un outil d'admin connu (`/.env`,
`/.git/`, `/.aws/`, `phpinfo.php`, `phpmyadmin`, `vendor/phpunit`…). Les
scénarios du hub attendent plusieurs essais, et le scanner a le temps de tester
des centaines de chemins. Sur 15 jours de prod Lespass : 69 000 sondes de 858 IP,
aucune venant d'un vrai visiteur. `wp-content` et `wp-login` ne sont **pas**
concernés, car d'anciens liens WordPress circulent encore.
- Vérifier : `docker exec crowdsec cscli scenarios list | grep codecommun`.
- Après un `git pull` qui modifie le fichier : `docker compose up -d --force-recreate crowdsec`
  (fichier monté seul : un simple restart garde l'ancienne version).
- Un membre de l'équipe qui teste `/.env` sur nos sites se bannit lui-même :
  `docker exec crowdsec cscli decisions delete --ip <son IP>`.

**Liste blanche OnlyOffice `codecommun/onlyoffice-whitelist`**
(`crowdsec/parsers/codecommun-onlyoffice-whitelist.yaml`, monté dans les deux
variantes) : quand on ouvre un document, l'éditeur OnlyOffice charge environ
260 fichiers en 3 secondes. Ce sont des gabarits `.template`, des `.json`, des
`.wasm`, des polices sans extension (`fonts/001`) et `Editor.bin`. CrowdSec ne
les compte pas comme statiques, et `http-crawl-non_statics` bannit
l'utilisateur pendant 24 h, sur **tous** les services derrière ce Traefik.
C'est arrivé le 24/11/2026 sur miete-aorus : un ban depuis
onlyoffice.lamiete.fr qui coupait aussi la radio. La liste blanche Nextcloud du
hub (`PARSERS=`) ne couvre pas OnlyOffice. Celle-ci reste étroite : elle
n'ignore que les `GET` et `HEAD` sur les chemins préfixés par la version
d'OnlyOffice (`/10.0.0-<hash>/web-apps/`, `sdkjs`, `fonts`…) et sur
`/cache/files/data/`, quand la réponse est 101, 200, 206 ou 304, et sans `..`,
`%2e` ni double encodage (`%25`) dans la requête. Le préfixe n'est pas un
secret, puisque OnlyOffice accepte n'importe quelle version. C'est la réponse
200 qui protège : un scanner qui invente des chemins reçoit des 404 et reste
compté. Les autres motifs d'attaque en query string (`?file=/etc/passwd`)
passent sous ces préfixes, mais n'y atteignent que les fichiers d'OnlyOffice.
Ne sont pas couverts : OnlyOffice 7.x (`/cache/files/<id>/` sans `data/`) et
OnlyOffice servi dans un sous-dossier. Le motif ne contient aucun nom d'hôte :
il vaut pour toutes les instances.

**Liste blanche Ghost `codecommun/ghost-whitelist`**
(`crowdsec/parsers/codecommun-ghost-whitelist.yaml`, monté dans les deux
variantes) : quand on ouvre `/ghost/` sans être connecté, l'appli d'admin
demande d'un coup `/ghost/api/admin/settings/`, `users/me/` et `config/`.
Ghost répond 403, ce qui est normal. Mais `http-admin-interface-probing`
réagit à un 403 ou un 404 sur un chemin qui **contient** `/admin` (3 chemins
en 10 s) et bannit la personne. C'est arrivé le 23/11/2026 sur ccc-vm1
(news.universitepopulairedevilleurbanne.org), et les mêmes appels venaient de
3 IP. La liste blanche ignore les 403 sur `/ghost/api/admin/…`, quel que soit
le verbe, sans `..`, `%2e` ni `%25`. La raison : une fois l'IP bannie, le
bouncer répond 403, CrowdSec relit ces réponses, et l'admin Ghost resté ouvert
boucle sur ses sauvegardes automatiques. Le 23/11, ça a donné 865 `POST` en
6 minutes et une nouvelle décision de 7 jours chaque minute. La connexion
(`POST /ghost/api/admin/session`) reste comptée, et Ghost limite aussi
lui-même les essais. Les 404 sous `/ghost/api/admin/`, `/admin`, `/wp-admin`
et les autres restent détectés. N'est pas couvert : Ghost installé dans un
sous-dossier (`/blog/ghost/…`). Le motif ne contient aucun nom d'hôte.

Déployer ou mettre à jour les deux listes blanches (fichiers montés seuls) :
- `git pull` **avant** de lancer le conteneur, puis
  `docker compose up -d --force-recreate crowdsec`. Un simple restart garde
  l'ancienne version.
- Vérifier : `docker exec crowdsec cscli parsers list | grep codecommun`
  doit montrer `codecommun/onlyoffice-whitelist` et `codecommun/ghost-whitelist`
  en `enabled,local`. Si une liste manque, vérifier que le fichier existe bien
  côté hôte. Lancé sans lui (par exemple `up` avant le `git pull`), Docker crée
  un **dossier** vide à sa place, et CrowdSec démarre sans la liste blanche et
  sans rien signaler. Il faut alors supprimer ce dossier, faire le `git pull`
  et recréer crowdsec.
- Débannir une personne touchée : lui faire fermer l'onglet concerné, puis
  `docker exec crowdsec cscli decisions delete --ip <son IP>`.

**Durée des bans** (`crowdsec/profiles/profiles.yaml`, monté à la place du
`profiles.yaml` généré) : 24 h au premier ban, 72 h au deuxième, 7 jours ensuite.
CrowdSec garde l'historique des décisions environ 7 jours. Avant, c'était 4 h fixes,
et les mêmes scanners revenaient toute la journée. Même règle après un `git pull` :
recréer crowdsec.

**Mode du bouncer : `stream`** (`crowdsecMode: stream` et
`updateIntervalSeconds: 1` dans `traefik_dynamic.yml`, depuis le 2026-12-01).
Le plugin demande chaque seconde à CrowdSec les bans ajoutés ou levés et décide
sur place : un ban s'applique en 1 s au plus, et aucune requête n'attend
CrowdSec. Coût : un appel de quelques ms par seconde, négligeable. Mesuré sur
prodbill la nuit du 30/11 avec 10 s : bans appliqués en 0,2 à 9 s, aucune IP
bannie servie au-delà de 10 s.

Pourquoi plus `live` : en `live`, le bouncer interroge CrowdSec pour chaque IP
et garde le verdict « IP propre » en cache (`defaultDecisionSeconds`, 60 s par
défaut). Deux problèmes constatés en prod :
- un oubli de `defaultDecisionSeconds` (fichier non versionné, voir plus bas)
  laissait un robot banni servi pendant 60 s (prodbill, 29/11 : ~7 000
  requêtes après le ban) ;
- pendant une rafale de robots, chaque requête attendait la réponse de
  CrowdSec : des 403 à 3-4 s (prodbill, 26/11).

`traefik_dynamic.yml` n'est pas versionné (il contient la clé) : **chaque
serveur doit être modifié à la main**, un `git pull` ne suffit pas. Remplacer
la ligne `crowdsecMode: live` (et `defaultDecisionSeconds` s'il existe) par les
deux lignes ci-dessus. Traefik relit le fichier tout seul (`watch: true`), sans
redémarrage. Éditer avec `nano` (qui réécrit le même fichier) : le fichier est
monté seul, un éditeur qui le remplace n'est pas vu par le conteneur.
Vérifier sur le serveur : `docker compose logs --tail 20 crowdsec` montre
`GET /v1/decisions/stream` chaque seconde au lieu de `GET /v1/decisions?…`.
Ces lignes (statut 200) ne sont **pas** envoyées à la supervision : l'agent
(dépôt stack-service, `hote/conf.d/`) les jette, elles noieraient les vrais
logs CrowdSec. Un échec (statut ≠ 200) y arrive bien.

---

## Commandes utiles

```bash
# Logs Traefik
docker logs -f traefik-wildcard

# Logs CrowdSec
docker logs -f crowdsec

# Métriques CrowdSec (vérifier la lecture des logs)
docker exec crowdsec cscli metrics

# Lister les décisions de ban
docker exec crowdsec cscli decisions list

# Bannir/débannir une IP manuellement
docker exec crowdsec cscli decisions add --ip 1.2.3.4 --duration 24h --reason "manual ban"
docker exec crowdsec cscli decisions delete --ip 1.2.3.4

# Lister les alertes
docker exec crowdsec cscli alerts list
docker exec crowdsec cscli alerts inspect -d <ID>

# Whitelister une IP (via allowlist CrowdSec)
docker exec crowdsec cscli allowlists create my_allowlist -d "my allowlist"
docker exec crowdsec cscli allowlist add my_allowlist 172.18.0.0/24

# Arrêter tout
cd wildcard_conf/tests && docker compose down
cd wildcard_conf && docker compose down
```

---

## Dépannage

<details>
<summary><strong>Le certificat n'est pas émis</strong></summary>

```bash
# Dans traefik.yml, passer log.level de INFO à DEBUG,
# puis redémarrer Traefik et consulter :
docker logs traefik-wildcard 2>&1 | grep -i acme

# Vérifier le contenu du fichier ACME :
sudo cat wildcard_conf/letsencrypt/acme.json | python3 -m json.tool
```

Causes fréquentes :
- **Mauvaises clés API** — vérifiez le `.env` (OVH : 3 clés, Gandi : 1 token PAT)
- **Mauvaise variable d'environnement Gandi** — c'est `GANDIV5_PERSONAL_ACCESS_TOKEN`, pas `GANDI_API_KEY`
- **Token trop restrictif (OVH)** — les permissions minimales sont `POST` et `DELETE` sur `/domain/zone/VOTRE_DOMAINE/*`
- **Token expiré (Gandi)** — les PAT Gandi expirent au bout d'1 an maximum
- **Endpoint OVH incorrect** — `ovh-eu` pour l'Europe, `ovh-ca` pour le Canada
- **DNS pas encore propagé** — les resolvers `1.1.1.1` et `8.8.8.8` sont configurés dans `traefik.yml` pour accélérer la vérification
- **Port 443 bloqué** — vérifiez votre firewall
- **LiveDNS non activé (Gandi)** — le domaine doit utiliser les nameservers Gandi
- **Hôte simple : DNS ne pointe pas vers le serveur** — le TLS challenge nécessite que Let's Encrypt puisse joindre le port 443 de votre serveur via le domaine

</details>

<details>
<summary><strong>CrowdSec bloque tout (erreur 403 du plugin)</strong></summary>

Le plugin CrowdSec renvoie des erreurs 403 si la clé bouncer n'est pas configurée ou invalide :
```
ERROR: CrowdsecBouncerTraefikPlugin: statusCode:403
```

Vérifiez que `crowdsecLapiKey` dans `traefik_dynamic.yml` correspond bien à la clé générée par `cscli bouncers add`.

</details>

<details>
<summary><strong>CrowdSec ne montre aucune métrique</strong></summary>

- Vérifiez que Traefik écrit bien les logs dans `/var/log/traefik` à l'intérieur du conteneur.
- Vérifiez que `crowdsec/config/acquis.yaml` pointe sur le bon chemin.

</details>

<details>
<summary><strong>404 ou mauvais routeur</strong></summary>

- Vérifiez les labels (l'orthographe compte).
- Confirmez que le conteneur est bien sur le réseau `frontend`.
- Vérifiez l'interpolation des variables : `docker compose --env-file ../.env config`

</details>

---

## Sécurité

- **Ne commitez jamais le `.env`** — il contient vos secrets API. Le `.gitignore` l'exclut déjà.
- **Token OVH restreint** — utilisez les permissions minimales (`POST` + `DELETE` sur votre domaine uniquement) et restreignez à l'IP du serveur.
- **Token Gandi restreint** — utilisez "Restreint aux produits sélectionnés" et n'activez que la permission "Gérer la configuration technique des domaines".
- **Expiration du token Gandi** — les PAT Gandi expirent au bout d'1 an maximum. Planifiez le renouvellement.
- **`acme.json`** est créé automatiquement par Traefik avec les bonnes permissions (600).
- **Mettez à jour régulièrement** Traefik, CrowdSec et le plugin bouncer.
- Le fichier `traefik_dynamic.yml` contient la cl�� bouncer CrowdSec en clair — il est exclu du git via `.gitignore`.
- Le socket Docker est monté en lecture seule (`ro`).

---

## Fichiers de configuration

| Fichier | Rôle |
|---------|------|
| `wildcard_conf/docker-compose.yml` | Stack Traefik + CrowdSec + Logrotate |
| `wildcard_conf/traefik.yml` | Config statique : entrypoints, resolvers ACME, plugin CrowdSec |
| `traefik_dynamic_exemple.yml` | Template config dynamique (copier en `wildcard_conf/traefik_dynamic.yml`) |
| `wildcard_conf/env.example` | Modèle du `.env` (copier en `wildcard_conf/.env`) |
| `wildcard_conf/.env` | Secrets API + domaines (non commité) |
| `wildcard_conf/crowdsec/config/acquis.yaml` | Source de logs pour CrowdSec |
| `wildcard_conf/tests/docker-compose.yml` | Service de test whoami avec labels Traefik |
| `.gitignore` | Exclut `.env`, `traefik_dynamic.yml`, `acme.json`, logs et données CrowdSec |

---

## Sources et documentation

- [Traefik v3 — Documentation officielle](https://doc.traefik.io/traefik/)
- [Lego — Provider DNS OVH](https://go-acme.github.io/lego/dns/ovh/)
- [Lego — Provider DNS Gandi v5](https://go-acme.github.io/lego/dns/gandiv5/)
- [CrowdSec — Documentation](https://docs.crowdsec.net/)
- [CrowdSec Bouncer Traefik Plugin](https://github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin)
- [OVH — Créer un token API](https://eu.api.ovh.com/createToken/)
- [Gandi — Documentation API / PAT](https://api.gandi.net/docs/authentication/)


---

## Architecture

```
Internet (ports 80/443)
       |
       v
   Traefik v3
       |
       +-- HTTP :80 -> redirige vers HTTPS :443
       |
       +-- HTTPS :443
       |     |
       |     +-- Plugin CrowdSec (bouncer) -> decide allow/block
       |     |
       |     +-- Routeur app-ovh    -> *.domaine-ovh.fr    (cert wildcard OVH)
       |     +-- Routeur app-gandi  -> *.domaine-gandi.fr  (cert wildcard Gandi)
       |     +-- Routeur app-simple -> hote.autre.fr       (cert TLS challenge)
       |     |
       |     +-- Service backend (whoami, votre app...)
       |
       +-- Provider Docker (decouvre les conteneurs via le socket)
       +-- Provider File  (traefik_dynamic.yml, watched)

CrowdSec (interne, pas de port expose)
       |
       +-- Lit /var/log/traefik/access.log
       +-- Analyse les patterns (brute force, CVE, scans...)
       +-- Envoie les decisions au bouncer via LAPI :8080

Logrotate
       +-- Rotation quotidienne des logs (7 jours)

traefik-access (relais, aucun reseau)
       +-- tail -F /var/log/traefik/access.log -> sa sortie
       +-- l'agent de supervision de l'hote -> OpenObserve (flux acces_web)
```

### Resolvers ACME

| Resolver | Challenge | Wildcard | API DNS requise | Usage |
|----------|-----------|----------|-----------------|-------|
| `le-ovh` | DNS-01 | oui | OVH | `*.domaine.fr` pour domaines OVH |
| `le-gandi` | DNS-01 | oui | Gandi | `*.domaine.fr` pour domaines Gandi |
| `le-alpn` | TLS challenge | non | non | Hôte simple, n'importe quel registrar |

> **TLS challenge** (TLS-ALPN-01) : Let's Encrypt se connecte sur le port 443, Traefik répond avec un certificat temporaire de validation, et le vrai certificat est émis. Il suffit que le domaine pointe vers le serveur. Aucune API DNS n'est nécessaire, mais il ne supporte pas les wildcards.

### Contenu du dépot

```
wildcard_conf/                      # Configuration principale
  ├── docker-compose.yml            #   Stack Traefik + CrowdSec + Logrotate + relais supervision
  ├── traefik.yml                   #   Config statique Traefik
  ├── traefik_dynamic_exemple.yml   #   Template config dynamique (a copier)
  ├── crowdsec/config/acquis.yaml   #   Source de logs CrowdSec
  └── tests/docker-compose.yml      #   Service de test whoami
```

> Le dossier racine contient aussi une configuration **simple** (TLS challenge uniquement, pas de wildcard). Utile si vous n'avez besoin que d'un certificat par domaine.

---

## Contribuer

Les contributions sont les bienvenues. N'hésitez pas à ouvrir une issue ou une pull request.

## Licence

MIT — voir [`LICENSE`](LICENSE).

---

<p align="center">
  <sub>Maintenu par <a href="https://codecommun.coop">Coopérative Code Commun</a></sub>
</p>
