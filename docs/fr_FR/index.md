# Plugin MySkoda

Suivi et pilotage d'un véhicule Škoda par l'API publique officielle MyŠkoda.

> Documentation du plugin en version 0.92 beta, publiée le 06/12/2026. Elle décrit ce que permet l'API publique de Škoda à cette date (version 1.3.0). Škoda peut faire évoluer son API : ce qui est écrit ici, en particulier le quota de requêtes et la liste des commandes possibles, vaut pour cette version. Documentation de l'API chez Škoda (en anglais) : [public.api.connect.skoda-auto.cz/docs](https://public.api.connect.skoda-auto.cz/docs), avec son [journal des évolutions](https://public.api.connect.skoda-auto.cz/docs/changelog) et sa [référence technique détaillée](https://public.api.connect.skoda-auto.cz/docs/swagger-ui/index.html), qui liste chaque demande que le plugin peut adresser à Škoda.

Prérequis : Jeedom 4.4 ou plus récent (le plugin est testé sur Jeedom 4.6), sous Debian 12 ou Debian 13. Debian 11 est en fin de vie (elle n'est plus maintenue depuis le 31 août 2026) : la logique est de passer à Debian 12 au minimum. Pour autant, le plugin y fonctionne aujourd'hui : un testeur fait tourner la version 0.81 sous Debian 11.11 avec PHP 7.4.33 (installation, mise à jour, lecture du véhicule, points de recharge, rapport de diagnostic). Le plugin n'a ni démon ni dépendance.

Langues : français et anglais. L'écran suit la langue de Jeedom (Réglages → Système → Configuration → Général) ; cette documentation existe dans les deux langues, et les boutons « Documentation » et « Changelog » de Jeedom l'ouvrent dans la langue de Jeedom ; le rapport de diagnostic et le log restent en français. Le nom des commandes est donné dans la langue de Jeedom au moment où le véhicule est ajouté.

Unités : le réglage « Unités d'affichage » de la configuration du plugin propose « Métrique (km) » ou « Impérial (miles) ». En impérial, la tuile, le journal de bord et ses exports affichent des miles, des mph, des miles par kWh (électrique) ou des miles par gallon britannique (thermique). Il vaut pour tous les véhicules et ne dépend pas de la langue. Seul l'affichage change : les valeurs des commandes restent en kilomètres, les températures en °C. Le réglage « Monnaie », juste à côté, choisit le signe affiché près des prix et des coûts (€, £, CHF ou $) ; aucun montant n'est converti, les prix se saisissent dans votre monnaie.

## Mise en service

### 1. Créer une clé dans l'application MyŠkoda

Sur le téléphone, dans l'application MyŠkoda : Profil, puis Maison intelligente. Créez une clé et copiez-la.

![Écran Maison intelligente de l'application MyŠkoda](images/cle-api.png)

Cet écran liste vos clés (cinq au plus), permet d'en créer une et affiche le numéro de série du véhicule (VIN), à copier pour l'étape 3. Une clé vaut pour les véhicules choisis à sa création, et elle expire : sa date de fin est indiquée sous son nom.

### 2. Saisir la clé dans Jeedom

Dans la configuration du plugin, rubrique « Clé API MyŠkoda », collez la clé puis sauvegardez. Les deux rythmes de lecture (à l'arrêt et en charge, et en déplacement) peuvent rester tels quels. Une fois la clé enregistrée et un véhicule ajouté, le bandeau en tête de cette page indique jusqu'à quand la clé est valable et si vos véhicules sont à jour ; le tableau « Vos véhicules » donne pour chacun son niveau de batterie ou de carburant, sa dernière remontée et les requêtes qui lui restent dans l'heure.

### 3. Ajouter le véhicule

Dans le plugin, cliquez sur « Ajouter un véhicule » et saisissez son numéro de série (17 caractères). Le plugin vérifie auprès de Škoda que la clé couvre ce véhicule, puis crée l'équipement, nommé d'après la désignation que Škoda donne au véhicule, dans la catégorie Énergie. Cet ajout coûte deux requêtes sur le quota de l'heure : la vérification, puis la première lecture. Il reste à lui choisir un objet parent.

Škoda ne permet pas à un plugin de lister les véhicules d'un compte : c'est pourquoi le numéro de série est demandé, une fois par véhicule.

Les commandes sont créées à la première lecture, faite dès l'ajout du véhicule : seules celles que le véhicule fournit sont créées. Certaines sont créées masquées (câble verrouillé, coffre, capot, feux, mode de charge, expiration de la clé…) : elles se rendent visibles par leur case « Afficher ».

> **À LIRE : le journal de bord démarre vide.**
> **Škoda ne fournit aucun historique aux plugins. Les trajets, les recharges, les pleins et les statistiques sont reconstitués par le plugin à partir de ce qu'il relève lui-même, à compter de son installation. Juste après l'installation, ces onglets sont donc vides : ils se remplissent au fil des trajets. L'historique affiché par l'application MyŠkoda n'est pas repris.**

## Commandes

Le plugin crée les commandes à la première lecture, d'après ce que le véhicule fournit : une électrique n'a pas les commandes de carburant, une thermique n'a pas celles de la charge, et une commande d'action n'existe que si Škoda l'annonce pour ce véhicule. Les listes ci-dessous donnent le nom de chaque commande tel qu'il est créé dans un Jeedom en français, son type, et ce qu'elle vaut. Une commande binaire vaut 1 pour oui et 0 pour non. Les dates s'écrivent `AAAA-MM-JJ HH:MM:SS`, à l'heure de Jeedom. Quand un état est donné « tel que Škoda le transmet », la valeur est un mot en majuscules et en anglais ; la tuile, elle, l'affiche traduit. Les valeurs des commandes sont toujours en unités métriques (km, km/h, °C), même si le réglage « Unités d'affichage » est sur « Impérial (miles) » : ce réglage ne convertit que ce qui s'affiche sur la tuile et dans le journal de bord. Un scénario compare donc toujours des kilomètres.

### Véhicule

- **Nom** (info/string) : nom donné au véhicule dans l'application MyŠkoda.
- **Immatriculation** (info/string) : plaque d'immatriculation.
- **Motorisation** (info/string) : `ELECTRIC`, `GASOLINE`, `DIESEL`, `HYBRID`, `CNG` ou `LPG`.
- **Image** (info/string) : adresse de l'image du véhicule fournie par Škoda.
- **Kilométrage** (info/numeric, km, historisée) : kilométrage au compteur.
- **Dernière remontée du véhicule** (info/string) : date du relevé le plus récent envoyé par la voiture, toutes données confondues.

### Batterie et charge

- **Batterie** (info/numeric, %, historisée) : niveau de la batterie.
- **Autonomie électrique** (info/numeric, km, historisée) : autonomie restante sur la batterie.
- **En charge** (info/binary, historisée) : 1 quand la voiture charge.
- **État de la charge** (info/string) : tel que Škoda le transmet : `CONNECT_CABLE` (câble débranché), `READY_FOR_CHARGING` (prêt à charger), `CHARGING` (en charge), `CONSERVING` (maintien de la charge), `DISCHARGING` (décharge), `CHARGING_INTERRUPTED` (charge interrompue), `CHARGING_ERROR` (erreur de charge : câble branché, la voiture signale une erreur, par exemple une phase de la borne coupée ; depuis la version 0.92).
- **Cause de l'erreur de charge** (info/string) : avec l'état `CHARGING_ERROR` seulement, la cause telle que Škoda la transmet, par exemple `NO_GRID_VOLTAGE` (pas de tension sur la borne), `ERROR_LOCK` (défaut de verrouillage du câble) ou `ERROR_CHARGING_SYSTEM` (défaut du système de charge) ; vide le reste du temps. La tuile l'affiche entre parenthèses après « Erreur de charge » (depuis la version 0.92).
- **Puissance de charge** (info/numeric, kW, historisée) : puissance de la charge en cours.
- **Vitesse de charge** (info/numeric, km/h) : autonomie gagnée par heure de charge.
- **Temps de charge restant** (info/numeric, min) : minutes avant la fin de la charge.
- **Fin de charge prévue** (info/string) : date prévue de la fin de la charge.
- **Type de charge** (info/string) : type de la charge en cours, tel que Škoda le transmet.
- **Câble branché** (info/binary, historisée) : 1 quand le câble est branché.
- **Câble verrouillé** (info/binary) : 1 quand le câble est verrouillé sur la voiture.
- **Limite de charge** (info/numeric, %) : niveau auquel la charge s'arrête.
- **Mode de charge** (info/string) : tel que Škoda le transmet, par exemple `MANUAL`.
- **Soin de la batterie** (info/binary) : 1 quand le mode de préservation de la batterie est activé.
- **Courant de charge** (info/string) : réglage du courant de charge, tel que Škoda le transmet.
- **Courant de charge maximal** (info/numeric, A) : courant maximal en ampères.
- **Régler le courant de charge** (action/select) : selon le véhicule, « Réduit » ou « Maximum » (`REDUCED`, `MAXIMUM`), ou une limite de 5, 10, 13 ou 32 A ; c'est Škoda qui dit lequel des deux réglages le véhicule accepte. La commande apparaît à la première lecture où le véhicule l'annonce avec ce réglage (depuis la version 0.92). Elle coûte deux requêtes, comme les autres commandes.
- **Démarrer la charge** (action/other) : démarre la charge.
- **Arrêter la charge** (action/other) : arrête la charge.
- **Régler la limite de charge** (action/slider) : de 50 à 100 %, par pas de 10.
- **Choisir le mode de charge** (action/select) : parmi les modes que le véhicule propose, sous les mots de l'application MyŠkoda quand ils sont connus : « Recharge immédiate » (`MANUAL`) et « Heures préférées » (`PREFERRED_CHARGING_TIMES`), sur un Elroq. Si le véhicule propose au moins deux modes, la tuile affiche le mode actuel dans son bloc Charge, avec une liste pour le changer (depuis la version 0.87) ; décocher « Afficher » sur cette commande retire la liste de la tuile.

### Points de recharge

Les quatre commandes « Point de recharge… » existent si des points de recharge sont définis dans l'application MyŠkoda. Sur un véhicule ajouté avant la version 0.82, elles portent leur ancien nom (« Profil de charge… »).

- **Dans un lieu enregistré** (info/binary) : 1 quand la voiture est garée dans un lieu enregistré dans l'application.
- **Point de recharge actuel** (info/string) : nom du point de recharge où la voiture est garée ; vide ailleurs.
- **Point de recharge : limite** (info/numeric, %) : limite de charge de ce point.
- **Point de recharge : charge minimale** (info/numeric, %) : niveau en dessous duquel la voiture charge tout de suite.
- **Point de recharge : prochaine charge** (info/string) : heure de la prochaine charge, quand Škoda la donne.

### Heures de charge préférées (expérimental)

**Fonction expérimentale, jamais essayée sur un véhicule** (voir la rubrique « Fonctions expérimentales », plus bas). Ces commandes n'existent que si la case « Activer les fonctions expérimentales » est cochée dans la configuration du plugin et que le véhicule permet de modifier ses points de recharge ; elles sont créées à la lecture suivante. Trois commandes par point de recharge, masquées sur la tuile (elles servent dans les scénarios). Leur nom commence par celui du point de recharge au moment de leur création, ici « Maison » ; renommer le point dans l'application ne renomme pas les commandes, et Jeedom retire les apostrophes des noms.

- **Maison - activer une plage** (action/select) : active la plage choisie, de « Plage 1 » à « Plage 4 », des heures de charge préférées de ce point.
- **Maison - désactiver une plage** (action/select) : désactive la plage choisie.
- **Maison - heures de la plage** (action/message) : change les heures d'une plage sans changer son état. Numéro de la plage dans le titre (1 à 4), heures dans le message sous la forme 22:00-06:00 ; 22h00-6h00, 22-6 et le format hhmm des heures de Jeedom (2200-0600, ou 700-1500 pour 7 h 00 à 15 h 00) sont aussi acceptés. Une plage peut passer minuit. Dans un scénario, le message peut reprendre deux commandes qui donnent des heures : `#[Maison][Soleil][Début]#-#[Maison][Soleil][Fin]#` (Jeedom remplace chaque `#…#` par sa valeur avant d'envoyer la commande).

**Les plages ne servent que si le mode de charge « Heures préférées » est choisi** : dans l'application (« Par heure », « Heures préférées » ; « Par type » donne « Recharge immédiate »), ou par la commande « Choisir le mode de charge ». Sinon, la voiture ne tient pas compte de leur programmation (constaté sur l'Elroq d'un testeur).

Les plages sont numérotées dans l'ordre où Škoda les donne, qui est celui de l'application (vérifié sur un Elroq) ; quand la case est cochée, la tuile les affiche numérotées (« Voir tous les points »). Le plugin relit le point de recharge juste avant de l'envoyer et ne change que la plage visée : limite, charge minimale, heures de départ et autres plages sont renvoyées telles quelles. Chaque modification coûte trois requêtes (relecture, envoi, relecture une minute après) ; une plage déjà réglée ainsi n'en coûte qu'une, rien n'est envoyé. **Škoda refuse une modification d'un point de recharge qui suit de trop près la précédente** (constaté chez un testeur) : une modification qui arrive moins de 90 secondes après un envoi vers le même point est mise en attente, puis envoyée par le plugin environ deux minutes plus tard, regroupée avec celles qui la suivent. Un scénario peut donc enchaîner plusieurs commandes sans pause ; la commande rend la main tout de suite, et un échec à l'envoi différé est signalé dans le centre de messages de Jeedom. Un numéro de plage qui n'existe pas ou des heures mal écrites sont refusés avant tout envoi, avec un message.

### Climatisation, chauffage et ventilation

- **Climatisation active** (info/binary, historisée) : 1 quand la climatisation chauffe, refroidit ou ventile.
- **État de la climatisation** (info/string) : tel que Škoda le transmet : `OFF`, `COOLING`, `HEATING`, `HEATING_AUXILIARY`, `VENTILATION`, `COMPLETED`.
- **Température de consigne** (info/numeric, °C) : température demandée.
- **Température atteinte prévue** (info/string) : date à laquelle la consigne devrait être atteinte.
- **Climatisation sans branchement autorisée** (info/binary) : réglage de la voiture, quand elle le communique (voir plus bas).
- **Dégivrage avant**, **Dégivrage arrière** (info/binary) : 1 quand le dégivrage est en marche.
- **Démarrer la climatisation** (action/other) : démarre la climatisation à la consigne en cours.
- **Démarrer la climatisation à** (action/slider) : la démarre à la température choisie, de 16 à 30 °C par pas de 0,5.
- **Régler la consigne de climatisation** (action/slider) : change la consigne, de 16 à 30 °C par pas de 0,5.
- **Arrêter la climatisation** (action/other) : arrête la climatisation.
- **État du chauffage auxiliaire** (info/string) : tel que Škoda le transmet.
- **Chauffage auxiliaire actif** (info/binary) : 1 quand le chauffage auxiliaire fonctionne.
- **Démarrer le chauffage auxiliaire**, **Arrêter le chauffage auxiliaire** (action/other) : le démarrage demande le code S-PIN (voir plus bas).
- **État de la ventilation** (info/string) : tel que Škoda le transmet.
- **Démarrer la ventilation**, **Arrêter la ventilation** (action/other).

### Verrouillage et ouvrants

- **Verrouillé** (info/binary, historisée) : 1 quand la voiture est verrouillée.
- **Portes fermées**, **Vitres fermées**, **Coffre fermé**, **Capot fermé**, **Toit ouvrant fermé** (info/binary) : 1 quand tout est fermé.
- **Feux allumés** (info/binary) : 1 quand des feux sont allumés.
- **Relevé du verrouillage et des ouvrants** (info/string) : date du dernier état envoyé par la voiture.

### Position

- **En déplacement** (info/binary, historisée) : 1 quand la voiture roule, 0 quand elle est garée.
- **Latitude**, **Longitude** (info/numeric, historisées) : position de stationnement.
- **Position** (info/string) : latitude et longitude séparées par une virgule.
- **Adresse de stationnement** (info/string) : adresse donnée par Škoda.
- **Lieu** (info/string) : nom du lieu si vous lui en avez donné un dans l'onglet « Lieux », sinon son adresse.

### Carburant

- **Carburant** (info/numeric, %, historisée) : niveau du réservoir.
- **Autonomie carburant** (info/numeric, km, historisée) : autonomie restante sur le carburant.
- **Autonomie totale** (info/numeric, km, historisée) : autonomie totale, carburant et batterie pour un hybride.
- **Autonomie AdBlue** (info/numeric, km) : autonomie restante en AdBlue.

### Entretien

Ces commandes existent quand vous avez saisi les échéances sur la page du véhicule (voir « Entretien »).

- **Révision : kilomètres restants**, **Révision : jours restants** (info/numeric).
- **Vidange : kilomètres restants**, **Vidange : jours restants** (info/numeric).
- **Contrôle technique : jours restants** (info/numeric).
- **Entretien à prévoir** (info/string) : vide tant qu'aucune échéance n'approche ; sinon le nom de chaque entretien à prévoir, suivi de ce qu'il reste.

### Suivi du plugin

- **Rafraîchir** (action/other) : relit le véhicule tout de suite (une requête).
- **Requêtes restantes** (info/numeric) : requêtes encore permises par Škoda pour l'heure en cours.
- **Expiration de la clé** (info/string) : date de fin de validité de la clé API.
- **Services désactivés** (info/string) : vide en temps normal ; sinon la liste des données que Škoda déclare désactivées sur le véhicule.
- **Données Škoda indisponibles depuis** (info/string) : vide en temps normal ; sinon la date depuis laquelle Škoda ne répond plus.

### Utiliser les commandes

Une commande est transmise au véhicule ; son effet se lit à la relecture suivante, une minute plus tard. Ce délai se règle dans la configuration du plugin (« Réglages avancés », puis « Relecture après une commande », de 20 secondes à 2 minutes) : plus court, l'état suit plus vite dans un scénario ; trop court, la voiture n'a pas encore répondu et l'état ne changera qu'à la lecture d'après.

**Chauffer la voiture avant de partir.** Sur un véhicule électrique, c'est la commande « Démarrer la climatisation » (ou « Démarrer la climatisation à », avec une température) : elle chauffe ou rafraîchit l'habitacle selon la consigne, et ne demande aucun code. Elle s'utilise dans un scénario, par exemple le matin si la température extérieure est basse. 

**Préchauffage voiture non branchée : c'est vous qui décidez.** Par défaut, le plugin ne demande rien de particulier : si la voiture n'est pas branchée, c'est son propre réglage (dans la voiture ou dans l'application MyŠkoda) qui décide si elle chauffe sur sa batterie ou si elle refuse. Quand le véhicule communique ce réglage, la commande info « Climatisation sans branchement autorisée » le montre ; tous ne le font pas (un Elroq, par exemple, ne le transmet pas). Pour que le plugin demande lui-même le chauffage sur batterie, cochez sur la page de l'équipement la case « Autoriser la climatisation sur la batterie, voiture non branchée ». Elle est décochée par défaut, pour qu'un scénario ne consomme jamais votre autonomie sans que vous l'ayez voulu : chauffer sur la batterie réduit l'autonomie disponible au départ.

**Chauffage auxiliaire et code S-PIN.** Certains véhicules thermiques et hybrides ont un chauffage auxiliaire (chauffage stationnaire). Škoda exige le code S-PIN pour le démarrer. Ce code est propre à chaque véhicule et à son utilisateur principal : saisissez-le sur la page de l'équipement du véhicule, champ « Code S-PIN de ce véhicule ». Il est enregistré chiffré dans Jeedom et n'est jamais écrit dans les logs. Les commandes « Démarrer le chauffage auxiliaire » et « Arrêter le chauffage auxiliaire » n'apparaissent que si le véhicule en est équipé ; la durée de chauffe est celle réglée sur le véhicule. C'est la seule commande qui demande ce code. Depuis la version 0.92, le plugin n'envoie le mode de départ (chauffage) que si le véhicule déclare l'accepter : Škoda refuse désormais la demande d'un véhicule qui ne le déclare pas.

## Tuile

La tuile montre l'image du véhicule fournie par Škoda, les états (verrouillage, portes, vitres, câble), la batterie et l'autonomie, la charge et la climatisation avec leurs boutons, l'adresse de stationnement.

![Tuile d'un véhicule électrique : batterie, charge, climatisation](images/ecran-tuile-electrique.png)

![Tuile d'un Elroq pendant une recharge, sur téléphone : puissance, gain, temps restant, fin prévue (capture d'un testeur)](images/ecran-tuile-en-charge.png)

![Tuile d'un véhicule thermique : carburant, entretien](images/ecran-tuile-thermique.png)

Sur ces captures, les adresses, la plaque et les lieux sont des exemples.

- Chaque élément suit la case « Afficher » de sa commande : la décocher le retire de la tuile.
- Un thermique affiche une jauge de carburant à la place de la batterie.
- L'heure de l'état du verrouillage et des ouvrants est toujours indiquée sous les icônes ; si cet état a plus de 24 heures de retard sur le reste, les icônes sont estompées.
- Les détails de la charge (puissance, gain, temps restant, fin prévue) n'apparaissent que pendant une charge.
- La limite de charge se règle directement dans la liste de la tuile.
- Points de recharge (électriques et hybrides rechargeables) : si vous avez défini des points de recharge dans l'application MyŠkoda (un réglage de recharge par emplacement enregistré ; l'API de Škoda les nomme « profils de charge »), la tuile indique, dans un bloc « Points de recharge », le « Point actuel », celui où la voiture est garée, et, quand Škoda la donne, sa prochaine charge. Le bandeau « Voir tous les points », à déplier d'un clic, liste chaque point de recharge : limite de charge, charge minimale (en dessous, la voiture charge tout de suite), heures de charge préférées et heures de départ actives. C'est une lecture : les points de recharge se modifient dans l'application MyŠkoda. Pour les retirer de la tuile, décochez « Afficher » sur la commande « Point de recharge actuel ». Quatre commandes d'information servent aux scénarios : « Point de recharge actuel » (vide quand la voiture n'est dans aucun lieu enregistré), « Point de recharge : limite », « Point de recharge : charge minimale » et « Point de recharge : prochaine charge ». Sur un véhicule ajouté avant la version 0.82, ces quatre commandes gardent leur ancien nom (« Profil de charge du lieu », « Profil de charge : … ») : le plugin ne renomme pas une commande existante, vous pouvez le faire vous-même sans rien casser.
- La consigne de climatisation se règle de la même façon, dans la liste « Consigne ». Škoda ne permet pas de changer la température seule : elle n'est transmise qu'au démarrage. La valeur choisie est donc gardée par le plugin et envoyée quand vous appuyez sur « Démarrer » ; si la climatisation tourne déjà, elle est relancée à la nouvelle température. Tant que vous n'avez rien choisi, la liste montre la consigne de la voiture. Une fois choisie, la consigne (de 16 à 30 °C, par demi-degré) est envoyée à chaque démarrage de la climatisation, y compris depuis un scénario. Dans un scénario, la commande « Régler la consigne de climatisation » fait la même chose, et « Démarrer la climatisation à » démarre directement à une température donnée.
- Puissance de charge : la tuile affiche la valeur transmise par la voiture, au dixième de kW ; l'application MyŠkoda l'arrondit au kW entier, d'où un léger écart possible.
- Tuile personnalisée : sur la page de l'équipement, « Personnalisation de la tuile de l'équipement » propose « Standard (par défaut) » ou « Personnalisée ». La tuile personnalisée a une largeur fixe (330 pixels, hauteur selon le contenu, 500 au moins) et un fond de couleur, elle est pensée pour un design et remplace le cadre et le bandeau de titre de Jeedom. Elle porte tout ce que porte la tuile standard, présenté autrement : l'état du véhicule dans une pastille, la batterie ou le carburant en grands chiffres avec un repère à la limite de charge, un grand bouton rond pour la charge, la climatisation et le chauffage auxiliaire (démarrer ou arrêter selon l'état, la commande inverse restant à côté en petit), les points de recharge, l'entretien, le lieu et le quota. Sur la tuile personnalisée, toute commande envoyée à la voiture demande une confirmation : charge, climatisation, chauffage auxiliaire, limite de charge. « Couleur de fond de la tuile personnalisée », sur la même page, choisit la couleur : le fond en est un dégradé, et les textes passent au sombre sur une couleur claire. Si vous avez choisi une couleur claire, la tuile prend la version sombre de cette couleur quand Jeedom passe à son thème sombre (le soir, si l'option est activée dans les réglages de Jeedom) ; une tuile sombre reste la même le jour et le soir. Comme sur la tuile standard, décocher « Afficher » sur une commande la retire de la tuile personnalisée. Jusqu'à la version 0.82, ce réglage s'appelait « Présentation de la tuile » et son choix « Carte ».
- Tuile différente selon l'endroit (depuis la version 0.86) : sous ce réglage, trois réglages facultatifs, « Sur le dashboard et les designs », « Sur le mobile » et « Dans le journal de bord », proposent « Comme ci-dessus (par défaut) », « Standard » ou « Personnalisée ». Laissés à leur valeur par défaut, rien ne change : le réglage général vaut partout. On peut ainsi garder la tuile standard sur le dashboard et le téléphone, et la tuile personnalisée dans le journal de bord.

![Tuile personnalisée d'un véhicule électrique (valeurs d'exemple)](images/ecran-presentation-carte.png)

- Pour revenir à l'affichage standard de Jeedom : configuration avancée de l'équipement, onglet Informations, option « Template de widget ».

## Journal de bord (panneau)

**Le journal démarre vide à l'installation du plugin et se construit au fil des trajets : Škoda ne fournit aucun historique.**

Activez « Afficher le panneau desktop » dans la configuration du plugin : une entrée MySkoda apparaît dans le menu Accueil. « Afficher le panneau mobile » fait de même dans l'application mobile et la version mobile de Jeedom. Le journal est le même sur les deux. La version mobile de Jeedom n'a pas de page de réglage : l'ajout d'un véhicule et la configuration du plugin se font dans la version ordinateur, vers laquelle deux boutons, « Véhicules » et « Configuration », renvoient en bas du journal mobile, pour les administrateurs.

En haut du journal, un bouton par véhicule donne son nom, son état (garée, en charge, en déplacement) et le niveau de sa batterie ou de son carburant, relus chaque minute dans Jeedom sans rien demander à Škoda ; avec plusieurs véhicules, il choisit celui que l'on regarde : tous les onglets portent sur ce véhicule. Le journal s'adapte à son énergie : batterie, kWh et recharges pour un électrique ; carburant, litres et pleins pour un thermique. Pour un hybride rechargeable, deux boutons, « Vue électrique » et « Vue carburant », choisissent l'énergie regardée.

- **Véhicule** : la tuile de la voiture choisie, avec ses boutons, comme sur le dashboard.
- En haut à droite, pour les administrateurs : raccourcis vers les équipements et vers la configuration du plugin.
- **Journée** : état actuel du véhicule (stationné, en déplacement ou en charge, depuis quand et où), résumé du jour (temps à l'arrêt ; trajets : durée, distance, vitesse moyenne, consommation ; recharges : durée, autonomie et énergie gagnées, coût), courbe de la batterie et frise de 0 h à 24 h, puis une carte par trajet et par recharge avec les lieux. Les flèches passent d'un jour à l'autre.
- **Carte** : lieux de stationnement connus, position actuelle, trajets et recharges du jour choisi. La carte est cadrée sur les trajets et les recharges de ce jour (depuis la version 0.91) ; les autres lieux restent dessinés, et il suffit de dézoomer pour les voir. Un jour sans trajet ni recharge localisés montre tous les lieux. Si la voiture n'a pas roulé aujourd'hui, la carte s'ouvre sur le dernier jour où elle a roulé. Les lieux se gèrent dans l'onglet « Lieux ». Le fond de carte vient d'OpenStreetMap : pour l'afficher, votre navigateur interroge les serveurs d'OpenStreetMap, qui voient donc la zone regardée, votre adresse IP et l'adresse de la page de votre Jeedom, comme tout site dont on charge une image. Aucune donnée du véhicule ne leur est envoyée par le plugin. De même, la photo du véhicule affichée sur la tuile est chargée par votre navigateur depuis le serveur d'images de Škoda, qui voit votre adresse IP.
- **Trajets** : tableau sur une période, avec lieux de départ et d'arrivée.
- **Recharges** (électrique) : tableau sur une période, avec totaux par mois, puissance moyenne, prix et coût.
- **Pleins** (thermique) : un plein est reconnu quand le niveau de carburant remonte d'au moins 5 points entre deux lectures ; tableau avec lieu, quantité, prix et coût.
- **Statistiques** : sur une période (7 jours, 30 jours, 12 mois, « Cette année » ou dates libres), les chiffres clés (distance, trajets, vitesse et consommation moyennes, énergie consommée et rechargée, coûts), cinq histogrammes par jour ou par mois (distance, consommation, énergie rechargée, temps de conduite, vitesse moyenne) et un tableau par mois.

![Onglet Journée : résumé du jour, courbe du niveau, frise et fiches des trajets](images/ecran-journee.png)

![Onglet Carte : lieux, trajets du jour et aller-retour](images/ecran-carte.png)

![Onglet Trajets : tableau sur une période](images/ecran-trajets.png)

![Onglet Recharges : tableau avec totaux, prix et coût](images/ecran-recharges.png)

![Onglet Statistiques : chiffres clés, histogrammes et tableau par mois](images/ecran-statistiques.png)

Les onglets Trajets, Recharges et Statistiques ont un bouton **Exporter (Excel)** : il produit un fichier CSV que Excel et LibreOffice ouvrent directement, avec une ligne par trajet, par recharge ou par mois.

Trajets et recharges sont reconstitués à partir de l'historique Jeedom des commandes « En déplacement » et « En charge ». La voiture envoie ses données à Škoda au départ et à l'arrivée ; le plugin date chaque valeur de l'heure de cet envoi, si bien que les heures des trajets sont exactes quel que soit le rythme de lecture. Un trajet fait en entier entre deux lectures est reconnu à l'avancée du compteur : sa distance est juste, sa durée est indiquée comme inconnue.

**Arrêts courts.** Škoda ne donne que le dernier état connu du véhicule, sans historique. Un arrêt de quelques minutes (déposer quelqu'un, retirer un colis) qui commence et se termine entre deux lectures du plugin n'est donc pas vu : plusieurs petits trajets enchaînés apparaissent comme un seul, dont la distance et les heures de départ et d'arrivée restent justes. En déplacement, le plugin lit toutes les 5 minutes par défaut, et garde ce rythme 10 minutes après l'arrêt et après le début ou la fin d'une recharge ; ce rythme se règle dans la configuration du plugin, dans la limite du quota horaire imposé par Škoda. **Ne décochez pas la case « Historiser » des commandes du plugin, et ne modifiez pas leur mode d'historisation** : le journal de bord est entièrement tiré de l'historique Jeedom. Sans lui, il reste vide, et ce qui n'a pas été historisé ne peut pas être reconstitué après coup. Les commandes nécessaires sont : En déplacement, Kilométrage, Latitude, Longitude, Batterie et Autonomie électrique (ou Carburant et Autonomie carburant), En charge et Puissance de charge, ainsi que Câble branché si l'option « Recharge pilotée » est cochée. Si l'une d'elles n'est plus historisée, le journal l'indique en haut de page. Le volume est faible : une valeur n'est enregistrée que lorsque la voiture envoie un nouveau relevé.

Les lieux sont les adresses de stationnement données par Škoda, que le plugin mémorise au fil des arrêts. Škoda ne donne aucune position pendant qu'un véhicule roule : sur la carte, un trajet est un trait droit entre son départ et son arrivée, pas son parcours. Pour la même raison, un aller-retour sans arrêt (la voiture revient se garer là d'où elle est partie) n'a pas de trait : il est signalé par un cercle bleu en pointillés autour du lieu, et sa distance est celle du compteur.

Deux stationnements à moins de 60 mètres l'un de l'autre sont le même lieu. La position transmise par la voiture n'est pas toujours exacte : il arrive qu'elle s'écarte de plus de cent mètres alors que la voiture est garée au même endroit, ce qui crée un second lieu.

**Onglet « Lieux » : vos lieux favoris.** Cet onglet du journal de bord rassemble tout ce qui concerne les lieux : leur carte, l'ajout d'un favori et la liste des lieux connus. Un favori (Maison, Travail, École…) rattache à lui tout stationnement fait dans son rayon, et son adresse ne change plus. Les comptes Jeedom « Administrateur » et « Utilisateur » peuvent modifier les lieux ; un compte « Utilisateur limité » le peut s'il a le droit d'action sur le véhicule (celui qui lui permet de lancer la charge ou la climatisation), sinon il voit la liste sans pouvoir la changer.

![Onglet Lieux : carte des favoris avec leur rayon, ajout d'un favori et liste des lieux](images/ecran-lieux.png)

Pour ajouter un favori, donnez-lui un nom, puis placez son point de l'une de ces façons : écrivez son adresse et cliquez sur « Chercher l'adresse », ou cliquez directement sur la carte à l'endroit voulu (un nouveau clic corrige le point), et terminez par « Enregistrer ce favori ». L'adresse que vous écrivez est celle qui sera affichée : c'est le moyen d'avoir la bonne adresse quand celle que Škoda donne pour votre domicile est fausse. La recherche d'adresse est faite par votre Jeedom auprès du service d'OpenStreetMap, uniquement quand vous cliquez sur le bouton ; le clic sur la carte n'envoie rien.

Pour revoir un lieu déjà enregistré, cliquez sur son point sur la carte ou sur le bouton en forme de cible de sa ligne, après l'adresse : la carte s'en approche et montre son emplacement en rouge. Un clic sur la carte le déplace ; « Valider ce point et vérifier son adresse » valide, « Annuler » laisse le lieu tel quel. À la validation, que le point ait bougé ou non, votre Jeedom demande au service d'OpenStreetMap l'adresse de ce point et vous la propose si elle diffère de l'adresse affichée : vous enregistrez avec cette adresse, ou vous gardez l'adresse actuelle. C'est le moyen de corriger un lieu bien placé dont l'adresse est fausse. Si l'adresse n'est pas trouvée, seule la position est enregistrée.

Un clic sur le point d'un lieu sélectionne aussi sa ligne dans la liste sous la carte : elle est encadrée, ses réglages sont ouverts, et la liste des lieux plus anciens se déplie s'il en fait partie. Le bouton « Nom, prix du kWh et réglages de ce lieu » (ou « du litre ») y mène directement, le curseur dans la case du prix (depuis la version 0.91).

Un lieu ordinaire qui se trouve dans le rayon d'un favori ne sert plus : les stationnements faits à cet endroit sont rattachés au favori. Si vous ne lui avez donné ni nom, ni prix, ni adresse, il est retiré de la liste. Sinon il est gardé avec la mention « couvert par le favori », et c'est à vous de le supprimer ou de réduire le rayon du favori.

La liste est en deux parties. « Mes favoris » vient en premier : vous les rangez dans l'ordre que vous voulez en les glissant par la poignée à traits horizontaux, au début de la ligne, ou avec les flèches placées dans les réglages de la ligne, et chaque favori a sa couleur, choisie dans une liste et reprise sur les cartes du journal (Maison en vert, École en rouge…). « Autres lieux où la voiture s'est arrêtée » vient ensuite, les plus récents en tête ; au-delà de six, les plus anciens sont repliés derrière un bouton.

Chaque ligne montre l'essentiel : la couleur, l'étoile, le nom, l'adresse et la cible qui ouvre le lieu sur la carte. Les réglages plus rares suivent : le prix du kWh ou du litre à cet endroit, le rayon et la couleur d'un favori, la suppression. Sur un écran d'ordinateur ils sont toujours visibles, à la suite sur la ligne ; sur un téléphone, ils se déplient par la flèche en bout de ligne.

Un lieu déjà connu devient favori en lui donnant un nom et en cliquant sur son étoile, qui passe au jaune ; un second clic le retire des favoris. Son adresse se corrige dans la liste ; une adresse corrigée n'est plus remplacée par celle de Škoda. Le rayon général des favoris se règle dans la configuration du plugin (200 mètres par défaut) ; chaque favori peut avoir le sien (de 10 à 5 000 mètres), plus large à la campagne ou pour un parking souterrain où la position est imprécise, plus serré en ville. Si Jeedom connaît les coordonnées de votre domicile (configuration générale de Jeedom), un bouton propose de créer le favori « Maison » à cet endroit, sans rien saisir.

La case « Nom » propose la liste des noms déjà donnés : pour donner à un autre lieu le nom d'un lieu existant, choisissez-le dans cette liste plutôt que de le retaper. Deux lieux portant le même nom s'affichent sous ce nom et comptent pour un même lieu dans les trajets ; chacun garde son propre prix, et seul celui marqué d'une étoile a un rayon. Le bouton « Supprimer ce lieu » (corbeille), dans les réglages de la ligne, retire un lieu créé par erreur ; les trajets déjà enregistrés ne sont pas modifiés. Le plugin garde 300 lieux par véhicule ; supprimer un équipement efface ses lieux.

Le nom donné à un lieu remplace son adresse dans le journal et sur la tuile. La commande « Lieu » le porte aussi : elle sert de déclencheur ou de condition dans un scénario (par exemple « Lieu » égal à « Maison »).

**Recharge pilotée par un scénario (surplus solaire, batterie domestique, heures creuses).** Par défaut, le journal compte une recharge à chaque fois que la voiture se met à charger. Si un scénario démarre et arrête la charge au fil de la journée, par exemple pour suivre la production de panneaux solaires, cela donne une multitude de petites recharges, dont l'énergie ne peut pas être calculée. Dans ce cas, cochez la case du champ « Recharge pilotée » (« Charge pilotée par un scénario ») sur la page de l'équipement du véhicule concerné : le journal compte alors **une seule recharge par branchement du câble**, toutes reprises comprises. Il affiche la durée de charge réelle, le nombre de reprises et le temps pendant lequel le câble est resté branché ; l'énergie, la puissance moyenne et le coût sont calculés sur l'ensemble. Pour une recharge ordinaire, d'un seul tenant, l'option ne change rien. Elle s'applique aussi aux recharges déjà enregistrées, à condition que la commande « Câble branché » ait été historisée ces jours-là : une recharge faite sans cet historique reste comptée reprise par reprise. Elle se décoche sans rien perdre. Pour ces scénarios, voyez aussi le réglage « Relecture après une commande » de la configuration du plugin.

**Consommation.** Škoda ne donne le niveau de batterie ou de carburant qu'en pourcentage entier. Pour un trajet ou une journée où le niveau a baissé de moins de 5 points, la consommation est précédée de « ≈ » : elle est approximative, au point de batterie près (depuis la version 0.87 ; avant, elle n'était pas affichée). Pour un mois ou une période, elle n'est donnée qu'à partir de 5 points en tout : le calcul porte sur le total (ce qui a été consommé, divisé par la distance), ce qui le rend fiable. Dans l'onglet Recharges ou Pleins, chaque ligne donne aussi la distance parcourue et la consommation depuis la recharge ou le plein précédent : c'est le chiffre le plus juste.

Des valeurs que Škoda ne fournit pas sont à saisir pour obtenir tous les chiffres : sur l'équipement, la **capacité utile de la batterie** (pour les kWh) ou la **contenance du réservoir** (pour les litres) ; et le **prix du kWh** ou **du litre de carburant** (pour les coûts). Le prix se saisit à deux endroits : un prix général dans la configuration du plugin, et, dans l'onglet « Lieux », un prix propre à un lieu (votre domicile, une borne publique), au réglage « Prix du kWh ici » ou « Prix du litre ici » de sa ligne. Pour une recharge faite sur une borne publique, le plus simple est de partir de l'onglet Recharges (ou Pleins) : un clic sur le lieu de la recharge ouvre l'onglet « Lieux » sur ce lieu, le curseur dans la case du prix (depuis la version 0.91). Le prix appartient au lieu : il vaut pour toutes les recharges faites à cet endroit. Pour le carburant, un prix du litre peut aussi être saisi sur l'équipement d'un véhicule : il remplace alors le prix général pour ce véhicule. Une recharge est comptée au prix du lieu où elle a été faite, à défaut au prix général ; un prix de 0 sur un lieu en fait un lieu où la recharge est gratuite (chez un client ou un proche qui l'offre), alors qu'une case vide laisse le prix général ; le coût d'un trajet est estimé au prix général.

**Heures creuses** (depuis la version 0.87). Dans la configuration du plugin, « Heures creuses : commande » désigne une commande info de Jeedom qui vaut 1 pendant les heures creuses (celle de votre compteur, d'un abonnement ou d'un agenda), et « Prix du kWh en heures creuses » leur prix. Pour une recharge faite chez vous, c'est-à-dire à la position réglée dans Jeedom (Réglages → Système → Configuration), la part de la recharge faite en heures creuses est comptée à ce prix, le reste au prix des heures pleines : le prix de votre lieu s'il en a un, sinon le prix général. L'onglet Recharges indique alors cette part (« 62 % HC ») à côté du prix moyen de la recharge. La commande doit être historisée : c'est son historique qui dit, pour chaque moment de la recharge, si l'on était en heures creuses. Les recharges faites ailleurs et le coût des trajets ne changent pas.

## Entretien

Škoda ne transmet aux plugins ni les échéances de révision et de vidange, ni le rapport d'état du véhicule. Le plugin propose donc un suivi à saisir à la main, dans la page de l'équipement : révision, vidange et contrôle technique.

Pour la révision et la vidange, indiquez l'échéance (kilométrage au compteur et date) ; pour le contrôle technique, la date seule. Vous pouvez aussi recopier ce qu'affiche l'application MyŠkoda (Inspecter, Service) sous la forme « dans tant de km » et « dans tant de jours » : le plugin convertit à l'enregistrement. Il décompte ensuite les kilomètres et les jours restants (commandes « Révision : kilomètres restants », etc., utilisables dans les scénarios), les affiche sur la tuile, et prévient dans le centre de messages quand une échéance passe sous le seuil d'alerte (1 000 km ou 30 jours par défaut, réglables). Après un entretien, saisissez la nouvelle échéance.

## Données désactivées sur le véhicule

Škoda peut répondre qu'une partie des données (verrouillage et ouvrants, carburant, kilométrage, position…) existe sur le véhicule mais est désactivée. Le plugin l'affiche sur la tuile, dans la commande « Services désactivés » et dans le centre de messages. Cela ne se règle pas dans Jeedom : il faut vérifier dans l'application MyŠkoda que les services en ligne du véhicule sont actifs (licence en cours de validité), que le consentement au partage des données est donné, et que le véhicule n'est pas en mode privé.

## Fonctions expérimentales

Certaines fonctions sont écrites d'après la documentation de Škoda mais n'ont encore jamais été essayées sur un véhicule. Elles sont réservées à ceux qui cochent « Activer les fonctions expérimentales » dans la configuration du plugin (case décochée par défaut) ; décochée ensuite, leurs commandes restent en place mais sont refusées, pour ne pas casser un scénario. Le rapport de diagnostic indique si la case est cochée.

- Heures de charge préférées des points de recharge (version 0.85) : voir « Commandes », rubrique « Heures de charge préférées (expérimental) ».

Les essais à faire et ce qu'il faut renvoyer sont décrits sur la page [Fonctions expérimentales : essais à faire](experimental.md). Une fonction cesse d'être expérimentale quand des essais réels l'ont confirmée ; ses commandes gardent alors leur nom.

## Signaler un problème

Joignez d'abord le **rapport de diagnostic** : dans la configuration du plugin, rubrique « Diagnostic et support », le bouton « Générer un rapport de diagnostic » affiche un texte que vous copiez ou téléchargez avec les deux boutons placés dessous. Il donne la version du plugin, de Jeedom, de PHP et de Debian, les réglages, et pour chaque véhicule son modèle, ses options, ses commandes, l'heure des dernières lectures, le quota restant, les valeurs principales, le nombre de trajets et de recharges des sept derniers jours, puis les messages et les dernières lignes d'erreur du plugin. Il ne contient ni clé, ni code S-PIN, ni numéro de série, ni plaque, ni nom d'équipement, ni lieu, ni adresse, ni position : les véhicules y sont numérotés, et il peut être transmis tel quel.

Si on vous le demande ensuite, joignez aussi le log `myskoda` au niveau Debug (configuration du plugin, cadre « Logs et surveillance », puis menu Analyse → Logs). Ce log contient les réponses de Škoda, dont le plugin retire le numéro de série, la plaque, l'adresse et les coordonnées de stationnement avant de les écrire. La clé API et le code S-PIN n'y figurent jamais. Le nom que vous avez donné à l'équipement, lui, y apparaît.

## Données momentanément indisponibles chez Škoda

Il arrive que Škoda réponde sans aucune donnée du véhicule, chaque rubrique étant « indisponible » : cela s'observe notamment pendant qu'un véhicule roule. Le plugin garde alors les dernières valeurs reçues et l'indique sur la tuile et en haut du journal de bord, avec l'heure depuis laquelle cela dure (commande « Données Škoda indisponibles depuis »). Rien n'est à faire : un trajet ou une recharge en cours se termine à la bonne heure dès que Škoda répond de nouveau, parce que la voiture date elle-même ses relevés.

## Limites

- Škoda limite le nombre de requêtes par heure et par véhicule, lectures et commandes comprises. Sa documentation annonce 20 requêtes, « valeur non définitive » ; le 06/12/2026, ses réponses en annonçaient 50. Le plugin suit le chiffre que Škoda annonce dans chaque réponse, et la commande « Requêtes restantes » le montre. Le plugin lit toutes les 10 minutes à l'arrêt et pendant une recharge (6 requêtes par heure), et toutes les 5 minutes en déplacement (12 par heure). **Une commande transmise au véhicule coûte deux requêtes** : la commande, puis la relecture qui suit une minute après pour en voir l'effet. La commande « Rafraîchir » en coûte une. Régler la consigne de climatisation n'en coûte aucune tant que la climatisation est arrêtée. Avec 20 requêtes par heure, il reste à l'arrêt ou en charge de quoi envoyer six ou sept commandes par heure ; avec 50, une vingtaine. Au-delà, Škoda refuse jusqu'au renouvellement du quota. Dans un scénario, évitez d'appeler « Rafraîchir » ou une commande en boucle : les valeurs se mettent déjà à jour toutes seules. Le plugin garde toujours les trois dernières requêtes de l'heure pour les commandes : quand il n'en reste que trois, les lectures automatiques s'arrêtent jusqu'au renouvellement du quota, et la tuile ne change plus pendant ce temps ; « Requêtes restantes » et « Expiration de la clé » permettent de suivre le quota et la validité de la clé.
- **Home Assistant et Jeedom sur la même voiture.** Home Assistant a, depuis sa version 2026.11, une intégration officielle Škoda sur la même API publique ; elle lit le véhicule toutes les 5 minutes, soit 12 requêtes par heure. Le quota de Škoda est compté par véhicule et non par clé (documentation de l'API) : même avec deux clés, Home Assistant et Jeedom se le partagent. Avec 50 requêtes par heure, les deux tiennent ensemble (12 pour Home Assistant, 6 à 12 pour le plugin, le reste pour les commandes) ; si Škoda revenait à 20, il ne resterait au plugin qu'environ 8 requêtes par heure, et ses lectures s'arrêteraient souvent pour garder les trois dernières aux commandes. « Requêtes restantes » montre ce qui reste.
- L'API ne réveille pas le véhicule : les valeurs sont celles de sa dernière remontée (commande « Dernière remontée du véhicule »).
- La clé expire. Le plugin ne prévient pas à l'avance : il le signale dans le centre de messages de Jeedom quand Škoda refuse la clé, puis attend une heure avant de réessayer, ou reprend dès qu'une nouvelle clé est enregistrée. La date de fin est dans la commande « Expiration de la clé » (masquée par défaut), qu'un scénario peut surveiller.
- Si Škoda ajoute une commande à son API et qu'un véhicule l'annonce, le plugin le signale une fois dans le centre de messages.
- Non proposés par l'API : verrouillage à distance, klaxon et appel de phares, état porte par porte.
