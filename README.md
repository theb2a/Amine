# Les défis d'Amine 🎯

Page pour encourager un enfant de 6 ans à réussir ses défis.

- On écrit un **défi** (ex. « Ranger ma chambre ») : il s'affiche en haut de la page. On peut avoir plusieurs défis.
- 👍 **Bonne action** : le pion avance sur un chemin de 20 cases (nombre de pas réglable).
- Les pas ne repartent jamais à zéro : 🍪 collation spéciale, 🧸 jouet, 🎮 jeu vidéo sont des étapes. Arrivé à la dernière, le défi est réussi.
- 🙋 **Interface enfant** (`enfant.html`) : l'enfant demande des pas (« J'ai rangé », « J'ai aidé »…). Le parent accepte ou refuse depuis sa page, et le pion n'avance qu'après accord.
- ⚙️ Réglages : défi, position et nom des récompenses, pas, pion, son et voix, code famille.
- La progression est enregistrée dans une base Supabase (tables `amine_*`), protégée par un code famille (parent) et un code enfant (demandes seulement). Sans connexion, elle reste gardée sur l'appareil.

En ligne : https://theb2a.github.io/Amine/
