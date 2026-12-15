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


## Fonctionnement du pipeline

```mermaid
flowchart TD
    U["👤 Utilisateur"]
    C["🎩 chef (qwen4)"]
    A["📋 analyste (qwen4)"]
    AR["🏗️ architecte (qwen4)"]
    D["💻 dev (qwen4)"]
    TL["🔍 tech-lead (qwen4)"]
    S["🔐 securite (qwen4)"]
    T["🧪 testeur (qwen4)"]
    R["📝 redacteur (qwen4)"]

    U --> C
    C -->|"besoin brut, mot pour mot"| A
    A -->|"ATTENTE : QUESTIONS"| C
    C -->|"relais des questions"| U
    U -->|"réponses"| C
    C -->|"rappel avec réponses"| A
    A -->|"PRÊT"| C
    C --> AR
    AR -->|"PLAN.md"| D
    D -->|"code livré"| TL
    TL -->|"VERDICT : À REFAIRE"| D
    TL -->|"VALIDÉ"| S
    S -->|"VERDICT : RISQUE"| D
    S -->|"SÛR"| T
    T -->|"VERDICT : RECALÉ"| D
    T -->|"VALIDÉ"| R
    R -->|"documentation"| U

    style C fill:#f9e79f,stroke:#b7950b
    style D fill:#d6eaf8,stroke:#2874a6
    style A fill:#e8daef,stroke:#6c3483
    style S fill:#fadbd8,stroke:#cb4335
```

L'analyste peut faire revenir la main à l'utilisateur (`ATTENTE : QUESTIONS`, 2 passages maximum). Les trois verdicts négatifs (`À REFAIRE`, `RISQUE`, `RECALÉ`) retombent sur le dev : le chef limite à 3 allers-retours avant de rendre la main à l'utilisateur. Toute l'équipe utilise le même modèle (Qwen4) : aucun rechargement de modèle entre les agents, du début à la fin du pipeline.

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

## Modèles par agent (config RTX 3090 : 24 Go VRAM + 32 Go RAM)

Toute l'équipe tourne sur **Qwen4-35B-A3B** (MoE : 35B de paramètres totaux, 3B actifs par token, contexte natif 1M, multimodal), via `model: ollama/qwen4` dans l'en-tête de chaque agent.

| Agent | Modèle Ollama |
| --- | --- |
| `chef` | `ollama/qwen4` |
| `analyste` | `ollama/qwen4` |
| `architecte` | `ollama/qwen4` |
| `dev` | `ollama/qwen4` |
| `tech-lead` | `ollama/qwen4` |
| `securite` | `ollama/qwen4` |
| `testeur` | `ollama/qwen4` |
| `redacteur` | `ollama/qwen4` |

Pourquoi un seul modèle :

- **Aucun rechargement** entre agents, du début à la fin du pipeline.
- **Offload hybride GPU + RAM** : seuls 3B de paramètres sont actifs par token, Ollama répartit automatiquement les poids entre les 24 Go de VRAM et la RAM (débit constaté sur ce type de config : 50 à 80 tokens/s).
- **Contexte 1M natif** et multimodal.

Prérequis :

1. Installer et lancer [Ollama](https://ollama.com) (`ollama serve`), avec au minimum 32 Go de RAM système en plus des 24 Go de VRAM.
2. Télécharger le modèle :
   ```bash
   ollama pull qwen4
   ```
3. Limiter le contexte à 32k-128k : le KV cache du contexte 1M dépasse la RAM disponible.
4. Aucune configuration supplémentaire n'est nécessaire : Ollama est un fournisseur natif d'OpenCode avec découverte automatique des modèles locaux.

Variante plein VRAM (24 Go, sans offload RAM) : voir la branche `modeles-qwen4-scenario2`, qui garde `qwen3:8b` pour le chef et le testeur.
