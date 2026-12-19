# Derja tunisien : notes de recherche web

Statut : synthèse faite le 07/12/2026. Les pages web consultées donnent la grammaire et la phonologie (sources A). Le tableau de vocabulaire (section 3) et les sections 4 à 6 s'appuient en partie sur ma connaissance de la langue : elles sont marquées « à faire relire par un locuteur ». Aucun lexique en ligne exploitable (Wiktionary, Wikipédia) n'a donné de glose directement ; la page Wiktionary des lemmes tunisiens ne contient que des titres. Rien n'a été copié des sources.

## 1. Phonologie et conventions d'écriture en script arabe

### Cadre général
- Il n'existe pas d'orthographe officielle du tunisien. Les références académiques sont la CODA tunisienne (Zribi et al., LREC 2014), la CODA* panarabe (Habash et al., 2018) et la NOTA (Normalized Orthography for Tunisian Arabic, arXiv 2402.12940), pensée pour être intuitive pour les usagers. Les deux PDF n'ont pas pu être lus (binaire) ; leurs règles viennent ici de résumés et de la page CODA* en ligne.
- Principe CODA* : orthographe surtout phonologique, avec un ancrage étymologique limité. Les assimilations ne s'écrivent pas. La ة finale s'écrit toujours (حاجة, et حاجتي devant un suffixe).
- Pour une appli : choisir UNE convention, la fixer dans un glossaire, et s'y tenir (cohérence plus importante que le choix).

### Lettres et sons
- **ق / ڨ** : à Tunis, au Sahel et à Sfax (parlers sédentaires), ق se prononce [q] (قال). Les parlers d'origine bédouine (sud, nord-ouest) disent [g]. Pour le [g], le tunisien écrit souvent ڨ (قاف à trois points), ex. ڨاز « gaz ». Ni la CODA ni l'usage ne l'imposent : beaucoup de textes écrivent ق partout. Règle pratique pour une appli : ق pour les mots hérités, ڨ pour les mots où [g] est certain (emprunts : ڨاطو gâteau), et ne pas mélanger d'une page à l'autre.
- **ڨ / ڤ / پ pour g, v, p** : le tunisien utilise ڨ (g), ڥ ou ڤ (v), پ (p) pour les emprunts. Clavier : ڤ et پ ne sont pas sur un clavier arabe standard ; beaucoup d'apps écrivent ف et ب à la place (فيلا, بيتزا). Décider une fois.
- **ث / ذ / ظ** : les interdentales sont en général conservées en tunisien (ثلاثة, ذيب, ظهر), sauf dans certains parlers (Mahdia, parlers juifs) et dans le Sahel pour les groupes initiaux (ثلاثة → tlata). La CODA* écrit la lettre étymologique quand la racine est claire (ثورة même si prononcé /s/). Pour une appli : garder la lettre étymologique. Exemples tunisiens courants : هاذا / هاذي (ce, cette), ثمّة (il y a, à côté de فمّة), ثلاثة, ذكر.
- **ض / ظ** : en tunisien ils se rejoignent largement ; ظ pour la racine en ظ (ظهر, نظر), ض pour la racine en ض (ارض, يضحك). Ne pas « corriger » d'après le français.
- **ء (hamza)** : initiale non écrite pour les mots de base (CODA*), le آ (madda) note un /aa/ long initial. Hamza intérieure souvent absente : راس (tête), بير (puits), سال (il a demandé). Pas de أ/إ sur les mots dialectaux, sauf pronoms usuels écrits tels quels (أنا, إنتي, إحنا).
- **Voyelles brèves** : non notées. Voyelles longues par ا و ي. Le tunisien réduit les voyelles brèves en position ouverte (كتب → ktib).
- **Alif final / maqsura** : suivre la règle de l'arabe standard pour la forme, mais le tunisien du Sahel peut prononcer le -ā final comme -e/-i.

### Pronoms (formes écrites usuelles)
| Pronom | Script | Translit. | Français |
|---|---|---|---|
| 1 sg | أنا / آني | ana / āni | je, moi |
| 2 sg (m et f) | إنتي / انت | inti | tu (une seule forme pour m et f à Tunis) |
| 3 sg m | هو / هوّ / هوما (non) | huwwa | il |
| 3 sg f | هي / هيّ | hiyya | elle |
| 1 pl | إحنا / احنا | ḥna / aḥna | nous |
| 2 pl | إنتوما / انتوم / انتو | intuma / intom | vous |
| 3 pl | هوما / هم | huma | ils, elles |

Remarque : le tutoiement ne distingue pas le genre en tunisien (إنتي pour m et f), mais l'impératif et certains adjectifs le font (voir 6).

### Verbes
- **1re personne** : préfixe نـ au singulier ET au pluriel au présent : نكتب (j'écris), نكتبو (nous écrivons). 2e : تـ ; 3e m : يـ ; 3e f : تـ.
- **Passé 1 sg** : -ت (كتبت). **1 pl** : -نا (كتبنا).
- **Futur** : باش / بش + présent (باش نمشي « je vais aller »). Écrit séparément (CODA*). موش / ماش sont aussi cités pour le futur négatif (voir ci-dessous).
- **Progressif** : قاعد (m), قاعدة (f), قاعدين (pl) + participe ou présent : قاعد نكتب « je suis en train d'écrire ». عمّ est plutôt levantin ; en tunisien on emploie قاعد, ou parfois كيف + présent (non vérifié), ou le simple présent avec contexte.
- **Négation** : ما + verbe + -ش collé : ما نعرفش (je ne sais pas), ما كتبتش. Devant un nom ou un participe, un futur négatif ou un adjectif : موش (ou مش) : موش هنا (pas ici), موش باش نمشي. La CODA* écrit ما séparément. Cas collés : ماحناش, مانتيش.
- **Interrogatifs** (tous attestés) : شنوّة / آش (quoi), شكون (qui), وين / فين (où), وقتاش (quand), علاش (pourquoi), كيفاش (comment), قدّاش / بقدّاش (combien / à quel prix), منين (d'où), لوين (vers où), شنيّة (f).
- **Démonstratifs** : هاذا (m), هاذي (f), هاذوما (pl), هاكا / هكا (comme ça), هاذاكا (ce... là).
- **Suffixes possessifs** : -ي (mon), -ك (ton, m et f à Tunis), -ه / -و (son m), -ها (son f), -نا (notre), -كم (votre), -هم (leur). Après voyelle : -يّ. Les noms en ة prennent ت : حاجتي, كرهبتي.

## 2. Différences avec l'arabe standard (MSA)
- **Articles et possessifs** : المال = « l'argent » ; le tunisien dit la même chose avec ال mais le possessif se suffixe (فلوسي) ; on évite la construction d'annexion lourde.
- **Pas de cas** (i'rab), pas de duel sauf noms (عينين), pas de pluriel brisé sain pour tout : on voit souvent le pluriel sain en -ين / -ات.
- **Pas de verbes à voyelle finale -ūna / -āni** : MSA يكتبون → tunisien يكتبو.
- **Voyelles brèves réduites** : MSA kataba → tunisien ktib (écrit كتب, rien ne change à l'écrit).
- **Négation** : MSA لا / لم / لن → tunisien ما…ش ; موش pour les noms.
- **Futur** : MSA سـ / سوف → tunisien باش.
- **Existentiel** : MSA يوجد → tunisien فمّة / ثمّة / عندو (il a).
- **Avoir** : عند + pronom (عندي = j'ai), pas de verbe « avoir ».
- **Mots grammaticaux propres** : شنوّة, كيفاش, علاش, وقتاش, بربي (sérieusement, s'il vous plaît, selon contexte), برشا (beaucoup), توّا (maintenant), موش.
- **Lexique** : nombreux mots berbères, turcs, italiens, maltais, espagnols, et surtout français (voir 4).

## 3. Vocabulaire fréquent (à faire relire par un locuteur)
Transcription Latine simplifiée « type DMG allégée ». Tout ce tableau vient de ma connaissance de la langue (aucune source web consultée ne donne de lexique) : à faire relire.

### Salutations, politesse
| Arabe | Translit. | Français |
|---|---|---|
| عسلامة | aslāma | bonjour / bienvenue (salut) |
| مرحبا | marḥba | bienvenue |
| مرحبا بيك | marḥba bik | bienvenue (à toi) |
| صباح الخير | ṣbāḥ lkhir | bonjour (matin) |
| مساء الخير | msā' lkhir | bonsoir |
| لاباس؟ | labās | ça va ? |
| لاباس الحمد لله | labās, ḥamdulillāh | ça va, merci |
| شكرا | shokrān | merci |
| يعطيك الصحة | y'aṭīk ṣṣḥḥa | merci (que Dieu te donne la santé) |
| بالسلامة | bisslāma | au revoir |
| عفوا | 'afwan | de rien |
| سامحني | sāmaḥni | pardon |
| من فضلك | min faḍlek | s'il te plaît |
| برّبي | brabbi | s'il te plaît (forme dialectale très courante) |
| يعيشك | y'īshek | merci (que tu vives) |
| إن شاء الله | inshāllah | si Dieu veut |
| بالشفاء | bishshfā | bon rétablissement |
| مبروك | mabrūk | félicitations |

### Commande, panier, livraison
| Arabe | Translit. | Français |
|---|---|---|
| كوموند / طلب | kumūnd / ṭalab | commande |
| نطلب | niṭlub | je commande |
| طلبيّة | ṭalbiyya | commande (un colis) |
| القفّة | lqoffa | le panier |
| زيد للقفّة | zīd lil-qoffa | ajouter au panier |
| حطّ في القفّة | ḥuṭṭ fil-qoffa | mettre dans le panier |
| الليفريزون / التوصيل | liflīzon / ttawṣīl | livraison |
| الموصّل | lmūṣṣil | le livreur |
| الكوريي / كوريي | kuriyē | coursier, livreur (emprunt) |
| ليفرور | liflūr | livreur (emprunt) |
| العنوان | l'unwān | l'adresse |
| ادخل العنوان | udkhul l'unwān | entre l'adresse |
| وين ساكن؟ | wīn sākin | où habites-tu ? |
| الشارع | shshāri' | la rue |
| الحومة | lḥūma | le quartier |
| المدينة | lmdīna | la ville |
| الباب | lbāb | la porte |
| الطابق | ṭṭābiq | l'étage |
| الهاتف / التلفون | ttilifūn | le téléphone |
| نومرو التلفون | nūmro ttilifūn | numéro de téléphone |
| المحلّ | lmaḥall | le magasin |
| الحانوت | lḥānūt | la boutique |
| المطعم | lmaṭ'am | le restaurant |
| المنتوج | lmuntūj | le produit |
| اللائحة / الليست | lliste | la liste |
| الصنف | ṣṣinf | le type (de produit) |

### Paiement, prix, promotions
| Arabe | Translit. | Français |
|---|---|---|
| نخلّص | nkhallaṣ | je paie |
| الخلاص | lkhlāṣ | le paiement |
| كاش | kāsh | espèces |
| نخلّص كاش | nkhallaṣ kāsh | je paie en espèces |
| بالفلوس | bil-flūs | en argent |
| الفلوس | lflūs | l'argent |
| فلوس زايدة | flūs zāyda | monnaie / argent en plus |
| الصرف | ṣṣarf | la monnaie (change) |
| بطاقة بنكية | biṭāqa bankiyya | carte bancaire |
| الكارت | lkārt | la carte |
| قدّاش | qaddāsh | combien |
| بقدّاش | b-qaddāsh | à quel prix |
| الثمن / السوم | ttaman / ssūm | le prix |
| غالي | ghālī | cher |
| رخيص | rkhīṣ | bon marché |
| تخفيض | takhfīḍ | remise |
| ريمبوارسمون / تخفيض | rimbūrsmān | remboursement (emprunt) |
| فاتورة | fātūra | facture |
| الكود | lkūd | le code |
| كود الخصم | kūd lkhaṣm | code promo |
| بلاش | blāsh | gratuit |
| ببلاش | bi-blāsh | gratuitement |
| هدية | hadiyya | cadeau |
| عرض | 'arḍ | offre |
| المجموع | lmajmū' | le total |
| الإجمالي | lijmālī | le total (formel) |
| توصيل بلاش | tawṣīl blāsh | livraison gratuite |
| الأقل | laqall | minimum |

### Temps, attente, états
| Arabe | Translit. | Français |
|---|---|---|
| توّا | tawwa | maintenant |
| الساعة | ssā'a | maintenant (là, tout de suite, aussi : l'heure) |
| قريب | qrīb | bientôt / proche |
| بعد شوية | ba'd shwayya | dans un moment |
| بعد شوي | ba'd shwayya | idem |
| استنّى | istanna | attends |
| نستنّى | nistanna | j'attends |
| ديما | dīma | toujours |
| عمرو ما | 'amru ma | jamais |
| هنا | hnā | ici |
| ثمّة / هناك | thamma | là-bas |
| قدّام | quddām | devant |
| وراء | warrā | derrière |
| غدوة | ghudwa | demain |
| البارح | lbāriḥ | hier |
| اليوم | lyūm | aujourd'hui |
| الليلة | llīla | cette nuit / ce soir |
| الصباح | ṣṣbāḥ | le matin |
| العشية | l'ashiyya | l'après-midi / le soir |
| في الطريق | fil-ṭrīq | en route |
| وصل | waṣal | il est arrivé |
| باش يوصل | bāsh yūṣal | il va arriver |
| بدا | bdā | a commencé |
| كمّل | kammal | il a terminé |

### Actions et boutons d'appli
| Arabe | Translit. | Français |
|---|---|---|
| ألغي | alghī | annule / annuler |
| لا | lā | non |
| نلغي | nalghi | j'annule |
| الغاء | ilghā' | annulation |
| إيه / أيّه / آه | ēh | oui |
| وي | wī | oui (très familier) |
| باهي | bāhī | d'accord, bien |
| ياسر | yāsir | beaucoup (aussi برشا) |
| برشا | barsha | beaucoup |
| شوية | shwayya | un peu |
| كان | kān | seulement / si |
| كل | kull | tout |
| أكمل | kammel | continuer |
| ارجع | irja' | retour |
| ارسل | ib'ath | envoyer |
| ابعث | ib'ath | envoyer (courant) |
| احفظ | iḥfaẓ | enregistrer |
| ابدأ | ibda | commencer |
| ادخل | udkhul | entrer / saisir |
| اكتب | uktub | écrire |
| ثبّت | thabbat | valider / confirmer |
| تأكيد | ta'kīd | confirmation |
| تعديل | ta'dīl | modification |
| بدّل | baddel | changer |
| احذف | iḥdhaf | supprimer |
| تسجيل الدخول | tasjīl dukhūl | connexion |
| كلمة السر | kilmit ssirr | mot de passe |
| الاسم | lism | le nom |
| اللقب | lluqab | le nom de famille |
| الإيميل | liymēl | l'e-mail |
| الحساب | lḥsāb | le compte |
| الإشعارات | lishʿārāt | les notifications |
| الإعدادات | lī'dādāt | les réglages |
| المساعدة | lmusā'ada | l'aide |
| اتصل بنا | ittaṣil bina | nous contacter |
| تحميل / تيليشارجي | tilishārjī | télécharger (voir notes projet) |
| الخريطة | lkharīṭa | la carte (map) |
| فمّة / ما فمّاش | famma / ma famméch | il y a / il n'y a pas |
| ما فماش | mā fammāsh | il n'y a pas |
| عندك | 'andek | tu as |
| ما عندكش | mā 'andekch | tu n'as pas |
| ماعدّاش | mā 'addāsh | plus (pas ou plus) |
| باهي؟ | bāhī | d'accord ? |
| تحب...؟ | tḥebb | tu veux ... ? |
| نحب | nḥebb | je veux |
| ما نحبّش | mā nḥebbsh | je ne veux pas |
| لازم | lāzim | il faut |
| يمكن | yumkin | peut-être, possible |
| مشكلة | mushkila | problème |
| صحيح | ṣaḥīḥ | exact |
| غلط | ghalaṭ | erreur |
| ما يخدمش | mā yukhdimsh | ça ne marche pas |
| تعدّى | ta'adda | passé / terminé |
| آسف | āsif | désolé |
| صحّة | ṣaḥḥa | santé / merci |

## 4. Emprunts français écrits en script arabe
Conventions observées : ra rendu par ر, é par ي, on par ون, ou par و, u par و ou ي, p par ب ou پ, v par ف ou ڥ, g par ڨ ou ق. Le pluriel emprunte soit le suffixe -ات, soit -ية.
- طوموبيل ṭūmūbīl, طاكسي ṭāksī, لوتو lūtū (voiture/taxi)
- كوريي kuriyē, ليفرور, لوجيستيك
- بوسطة būsṭa (poste), بنكة banka (banque), بلاصة blāṣa (place)
- كارت kārt, كارطة kārṭa (carte)
- فاتورة fāṭūra, باجي bājī
- طابلة ṭābla (table), شيزلونڨ shīzlūng (chaise longue)
- ڨاطو gāṭū (gâteau), كروسان krwassān
- فرمة / فرمة fīrma, فرماجي
- باسبور bāsbōr (passeport), بونتي
- تيليفون, تلفزة, ريدو (rideau), لامبة lāmba (lampe), بيل (bille)
- كوزينة kūzīna (cuisine), سلاطة slāṭa (salade), كارطو kārṭū (carte, jeu)
- ميكانيسيان / ميكانيكي
- موبيليا mūbīlya (mobilier)
- كوموند kumūnd (commande), كلياو klyā (client), ريزارفاسيون (réservation)
- ليفريزون lifriziyon (livraison)
- بوتاڨاز (butagaz), ڨاز gāz
- جاكيت, بنطلون, بلوزة, كاسكيط kaskīṭ (casquette)
Conseil : pour l'appli, préférer les emprunts réellement dits en magasin ; éviter les emprunts rares ou régionaux. Marquer les mots qui hésitent entre emprunt et mot arabe.

## 5. Variation régionale
- **Tunis et côte nord (Cap Bon, Bizerte)** : variété de prestige, des médias et de la publicité. [q] conservé, 2 sg sans genre, أحنا (nous). À privilégier pour une appli nationale.
- **Sahel (Sousse, Monastir, Mahdia)** : آني (je), contraction des diphtongues (ay → ē, aw → ō), le -ā final se prononce -ē/-ī ; certains groupes initiaux d'interdentales simplifiés. Écrit, cela donne peu de variantes.
- **Sfax** : diphtongues conservées, /u/ bref tend vers /i/ (خبز → khibz), mots propres (par ex. برشا → barsha, et forme شبيك).
- **Sud et sud-est (Gabès, Médenine, Tataouine)** : [g] au lieu de [q], donc ڨ très attesté dans les textes locaux ; 3 pl verbe en -ū (مشو), pronoms 1 pl حنا, 1 sg parfois ناي dans le sud-ouest.
- **Nord-ouest et centre-ouest (Le Kef, Jendouba, Kasserine)** : influence algérienne, voyelles brèves réduites en schwa, نحنا pour « vous » (selon la page consultée), r emphatique.
- Conséquence pour l'appli : écrire un tunisien « de Tunis » neutre, sans formes locales rares, évite les rejets ; garder ڨ seulement dans les emprunts.

## 6. Pièges pour un traducteur (appli)
1. **Fuite de l'arabe standard** : لا يوجد, سوف, الآن, من فضلك, شكراً جزيلاً, أضف إلى السلة sonnent « journal télévisé ». Utiliser توّا (pas الآن), باش (pas سوف), ما فمّاش (pas لا يوجد), زيد (pas أضف).
2. **Formes égyptiennes à éviter** : دلوقتي (maintenant), ازاي (comment), ايه (quoi), عايز (je veux), كده, ده / دي (ce, cette), مش بتاع. Tunisien : توّا, كيفاش, شنوّة / آش, نحب, هكا, هاذا / هاذي, موش.
3. **Formes levantines à éviter** : هلّق, شو, كتير, بدّي, عم + verbe, ليش, منيح, هيك. Tunisien : توّا, شنوّة, برشا, نحب, قاعد, علاش, باهي, هكا.
4. **Formes golfe et maghrébines voisines** : واش (algérien), بغيت / دابا (marocain), كيفاش est commun au Maghreb, mais دابا et بغيت ne sont pas tunisiens.
5. **Genre** : le tunisien tutoie sans genre (إنتي) mais les verbes à l'impératif et les adjectifs s'accordent : اكتب / اكتبي, ثبّت / ثبّتي ; l'accord de l'utilisateur est inconnu dans une appli. Préférer des formes neutres : « Valider », ثبّت (infinitif ou impératif masculin comme défaut), ou des tournures impersonnelles. Pour l'adresse à l'utilisateur, un message au masculin est la convention de fait (à décider et documenter). Parler à plusieurs : إنتوما / impératif en -و (اكتبو).
6. **Registre** : l'appli peut parler en tu amical (إنتي) ; éviter un ton vulgaire ou trop familier (وي, يا زلمة, بربي sont à doser). Les mots religieux courants (إن شاء الله, الحمد لله) sont naturels mais à doser dans les contextes légaux ou de paiement. Pas de mots de casino.
7. **Orthographe incohérente** : une même chose écrite de deux façons (قفة / قفّة, توّا / توا, هاذا / هذا) donne une impression de faute. Fixer : un glossaire, une convention pour ق/ڨ, la chadda, les voyelles longues. Éviter les diacritiques sauf pour lever une ambiguïté.
8. **Négation** : ne pas oublier le -ش final (ما نعرفش) ; ne pas écrire ما seul, ce serait lu comme MSA. Après un nom : موش.
9. **Chiffres et unités** : garder les chiffres arabes occidentaux (0-9) comme en Tunisie ; « DT » ou دينار ; milimes = مليم ; ne pas écrire « ٣ » arabo-indiens.
10. **Direction du texte** : mots latins ou chiffres dans une phrase en arabe (codes, noms de marque) ; vérifier l'ordre bidi.
11. **Arabizi** : les jeunes écrivent en latin avec chiffres (3 = ع, 7 = ح, 9 = ق, 5 ou kh = خ, 2 = ء). Pour une appli, l'arabizi ne convient pas ; pour la recherche, accepter les deux.
12. **Faire relire** par un locuteur tunisien vivant à Tunis avant publication ; les apps télécom et banque tunisiennes (non consultées ici) servent de référence de ton.

## Sources
A. consultées :
- https://en.wikipedia.org/wiki/Tunisian_Arabic (phonologie, variétés, écriture)
- https://en.wikipedia.org/wiki/Tunisian_Arabic_morphology (pronoms, verbes, négation, futur, démonstratifs, interrogatifs ; la page signale du texte généré par IA : vérifier)
- https://camel-guidelines.readthedocs.io/en/latest/orthography/ (CODA*)
- https://en.wiktionary.org/wiki/Category:Tunisian_Arabic_lemmas (liste de lemmes, sans gloses)
- https://wisc.pb.unizin.org/lctlresources/?p=1873 (cours Tunisian Dialect, Univ. Wisconsin : refusé en lecture, 403)
B. repérées, non lues ou illisibles :
- https://aclanthology.org/L14-1214/ (Zribi et al. 2014, A Conventional Orthography for Tunisian Arabic)
- https://arxiv.org/abs/2402.12940 (Normalized Orthography for Tunisian Arabic)
- https://aclanthology.org/2020.lrec-1.508.pdf et https://ar5iv.labs.arxiv.org/html/2003.09520 (TArC, Tunisian Arabizi)
- https://en.wikipedia.org/wiki/Negation_in_Arabic
- https://www.polyglotclub.com/wiki/Language/Tunisian-arabic/Grammar/Negation-Usage-in-Tunisian-Arabic (source faible)
