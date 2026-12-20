> Machine-translated from [README.md](README.md) into Français — corrections welcome.

# MiniVibe

<div align="center">
  <img src="packages/desktop/build/README-images/MiniVibe.png" alt="Capture d'écran de MiniVibe" width="auto" />
</div>

<p align="center">
  <a href="https://deepvibe.eu/minivibe">minivibe.eu</a>
</p>

MiniVibe est la **version MiniMax** de la famille *Vibe* — une application indépendante, locale d'abord, construite sur le moteur open-source ZCode (Apache-2.0), centrée sur un seul fournisseur : **MiniMax**. Elle a commencé comme un fork de ZCode et est depuis devenue son propre espace de travail ciblé : un modèle, un espace de travail, un partenaire — pas un agent.

La famille *Vibe* propose une application ciblée par fournisseur — DeepVibe (DeepSeek), KimiVibe (Kimi), LamaVibe (Ollama), KlausVibe (Claude), MiniVibe (MiniMax) et TwinVibe (Gemini) — chacune avec sa propre personnalité, son répertoire de données, sa base de données de sessions et son flux de travail. Les applications vivent **aux côtés** de ZCode : ZCode pour le flux de travail multi-fournisseurs, les applications Vibe pour un modèle, un espace de travail, un partenaire.

## Points forts

- **Identité et données propres :** personnalité, répertoire de données et base de données de sessions distincts pour chaque application Vibe — aucun chat, tâche ou identifiant partagé avec les applications sœurs.
- **Déplacer sans perdre l'historique :** reliez à nouveau un dossier d'espace de travail ou déplacez une tâche unique entre projets ; les sessions, tâches, groupes, automatisations, état d'archivage et mémoire de projet restent intacts.
- **Vue Archive :** archivez des tâches et restaurez-les depuis la vue Archive.
- **Compatible avec l'automatisation :** les tâches planifiées créées sans fil cible se lient à leur premier fil et le réutilisent.
- **Interface soignée :** polices Ubuntu, JetBrains Mono, Noto CJK et Noto Color Emoji intégrées ; sélecteur d'emojis dans le composeur (`Shift+Alt+E`) ; six langues d'interface.

## Téléchargements

Les installateurs pour macOS, Windows et Linux sont publiés dans [Releases](../../releases). Le programme de mise à jour intégré vérifie ce dépôt.

## Compilation depuis les sources

Nécessite Git, Node.js **24.14.0** et pnpm **10.33.2** (voir `mise.toml`).

```bash
pnpm bootstrap
# run the MiniVibe flavor in dev
pnpm dev:desktop:mini
# package (MiniVibe flavor)
ZCODE_MINI_IDENTITY=1 pnpm bundle:desktop -- --os linux --arch x64
```

## Clés API et point de terminaison MiniMax

MiniMax utilise des clés/points de terminaison distincts selon la région et le produit de facturation. Si MiniVibe signale
`401 invalid api key`, la clé ne correspond pas au point de terminaison sélectionné :

- **International** (`platform.minimax.io`) : `https://api.minimax.io/anthropic` — modèle
  MiniMax par défaut dans MiniVibe. Utilisez ici les clés internationales M Plan (`sk-cp…`) ou
  à la consommation (`sk-ap1…`).
- **Chine** (`platform.minimaxi.com`) : `https://api.minimaxi.com/anthropic` — sélectionnez le
  modèle Chine ou définissez cette URL de base dans les paramètres du fournisseur.
- **Chine M Plan** (`platform.minimax.cn`) : `https://api.minimax.cn/anthropic`.

Le modèle par défaut est celui international. Les versions de la saveur Vibe utilisent leur
configuration de fournisseur intégrée et désactivent les actualisations distantes de la configuration intégrée, afin que les versions en amont
ne puissent pas écraser ces points de terminaison.

## Licence et attribution

Construit sur ZCode (Apache-2.0) ; la licence et le NOTICE sont conservés. MiniVibe est un projet indépendant et n'est affilié ni à ZCode/Z.ai ni à MiniMax. MiniMax est une marque de son propriétaire ; le logo est utilisé avec l'autorisation de l'opérateur.
