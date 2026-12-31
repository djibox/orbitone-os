> [Manuels](_index.md) · Utiliser · **Aperçu du développement** · [English](en/GLASS_CONSOLE.md)

# Console, applications locales et batterie

**Aperçu du 31 décembre 2026.** Ces fonctions sont en développement. Les images de l’alpha publique du 28 décembre ne contiennent pas cette révision. Consultez les [notes de version](RELEASE_NOTES.md) avant de suivre ces étapes.

## Essayer la console sans exécuter de commande

Appuyez sur **F1**, puis sur **F4** pour agrandir la fenêtre. Saisissez `nginx st`. Trois choix apparaissent. `status` vérifie l’état du serveur, `start` le démarre et `stop` l’arrête. Sélectionnez `status` avec les flèches puis appuyez sur **Entrée**. Relisez la ligne avant de l’exécuter.

| Pour… | Utilisez… |
| --- | --- |
| Voir les 60 commandes de Glass | **Ctrl+Espace** sur une ligne vide |
| Filtrer les commandes et corriger une faute | Saisissez `ng` puis poursuivez jusqu’à `nginxx` |
| Parcourir les choix | **↑**, **↓**, **Maj+Tab** ou la molette |
| Insérer une proposition | **Tab** ou un clic sur la ligne |
| Fermer la liste sans modifier la saisie | **Échap** quand la liste est visible |
| Compléter un chemin | **Ctrl+Espace** ou **Tab** après `cat /etc/` |
| Accepter le texte grisé | **→** en fin de ligne |
| Retrouver une commande | **Ctrl+R**, saisissez un mot puis **Entrée** pour reprendre la ligne |
| Effacer l’affichage en gardant l’historique | **Ctrl+L** |

**Entrée** insère la proposition après ouverture explicite ou navigation dans la liste. Une seconde pression exécute la commande. Si la liste s’est ouverte en cours de frappe et que vous n’avez rien sélectionné, **Entrée** exécute votre texte. La complétion fonctionne hors ligne et porte sur les commandes, les arguments et les chemins. Elle n’analyse pas le code Python.

## Installer et vérifier les applications

En session administrateur, appuyez sur **F7**, saisissez `app` puis validez. Dans App Center, choisissez **Installer** puis **Lancer**. Les deux applications sont intégrées à l’image. Pour effectuer la même installation au clavier et vérifier les fichiers, exécutez chaque ligne séparément dans **F1**.

```text
app install nginx
app status nginx
app install python
app status python
```

Si l’écriture du manifeste VFS échoue, relevez le message complet et vérifiez avec `df` l’espace disponible. Vérifiez que le volume destiné aux applications est accessible en écriture. Relancez l’installation de l’application concernée puis vérifiez son état. La conservation après redémarrage dépend du volume Data. Sauvegardez les fichiers modifiés avant de quitter une session sur clé.

## Tester un site local avec Nginx

```text
nginx -t
nginx start
nginx get /
nginx status
```

Attendez une réponse **HTTP 200**. Dans Oweb, ouvrez `about:nginx` pour revoir la dernière page d’accueil obtenue. Pour modifier le site, ouvrez `/var/www/html/index.html` dans Fichiers avec **F3** et enregistrez avec **Ctrl+S**. Exécutez de nouveau `nginx get /`.

- `nginx config` affiche la configuration. Avant de modifier `/etc/nginx/nginx.conf`, gardez une copie. Vérifiez avec `nginx -t` avant `nginx reload`. Pour arrêter le serveur, utilisez `nginx stop`.
- Conservez `listen 127.0.0.1:8080`, `root /var/www/html` et `index index.html`. La configuration accepte 8 Kio et chaque fichier web 48 Kio.

## Vérifier Nginx sur TCP dans R7

Après avoir démarré Nginx, exécutez ces commandes en administrateur.

```text
nginx check
nginx network
```

La première commande doit afficher `TCP 127.0.0.1:8080 · HTTP/1.1 200 OK`. Ce test fonctionne hors ligne. La seconde indique les ports en écoute. Le premier démarrage utilise la boucle locale. Des réglages enregistrés peuvent exposer un port au redémarrage. Réservez les essais des hôtes virtuels, de HTTPS et du proxy inverse à un réseau de laboratoire isolé. Fermez les écoutes externes avec `nginx listen off` et `nginx https off`. Utilisez `nginx disable` pour désactiver le démarrage automatique et `nginx stop` pour arrêter le service actif.

## Exécuter un script avec MicroPython

```text
python --version
python -c "print(6*7)"
python /opt/apps/python/hello.py
python default
```

Le calcul affiche **42**. Pour choisir le script exécuté par **Lancer**, utilisez `python default /opt/apps/python/hello.py` ou indiquez le chemin absolu de votre propre fichier. La commande `python` sans argument lance le script sélectionné. Utilisez l’éditeur pour les scripts sur plusieurs lignes.

Le port MicroPython 1.25.0 accepte les scripts UTF-8 jusqu’à 32 Kio. Il ne prend pas en charge pip, les extensions CPython, les imports externes ou les nombres flottants.

## Lire la batterie et l’alimentation

Cliquez sur la batterie ou appuyez sur **F8** puis **E**. Comparez le panneau avec `power status`. Après un changement de branchement, attendez dix secondes avant de relire la valeur.

| Affichage | Interprétation |
| --- | --- |
| Éclair vert et pourcentage | Charge active |
| Sur batterie | Utilisation sans secteur. Orange à 20 % et rouge à 10 % |
| Sur secteur | Alimentation externe sans charge active, y compris lorsque la batterie est pleine |
| UEFI ou Au démarrage | Mesure initiale uniquement. Sans niveau fiable, le pourcentage reste masqué |

## Isoler un problème matériel

Dans **F1**, lancez `hardware l14` puis `hardware touchpad`. Comparez les compteurs avant et après cinq secondes sur le pavé seul. Répétez avec le TrackPoint seul. Notez si le pointeur suit le doigt. Une hausse de `ps2_motion` ne suffit pas à prouver que le pavé répond.

Pour les radios, relevez `wifi status`, `wifi probe --json` et `bluetooth status --json`. Une carte détectée peut rester sans pilote actif. Une liste de réseaux relevée au démarrage ne confirme aucune connexion. Sur le L14 testé, le TrackPoint répondait et le pavé, le Wi-Fi et le Bluetooth restaient indisponibles. Testez votre machine depuis la clé avant toute installation. Réinstaller la même image n’ajoute aucun pilote.

**Essai de R7 sur clé USB.** Démarrez l’ISO en UEFI. Lancez `hardware l14 test` en administrateur. Glissez un doigt sur le pavé puis lancez `hardware touchpad`. Vérifiez que le curseur suit le doigt et que `i2c_motion` augmente. Si un adaptateur Bluetooth apparaît, lancez `bluetooth on` puis `bluetooth status`. Un contrôleur Intel qui réclame un micrologiciel SFI ne peut pas démarrer avec cette version. La commande facultative `wifi clock` demande brièvement l’horloge MAC de l’AX211. Le microcode Wi-Fi est externe. L’association native reste indisponible.

[Revenir au bureau Glass](ORBIT_WORKSPACE.md) · [Comparer les essais](QUALIFICATION_ORBITONE.md) · [Dépannage](FIELD_GUIDE.md)
