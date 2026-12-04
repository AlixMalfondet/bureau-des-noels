# J24 — Suivi de développement (4 décembre 2026)
Dossier BN-2026-F024. Site https://alixmalfondet.github.io/bureau-des-noels/j24/ ; code j24/index.html ; smartphone exclusivement.
## État
Identification, rapprochement des suspensions, Safir et trieuse Rubis implémentés. Rubis validée par utilisateur. Ne pas refaire ces épreuves.
Audit du code main effectué. Commit 99b5ba1b54ad6e748c3bd1a9bc6fd242d9607e64 : consultation Rubis ajoutée au tableau de bord après authentification, message de préparation retiré. Tests navigateur et publication Pages encore à vérifier.
## Commission validée (à programmer)
Accès après authentification du dossier, récupération des deux archives et rapprochement des suspensions. Conditions existantes state.safirRecovered, localStorage bdn_j24_rubis_v1.complete, state.dispatchVerified.
Machine steampunk : retrouver automatiquement les originaux, ouvrir les annexes, manipuler les feuillets et introduire les deux exigences indispensables dans le comparateur, actionner la machine (animation et sons). Mauvais feuillets : analyse non concluante sans solution. Compatibilité confirmée puis fusion suspendue faute d'autorisation. Consulter règlement papier J11 et sélectionner article via molette mécanique. Fusion animée, impression déclaration commune, tampon, révélation et cadeau. Pas de bouton de fin avant découverte du cadeau.
## Ressources et blocages
Originaux : j24/test-safir/assets/safir-declaration-revelee.webp et j24/rubis/assets/rubis-declaration.png (présence Rubis confirmée). Vérifier visuellement textes exacts et règlement J11 (article 3 supposé, non vérifié). Fond Commission déjà validé, à fournir par utilisateur, ne pas régénérer.
## Narration
Deux déclarations pour même foyer et Noël. Suspensions J15 et J20, bordereau J20. Les chats souhaitent essentiellement passer Noël tous ensemble.
## Suite
Récupérer fond et textes exacts, programmer Commission, tester smartphone, développer révélation finale, tester parcours complet et réinitialisation, vérifier Pages, finaliser supports imprimables. Actualiser ce fichier après chaque étape. Préserver illustrations et sauvegardes locales. Favoriser manipulations intégrées au décor, éviter questionnaires et textes inutilement complexes.

## Vérifications complémentaires
Règlement papier J11 vérifié visuellement : article 3 — Unicité des déclarations, autorise la fusion des déclarations recevables sous réserve de la compatibilité de leurs exigences indispensables. Molette 1 à 4, réponse 3. Article 4 justifie la confirmation officielle. Ne pas publier le règlement ni son texte sur le site. Fond validé présent dans j24/commission/assets/commission-fond.png (copie identique fond.png). Textes des déclarations encore à vérifier visuellement. Lecture GitHub filtrée privilégiée pour éviter la saturation du contexte.

## Déclarations vérifiées sur captures du site
Safir : Noël paisible avec Rubis et ses humains, douceur, bisous, ficelles, observation des oiseaux. Rubis : Noël chaleureux avec Safir et ses humains, câlins, couvertures douillettes, nombre de croquettes négociable ; exigence explicite : tous les quatre réunis pour Noël. Safir ne qualifie pas explicitement son souhait commun de non négociable. Feuillets proposés : ficelles / observer les oiseaux / Noël avec Rubis et ses humains ; croquettes / câlins et couvertures douillettes / tous les quatre réunis pour Noël. Comparer le souhait commun sans modifier les originaux.

## Prototype Commission implémenté
Module j24/commission/index.html (e3996d576877a9574ca1c55698a88542cda3a862), accès tableau de bord (522b7dd23dbb9c3f6ec2ec18fa05576874dd0cc2). Comparateur, feuillets, originaux, levier, sons, sélection article 1–4 et déclaration commune provisoire. Lecture de contrôle GitHub effectuée. À tester sur smartphone : accès après retour des archives, glisser-déposer, lisibilité, animations, fusion et reset. Révélation cadeau et impression/tampon animés restent à finaliser ; publication Pages non vérifiée.

## Correction mobile
Capture utilisateur confirme Commission publiée et sélection fonctionnelle ; débordements des textes des feuillets. Commit 59031b39ce2c292beb094a9a0f4a950f36a7d233 : typographie relative au décor, libellés raccourcis, feuillets parchemin, disparition du bac après sélection, balayage lumineux et impression/tampon CSS. Vérifié dans dépôt, rendu mobile et déploiement de cette révision à confirmer. Révélation cadeau encore à définir.

## Animation mécanique
Commit 8c8ad1aafd9c8b02f49742ab2c0385f6e170ee38 : superpositions CSS temporaires du levier, engrenage et voyants, cycle 2,8 s ; césures supprimées, libellé Rubis raccourci. Fond original inchangé. Rendu des superpositions et publication à vérifier sur smartphone ; déplacement animé des feuillets et révélation finale restent à faire.

## V4 Commission
Utilisateur confirme V3 animation mécanique fonctionnelle. V4 commits a59761e7c4fef00b390ef1c50f1b55e028b7975c et 16e787baf9bd0b3161a9d65781435c98c124caa4 : animation des feuillets aller/retour, messages différenciés, molette laiton tactile, persistance Commission et reset global. Vérification statique uniquement. Impression reste dans fenêtre modale, sortie physique sous machine et révélation cadeau non finalisées. Tester sur smartphone, notamment glisser-déposer, molette, rechargement et reset.

## V5 Impression
Commit 348851818ca5e33f8140eb5abdd95a46e2f39c38 : document imprimé sous machine, fente CSS, animation sortie et tampon, son synthétique, défilement et restauration après actualisation. Syntaxe JS vérifiée. Rendu smartphone non testé. Cadeau final non spécifié dans le suivi : demander destination/nature avant d'écrire l'indice final.

## V6 Finale validée par utilisateur
Cadeau : lettre physique remise en main propre, indépendamment du lieu. Annexe confidentielle après impression, enveloppe parchemin avec sceau rouge, ouverture tactile et message Safir/Rubis validé. Pas de bouton de fin. Commit 1427f0324bd66e95ab8ba972b34e8bcd3bb9cbab ; reset annexe ajouté au main. Syntaxe JS Commission vérifiée ; rendu smartphone et déploiement à vérifier. Prochaine étape : test intégral.

## V7 Recette statique
Refus réglementaire voyant rouge, son et message (b63731c779e55c7048ad0c36c9137f567bdb7a50). Syntaxe des quatre scripts principaux vérifiée. Anomalie reset : clé réelle Safir bdn_2026_test_safir_v1 non effacée, corrigée dans main. Recette interactive smartphone et publication finale restent à confirmer.
