> [Manuels](_index.md) · Utiliser · **Alpha publique** · [English](en/OWEB_GLASS.md)

# Oweb Glass

![Emblème Oweb](assets/oweb_logo_o1.png)

Dans [Orbit Workspace](ORBIT_WORKSPACE.md), ouvrir un onglet et tester la navigation, les titres, les liens, le mode lecture et l’inspecteur sur des pages contrôlées. Distinguer les médias absents et les erreurs de rendu des échecs de connexion.

Utiliser des données fictives. Écarter les identifiants de production et les liens vers des documents privés. Avant de transmettre un diagnostic, retirer les paramètres des URL et les jetons.

`web test` exerce des requêtes HTTP locales, dont celle du tableau de bord protégé. Pour évaluer un service en fonctionnement, utiliser un second client autorisé sur un réseau isolé et suivre le [guide des services](services-configuration-guide.md).

**Aperçu du site local.** Sur la version de développement uniquement, [Nginx dans Glass](GLASS_CONSOLE.md) fournit une page à `about:nginx`. Cette vue ne propose pas d’accès depuis le réseau.
