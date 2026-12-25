# Procédure : Vercel

Suivie par `/livrer` quand l'hébergeur du site est Vercel. `<site>` est le chemin
absolu du site, `<identifiant>` son nom de dossier (`demo-maison-lumen`), qui sert
aussi de nom de projet chez Vercel.

## L'outil

L'outil en ligne de commande de Vercel, lancé par `npx` dans une version fixée :

```bash
npx -y vercel@69.7.0 <commande> --cwd "<site>"
```

Avant chaque livraison, compare avec la dernière version (`npm view vercel
version`) : passe à la plus récente si elle l'est depuis quelques jours, et mets à
jour ce fichier.

**Interdit** (le hook `protect-secrets` le bloque) : `env pull`, `pull` et
`env run`, qui recopient les clés en clair. Pour savoir quelles variables existent,
`env ls` suffit : il n'affiche que les noms.

Écris la commande en entier à chaque appel : rangée dans une variable du shell
(`V="npx -y vercel@69.7.0"; $V env …`), zsh ne la découpe pas en mots et ne
lance rien (« command not found »), et un filtre `grep` en aval peut masquer
l'erreur (constaté le 2026-12-25).

**Confirmations exigées par l'outil** (depuis la 69.7, quand un agent le
pilote) : une commande destructrice ou qui touche la production (`env remove`,
`firewall publish`…) ne s'exécute pas avec `--yes` seul. Elle répond en JSON
`"confirmation_required"` et donne la commande à relancer, avec
`--confirm-name <cible>` (et `--effects-digest <empreinte>` pour le pare-feu).
Montre ses effets (`data.effects`) à l'utilisateur et ne relance qu'après son
accord. Pour retirer une variable, écris `env remove` : le hook
`block-permanent-delete` lit `env rm` comme une suppression de fichier.

## 1. Connexion

```bash
npx -y vercel@69.7.0 whoami
```

Non connecté : demande à l'utilisateur de taper lui-même
`! npx -y vercel@69.7.0 login` (connexion dans le navigateur ; tu ne vois jamais ses
identifiants), puis relance `whoami`. Vérifie que le compte est celui prévu par la
ligne « Hébergeur » du cadrage (compte du prestataire, ou compte du client).

## 2. Projet

Premier déploiement seulement (sinon `<site>/.vercel/project.json` existe déjà) :

```bash
npx -y vercel@69.7.0 link --yes --project <identifiant> --cwd "<site>"
```

Il crée le projet chez Vercel et le lien local `<site>/.vercel/` (exclu de git par
le `.gitignore` du site : vérifie-le). Vercel reconnaît Next.js et Vite tout seuls
(un site Vite est construit par `npm run build` et servi depuis `dist/`).

Constaté au premier déploiement (2026-10-26), `link` fait aussi deux choses sans
le demander :

- **Il tente de relier le dépôt GitHub au projet.** S'il y parvient, chaque push
  mettrait le site en ligne sans passer par `/livrer`. Avant le premier
  déploiement, le site doit donc avoir un `vercel.json` qui coupe ces déploiements
  automatiques (à committer, et à noter dans le journal de la fiche) :

  ```json
  {
    "$schema": "https://openapi.vercel.sh/vercel.json",
    "git": { "deploymentEnabled": false }
  }
  ```

  Si le site a déjà un `vercel.json` (en-têtes de sécurité, par exemple), ajoute
  la clé `git` à côté. Le script des prérequis refuse la livraison tant qu'elle
  manque. Pour un dépôt privé auquel l'application GitHub de Vercel n'a pas
  accès, `link` répond « repository couldn't be found » : le projet est quand
  même créé, et c'est le résultat voulu (constaté le 2026-12-24).

- **Il choisit la région des fonctions et la version de Node.js.** Par défaut
  (2026-12-24) : Washington (`iad1`) et Node 26. Vérifie avec
  `npx -y vercel@69.7.0 project inspect <identifiant> --cwd "<site>"` : un site
  dont la base est en Europe fixe `"regions": ["fra1"]` (Francfort) dans
  `vercel.json`, et le `package.json` fixe `"engines": { "node": "24.x" }`, la
  version sur laquelle tourne `/verifier`.

- **Il écrit un `.env.local`** contenant un jeton temporaire d'accès aux services
  de Vercel (`VERCEL_OIDC_TOKEN`). Le fichier est exclu de git ; ne le lis jamais
  (le hook l'interdit de toute façon).

## 3. Variables d'environnement

Liste les variables nécessaires d'après `<site>/.env.example`, puis celles déjà
connues de Vercel :

```bash
npx -y vercel@69.7.0 env ls --environment production --cwd "<site>"
```

Pour chaque **clé secrète** manquante, l'utilisateur copie la clé (tableau de bord
Stripe, Resend…), puis tape lui-même cette commande, qui la lit dans son
presse-papiers sans l'afficher :

```
! pbpaste | npx -y vercel@69.7.0 env add <NOM> --environment production --yes --cwd "<site>"
```

Lancée avec `!`, la commande n'a pas de terminal interactif : sans valeur sur
l'entrée standard, Vercel refuse (« missing_value ») au lieu de la demander
(constaté le 2026-11-15 avec la 65.14.0). Après l'ajout, rappelle-lui de copier
autre chose pour vider son presse-papiers.

Une valeur **non secrète** (adresse email, adresse du site) peut être ajoutée
par toi, en clair sur l'entrée standard :

```bash
printf '%s' '<valeur>' | npx -y vercel@69.7.0 env add <NOM> --environment production --yes --cwd "<site>"
```

Contrôle ensuite avec `env ls` que chaque variable existe : une commande qui
échoue ne l'affiche pas toujours clairement à l'utilisateur.

| Variable | Recette | Mise en ligne |
|---|---|---|
| Clé Stripe | Clé de **test** (`sk_test_…`) : compte de test du prestataire pour une démo, mode test du compte du client sinon | Clé **réelle restreinte** du client (`rk_live_…`, droits limités à la création des paiements) |
| Adresse du site (`SITE_URL`) | `https://<identifiant>.vercel.app` | `https://<domaine>` |

Depuis la version 69, toute variable est stockée comme **secrète** par défaut
(illisible dans le tableau de bord et par `env pull`) : `--sensitive` est
inutile, et l'environnement se donne par `--environment production`
(l'ancienne forme `env add NOM production` est dépréciée). Un secret
technique que personne n'a besoin de connaître (`CRON_SECRET`, clé d'empreinte)
se génère directement chez Vercel, sans que sa valeur s'affiche :
`openssl rand -hex 32 | tr -d '\n' | npx -y vercel@69.7.0 env add <NOM> --environment production --yes --cwd "<site>"`.

L'utilisateur colle **seulement** la commande : rien après le chemin du site
(une adresse collée à la suite a été lue comme un nom de dossier, 2026-12-24).

N'utilise jamais `--value` : la valeur passerait par toi. Changer une variable
demande de redéployer pour qu'elle soit prise en compte.

**Site Vite** (par exemple le CRM, Vite + Supabase) : les variables `VITE_*` sont
**intégrées au code au moment de la construction**, et donc lisibles par tout
visiteur. Elles ne contiennent jamais de secret (`.env.example` du site le
rappelle) : ce sont des valeurs non secrètes, que tu ajoutes avec `printf`
comme ci-dessus (adresse du projet Supabase, clé **publique** `sb_publishable_…`
de la production). Une variable optionnelle qui active une fonction hors
périmètre (par exemple `VITE_INBOUND_EMAIL`, `VITE_IS_DEMO`) ne doit **pas**
exister chez Vercel : contrôle-le avec `env ls`. La clé `secret` ou
`service_role` de Supabase ne va jamais dans une variable `VITE_*`.

## 4. Déployer

```bash
npx -y vercel@69.7.0 deploy --prod --yes --cwd "<site>"
```

Le hook `confirmer-production` demande la confirmation de l'utilisateur. Piloté
par un agent, l'outil répond en JSON : il donne l'adresse du déploiement et
l'adresse stable du site, `https://<identifiant>.vercel.app`. Vérifie ensuite :

```bash
npx -y vercel@69.7.0 inspect <adresse-du-déploiement> --cwd "<site>"
curl -s -o /dev/null -w "%{http_code}\n" https://<identifiant>.vercel.app
```

`inspect` doit afficher `status ● Ready`, `target production` et l'adresse stable
dans « Aliases » ; son `id` (`dpl_…`) va dans la colonne « Déploiement » de la
fiche ; `curl` doit répondre `200` : le site est public, sans connexion à
Vercel (une page de connexion ou un `401` signale une protection des déploiements
activée sur le projet).

Échec de construction : lis le journal affiché. Si `/verifier` passe en local, la
cause est presque toujours une différence d'environnement (variable manquante,
version de Node) : corrige-la, ne contourne jamais une vérification.

## 5. Domaine (mise en ligne seulement)

```bash
npx -y vercel@69.7.0 domains add <domaine> <identifiant> --cwd "<site>"
npx -y vercel@69.7.0 domains inspect <domaine>
```

`inspect` donne les enregistrements DNS à créer chez le registraire du domaine (là
où il a été acheté). Selon la ligne « Nom de domaine » du cadrage, c'est
l'utilisateur ou le client qui les crée ; rédige-lui les valeurs exactes. Relance
`inspect` jusqu'à ce que le domaine soit vérifié (de quelques minutes à quelques
heures), puis redéploie.

Dès que le DNS pointe vers Vercel, le domaine sert le **déploiement en cours**,
même s'il s'agit encore de la recette : ne crée les enregistrements qu'au
moment de la mise en ligne, ou préviens l'utilisateur.

Le domaine nu et `www` servent d'abord le site en double. Redirige `www` vers
le domaine nu (redirection permanente 308), avec l'accord de l'utilisateur :

```bash
npx -y vercel@69.7.0 api /v9/projects/<identifiant>/domains/www.<domaine> -X PATCH -F redirect=<domaine> -F redirectStatusCode=308 --cwd "<site>"
curl -sI 'https://www.<domaine>/une-page?x=1'   # 308, location: https://<domaine>/une-page?x=1
```

## 6. Pare-feu (limites d'appels)

Les limites d'appels par adresse IP demandées par la fiche du site se règlent
avec l'outil, sans le tableau de bord (constaté le 2026-12-25, offre Pro) :

```bash
npx -y vercel@69.7.0 firewall rules add "<nom>" --description "<pourquoi>" --condition '<JSON>' --action rate_limit --rate-limit-requests <n> --rate-limit-window <secondes> --rate-limit-keys ip --yes --cwd "<site>"
npx -y vercel@69.7.0 firewall diff --cwd "<site>"
npx -y vercel@69.7.0 firewall publish --cwd "<site>"   # demande --confirm-name et --effects-digest
npx -y vercel@69.7.0 firewall status --cwd "<site>"    # « Rules  N active »
```

Conditions utiles : toute Server Action de Next.js, quel que soit le chemin,
`{"type":"header","key":"next-action","op":"ex"}` ; une page,
`{"type":"path","op":"eq","value":"/panier"}`. `add` ne fait qu'un brouillon :
rien ne s'applique avant `publish`, qui agit tout de suite, sans redéploiement.
Une IP qui dépasse la limite reçoit `429` jusqu'à la fin de la fenêtre. Les
clés autres que l'adresse IP (en-tête, empreinte) demandent l'option payante
« Priority ».

## Revenir en arrière

Si la vérification en ligne échoue sur un site déjà ouvert au public :

```bash
npx -y vercel@69.7.0 rollback --cwd "<site>"
```

Le site revient instantanément à la version précédente ; la nouvelle reste
disponible pour comprendre le problème.

## Offres

L'offre gratuite (Hobby) interdit l'usage commercial : elle ne convient qu'aux
démonstrations. Un site client demande l'offre payante (Pro) sur le compte prévu
par le cadrage.
