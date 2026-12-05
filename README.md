# Kart Bonbon

Jeu de kart 3D pastel, jouable dans le navigateur (téléphone ou ordinateur), en solo ou en multijoueur jusqu'à 6.

## Mettre en ligne avec GitHub Pages

1. Sur github.com, crée un dépôt public (par exemple `kart-bonbon`).
2. **Add file → Upload files**, dépose `index.html` (et ce README), puis **Commit changes**.
3. **Settings → Pages** : Source = *Deploy from a branch*, Branch = `main` et dossier `/ (root)`, puis **Save**.
4. Après une ou deux minutes, le jeu est en ligne à l'adresse `https://TON-PSEUDO.github.io/kart-bonbon/`.

## Jouer à plusieurs

- Tout le monde ouvre l'adresse du jeu sur son téléphone.
- L'hôte touche **Multijoueur → Créer une partie** et donne le code de 4 lettres.
- Les autres touchent **Multijoueur**, saisissent le code, puis **Rejoindre**.
- L'hôte lance la course. Il doit garder la page ouverte pendant la partie.

La connexion entre téléphones passe par PeerJS (WebRTC) : aucun compte n'est nécessaire.

## Commandes

- Tactile : boutons à l'écran, accélération automatique.
- Clavier : ← → tourner, ↓ freiner, Espace drift, E objet, P pause.

Astuce : sur téléphone, « Ajouter à l'écran d'accueil » donne le jeu en plein écran.
