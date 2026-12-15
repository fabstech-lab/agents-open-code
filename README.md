# Kit « Équipe de développement IA » pour OpenCode

Un chef d'équipe et quatre rôles. Un rôle = un fichier Markdown : sa consigne (le texte), ses droits (`permission`) et, si tu veux, son modèle.

| Rôle | Fichier | Peut écrire | Verdict |
|---|---|---|---|
| Chef d'équipe (agent principal) | `.opencode/agents/chef.md` | rien : il fait circuler le travail | — |
| Architecte | `.opencode/agents/architecte.md` | `equipe/PLAN.md` | — |
| Développeur | `.opencode/agents/dev.md` | tout le code, sauf `equipe/` | — |
| Tech lead | `.opencode/agents/tech-lead.md` | `equipe/REVUE.md` | VALIDÉ / À REFAIRE |
| Testeur | `.opencode/agents/testeur.md` | `equipe/TESTS.md` | VALIDÉ / RECALÉ |

Règle d'or : **un seul membre a le droit de modifier le code, le dev.** Les autres regardent, critiquent et écrivent leur avis dans `equipe/`.

## Installer
1. Copie le dossier `.opencode/` à la racine de ton projet (ou dans `~/.config/opencode/` pour l'avoir partout : les fichiers `agents/` et `commands/` y sont lus aussi).
2. Lance OpenCode dans le projet.
3. `/agents` doit montrer `chef` ; `@architecte`, `@dev`, `@tech-lead`, `@testeur` apparaissent quand tu tapes `@`.

## Utiliser
```
/equipe Une app qui regarde ce qu'il y a dans mon frigo (photo) et propose 3 recettes de moins de 30 minutes
```
ou choisis l'agent `chef` avec `/agents` et décris ton besoin.

Le chef appelle dans l'ordre analyste → architecte → dev → tech lead → sécurité → testeur → rédacteur. Si le besoin est ambigu, l'analyste pose ses questions à l'utilisateur via le chef avant de continuer (2 passages maximum). Un `À REFAIRE` ou un `RECALÉ` renvoie au dev, 3 allers-retours maximum : au-delà, c'est à toi de trancher.

## Ce qui est écrit dans `equipe/`
- `PLAN.md` : le plan en étapes (architecte).
- `REVUE.md` : la relecture et le verdict du tech lead.
- `TESTS.md` : les essais du testeur et ce qu'il reste à vérifier par un humain.

Le travail passe d'un rôle à l'autre **par ces fichiers**, pas par des résumés : c'est ce qui fait foi.

## Régler un rôle
- **Caractère** : le texte sous le `---` est le prompt système. Change le ton, les points à contrôler, les interdits.
- **Droits** : `permission.edit` (quels fichiers), `permission.bash` (quelles commandes), `permission.task` (qui peut appeler qui).
- **Modèle** : ajoute `model: fournisseur/modèle` dans l'en-tête. Idée : un modèle plus fort pour l'architecte et le tech lead, un modèle économique pour le dev.
- **Autre domaine que le code** : garde la structure (planifier / produire / relire / tester), change les consignes et les fichiers du dossier `equipe/`.

## Modèles par agent (config RTX 3090 - 24 Go)

Chaque agent utilise un modèle Ollama adapté à sa tâche, choisi pour tenir entièrement dans 24 Go de VRAM :

| Agent | Modèle Ollama | Empreinte VRAM approx. |
| --- | --- | --- |
| `chef` | `ollama/qwen3:8b` | ~5 Go |
| `analyste` | `ollama/qwen3:14b` | ~9 Go |
| `architecte` | `ollama/qwen3:14b` | ~9 Go |
| `dev` | `ollama/qwen3-coder:30b` | ~19 Go |
| `tech-lead` | `ollama/qwen3-coder:30b` | ~19 Go (déjà chargé après le dev) |
| `testeur` | `ollama/qwen3:8b` | ~5 Go |
| `securite` | `ollama/qwen3-coder:30b` | ~19 Go (déjà chargé après le tech-lead) |
| `redacteur` | `ollama/qwen3:14b` | ~9 Go (déjà chargé pour l'architecte) |

Prérequis :

1. Installer et lancer [Ollama](https://ollama.com) (`ollama serve`).
2. Télécharger les modèles :
   ```bash
   ollama pull qwen3:8b
   ollama pull qwen3:14b
   ollama pull qwen3-coder:30b
   ```
3. Aucune configuration supplémentaire n'est nécessaire : Ollama est un fournisseur natif d'OpenCode avec découverte automatique des modèles locaux, et les agents référencent leur modèle via `model: ollama/<modèle>` dans leur en-tête.
