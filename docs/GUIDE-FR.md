# Guide d'utilisation de VITRINE

Chaque page a un bouton **Aide** (F1). Ce guide suit la vie du magasin, du premier démarrage à la clôture.

## 1. Premier démarrage

L'assistant pose dix questions : langue, magasin, couleur, lieux de stock, vente en ligne, tailles, couleurs, catégories, imprimantes, compte du propriétaire. Tout reste modifiable dans **Paramètres**.

1. Choisissez un mot de passe d'au moins 8 caractères et un code PIN. Le PIN sert à se connecter vite et à autoriser un caissier.
2. **Notez le code de récupération** affiché à la fin et gardez-le loin du PC. Sans lui, une sauvegarde ne s'ouvre pas sur un autre ordinateur.
3. Le tableau de bord propose les **Premiers pas** : un article, des étiquettes, une vente, une promotion, la sauvegarde.

Vous avez 14 jours d'essai avec toutes les fonctions.

### Les employés

**Paramètres > Utilisateurs** : un compte par personne, avec son PIN.

| Rôle | Peut faire |
|---|---|
| Propriétaire | tout |
| Responsable | tout, sauf les comptes, la licence, les droits et la restauration |
| Caissier | vendre, retours, mises de côté, clients, caisse |
| Commandes en ligne | commandes, clients, messages |
| Magasinier | réceptions, transferts, inventaires, étiquettes |

**Paramètres > Droits** permet d'ajuster chaque case. Le bouton cadenas (Ctrl+L) verrouille l'écran quand vous vous éloignez.

## 2. Ajouter des articles

**Produits > Nouvel article**

1. Nom, catégorie, marque, prix d'achat, prix de vente. La référence est proposée.
2. Choisissez la **grille de tailles**, puis les **couleurs**.
3. La **matrice** apparaît : une ligne par couleur, une colonne par taille. Cochez ce qui existe et tapez les quantités de départ.
4. Un code-barres est créé pour chaque case. Si l'article a déjà celui du fabricant, scannez-le dans la case.
5. Ajoutez des photos, une par couleur si vous voulez.

Au clavier : les flèches passent d'une case à l'autre, Entrée va à la suivante.

**Beaucoup d'articles ?** Bouton **Importer Excel** : téléchargez le modèle, remplissez une ligne par taille et couleur, ouvrez le fichier. Les erreurs sont montrées ligne par ligne et rien n'est enregistré tant qu'il en reste.

**Changer beaucoup de prix** : cochez les articles, puis changez les prix en % ou en dinars.

## 3. Imprimer les étiquettes

**Produits > Étiquettes** : choisissez les articles, la quantité (par exemple une par pièce en stock) et le modèle, puis imprimez.

- Après une réception, le bouton **Étiquettes** prépare la bonne quantité.
- Pendant une promotion, l'étiquette peut montrer l'ancien prix barré.
- **Modèles d'étiquettes** : dessinez les vôtres en millimètres. Si l'impression est décalée, corrigez dans **Paramètres > Ce poste et imprimantes**.

## 4. Vendre

1. **Ouvrez la caisse** avec le fond de caisse.
2. Scannez. Sans étiquette : tapez le nom, ou touchez un article favori, puis choisissez taille et couleur.
3. **Payer** (F9). Plusieurs modes de paiement sont possibles sur un ticket ; la monnaie à rendre est affichée. **Espèces exactes** (F12) encaisse en un geste.

| Touche | Action |
|---|---|
| F2 | revenir au champ de scan |
| F3 | choisir le client |
| F4 | remise sur le ticket |
| F5 / F6 | mettre en attente / reprendre |
| F8 | retour ou échange |
| F9 / F12 | payer / espèces exactes |
| Échap | vider le ticket |

- **Remise trop forte** : un responsable tape son PIN, sans changer d'utilisateur.
- **Coupure de courant** : le ticket en cours revient au redémarrage.
- **Imprimante en panne** : la vente est enregistrée et le ticket attend. Réimprimez-le depuis **Ventes**.

## 5. Retours et échanges

**Caisse > Retour / échange**, puis scannez ou tapez le numéro du ticket.

1. Choisissez les articles rendus et le motif.
2. En bon état, l'article retourne en stock ; défectueux, il est mis à part.
3. Remboursez en espèces, donnez un **avoir**, ou choisissez de **nouveaux articles** : seule la différence est payée ou rendue.

Le client récupère le prix **réellement payé**. Si l'article faisait partie d'une promotion (3 pour 2, lot), elle est recalculée sur ce qui lui reste. Le délai et les catégories non reprises se règlent dans **Paramètres > Règles de vente**.

## 6. Mises de côté

1. Mettez les articles dans le ticket, choisissez le client, puis **Mise de côté**.
2. Prenez l'acompte (30 % minimum par défaut) et la date limite. Les articles sont réservés.
3. À chaque versement : **Mises de côté > Encaisser un versement**. Au dernier, la vente est enregistrée.
4. Date dépassée : le tableau de bord vous prévient. Vous pouvez prolonger, rappeler le client par WhatsApp ou annuler.

## 7. Commandes en ligne (édition Pro)

Préparation, une seule fois : **Commandes en ligne > Sociétés de livraison**. Ajoutez la vôtre, ses frais et ses tarifs par wilaya (import Excel possible), puis réglez les colonnes du fichier qu'elle demande.

Les communes proposées se complètent dans **Paramètres > Listes > Communes**.

1. **Saisir** : le téléphone d'abord. VITRINE retrouve le client et vous prévient s'il a déjà refusé des colis. Le prix de livraison suit la wilaya.
2. **Confirmer** : appelez, puis *Confirmer* ou *Pas de réponse*. À la confirmation, les articles sont réservés.
3. **Préparer** : scannez chaque article ; une erreur est signalée aussitôt.
4. **Expédier** : imprimez l'étiquette, scannez le numéro de suivi. Pour plusieurs colis, sélectionnez-les et collez la liste des numéros. *Exporter pour la société* crée son fichier et *Bordereau du jour* se fait signer par le livreur.
5. **Suivre** : *Fichier de statuts* lit le fichier de la société et met à jour les commandes d'un coup.
6. **Colis refusé** : quand il revient, *Récupérer le colis* remet les articles en stock.
7. **Être payé** : *Règlements > Nouveau règlement*. Cochez les colis payés, comparez le net attendu au montant reçu. Un écart est affiché en rouge.

**Statistiques** montre le taux de réussite par wilaya et l'argent encore chez les sociétés.

## 8. Recevoir la marchandise et compter le stock

**Achats > Recevoir la marchandise** : fournisseur, articles, quantités dans la matrice, prix. Les frais (transport, douane) sont répartis sur le coût des articles. Imprimez ensuite les étiquettes.

**Stock > Inventaires > Nouvel inventaire** :

1. Choisissez le lieu, et une catégorie si vous ne comptez qu'une partie.
2. Donnez un nom à chaque zone (rayon, vitrine) et scannez : un bip = une pièce.
3. Regardez les différences, recomptez si besoin.
4. **Valider l'inventaire** corrige le stock et garde un rapport. Un magasinier peut compter, mais un responsable valide.

## 9. Fermer la caisse

**Ventes > Caisse et rapports Z > Fermer la caisse**

1. Comptez les billets et les pièces. Tapez leur nombre, le total se fait seul.
2. S'il y a un écart, écrivez une explication.
3. Le **rapport Z** s'imprime. Il reste disponible dans la liste.

Pendant la journée, notez chaque **entrée ou sortie** d'argent (banque, monnaie) et les **dépenses** payées avec la caisse. Sinon, l'écart du soir sera faux.

## 10. Promotions

**Promotions > Nouvelle promotion** : pourcentage, montant, prix fixe, X achetés = Y offerts, 2e article réduit, lot à prix fixe, dès X DA d'achat. Limitez à des articles, des jours ou des heures.

- L'onglet **Tester un panier** calcule comme la caisse, avant d'enregistrer.
- **Soldes rapides** crée une remise sur une catégorie ou une collection en une minute.
- Deux promotions ne s'additionnent que si vous l'avez coché. Sinon, la priorité la plus haute gagne et, à égalité, le client a le meilleur prix.

## 11. Sauvegardes

Une sauvegarde se fait au premier démarrage du jour et à la fermeture. Pour être protégé contre le vol ou la panne :

1. Dans **Paramètres > Sauvegardes**, choisissez une clé USB comme **deuxième dossier**.
2. Gardez-la hors du magasin le soir.
3. Une fois par mois, utilisez **Vérifier**.

**Nouveau PC** : installez VITRINE, terminez l'assistant, puis *Paramètres > Sauvegardes > Restaurer un dossier*, avec la clé USB et le code de récupération. Demandez une nouvelle clé de licence à votre vendeur, car elle dépend du PC.

## 12. Questions fréquentes

**Le scanner n'écrit rien.** Cliquez dans le champ de scan (F2). Testez-le dans le Bloc-notes : s'il n'écrit rien, il est mal branché.

**Le scanner écrit des symboles au lieu de chiffres.** Il est réglé sur un autre clavier. Scannez le code « French keyboard » de son manuel.

**Les tickets en arabe sont illisibles.** Activez *Ticket en mode image* dans **Paramètres > Ce poste et imprimantes**.

**Un article est introuvable à la caisse.** Vérifiez qu'il n'est pas archivé et que cette taille existe dans la matrice.

**« Stock insuffisant » alors que l'article est là.** Il est peut-être réservé par une commande ou une mise de côté. **Stock** montre le total et le disponible.

**Un caissier a oublié son mot de passe.** Le propriétaire le change dans **Paramètres > Utilisateurs**.

**J'ai vendu par erreur.** Ouvrez le ticket dans **Ventes** et annulez-le en donnant le motif ; un responsable doit l'autoriser. Si une partie du ticket a déjà été retournée, faites plutôt un retour.

**VITRINE est en lecture seule.** L'essai ou la licence est terminé. Vos données restent consultables. Dans **Paramètres > Licence**, cliquez sur **Envoyer mon code par WhatsApp**, puis collez la clé reçue.

**Comment changer la langue ?** Avec le globe en haut de l'écran : français, arabe, anglais.
