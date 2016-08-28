1- Introduction

Ce document est un guide d'utilisation du Framework Mozium pour écrire des tests automatique fonctionnel. 
Il commence par une description des besoins des tests automatiques. En suite il présente son architecture et son installation.
Après il décrit un exemple concret pour construire un projet de test. Cette section, présente l'ensemble des entités utilisées pour écrire les tests. Il décrit aussi l'organisation et l'api de Mozium qui sera utilisé pour écrire les tests. Ce document, ne détaille pas trop cette api, mais vous trouvez toute l'information dans le Java-doc de Mozium(Mozium/doc).
Une fois le projet est prêt, le document listent les outils mis à disposition pour exécuter les tests et puis pour analyser leurs résultats.
A la fin, le document met en valeur les bonnes pratiques dans l'écriture des tests automatiques.
2- Pourquoi un Framework

Selenium est une librairie, il n'est pas un Framework. En plus, les actions natives de Selenium ne sont pas vraiment compatibles avec tous les browsers et même les plus utilisées comme le click par exemple. Ce ci s'explique par le comportement différent et spécifique de chaque browser. 
Selenium est le meilleurs choix pour faire des tests automatiques fonctionnels mais il demande beaucoup d'effort d'adaptation et de mise en place de "work arrownd" pour avoir un bon résultat. Cet effort est vraiment coûteux. 
Une autre phase très coûteuse est celle de la maintenance de test. Selenium n'est pas la bonne solution pour aider à faciliter cette tâche. En effet, à part les Screen-Shot, il n'offre aucun moyen de reporting ou d'analyse des résultats. Même les messages d'erreurs sont très techniques pour être facilement saisies. 
Pour ces raisons, Selenium tout seul n'est pas la solution radicale au sujet des tests automatiques.
En plus, si on écrit nos tests directement avec une librairie on devient très dépendant d'elle. Et si elle change ses interfaces, on est obligé de changer et des fois même de jeter nos tests car la librairie n'est plus supportée(cas de Selenium 1). 
Pour toutes ces raisons et beaucoup d'autres le choix de passer par un Framework de test est la meilleur solution. Ce Framework doit doit être facile à mettre place, rapide à apprendre, aide à accélérer la production de l'écriture des tests et facilite énormément leur supports.
Il doit par ailleurs, répondre aux enjeux suivants : 
• Faciliter l'écriture et la lecture des tests
• Encapsuler les complexités des tests pilotes et de permettre aux ingénieurs de test de s'interfacer uniquement avec les bibliothèques mises en œuvre
• Réutiliser les fonctionnalités métiers des tests
• Développer rapidement de nouveaux tests
• Faciliter le support et la modification des tests en se basant sur les changements d'application
• Faciliter de déboguer et d'enquêter afin de fixer rapidement les erreurs
• Aptitude à remplacer les pilotes ou les outils externes sans avoir à changer les tests
• Externaliser les données et exécuter les tests avec des données multiples
• Faciliter l'intégration des outils tiers
• Supporter l'intégration continue
• Exécuter des tests sur différentes plates-formes / environnements
• Fournir une exécution configurable
• Planifier les exécutions
• Gérer les dépendances entre les tests
• Ré-exécuter les tests en erreur pour réduire le nombre d'erreur
• Gérer / Maintenir les journaux d'exécution de test
• Capturer les écrans lorsque le test échoue pour aider à signaler les défectuosités rapidement
• Assurer une exécution rapide, contrôlée et configurable - exécutions parallèles 
• Assurer un dashboard capable de remonter des résultats avec :
o Des messages simples facilement compréhenssibles 
o Des rapports avec des contenues pertinents
o De la documentaion des tests
3- Présenatation de Mozium

Mozium est un Framework de tests automatisés clef en main basé sur Selenium Webdriver qui embarque un ensemble d'outils et de concepts permettant la mise en oeuvre d'une stratégie d'automatisation des tests rapide, facile et pérenne dans le temps.
Mozium est un Framework d'automatisation de test pour les applications Web couvrant les besoins fonctionnels ou de non - régression. Il est conçu avec des design Pattern standards Java et renforce l'utilisation des design Pattern standards de conception des tests comme le[ Page Object Pattern|https://code.google.com/p/selenium/wiki/PageObjects] ou Data Driven Testing. Il renforce aussi l'application des bonnes pratiques dans l'écriture des scripts de tests. Il offre par ailleurs des interfaces simples qui standardisent l'écriture des tests et accélèrent leurs productions tout en cachant la complexité de Selenium et autres Composants utilisés. 
Mozium offre aussi un ensemble d'outils d'analyse, de reporting et d'investigation pour facilité le support des tests.
4- Architecture des Tests

 
Deux couches principales dans seront mise en place pour écrire les tests. La première, encapsule Mozium qui encapsule lui même un ensemble de librairies logiciels. La deuxième encapsule les tests. Cette couche est composé de quatre parties:
•	les tests (se sont des suites de tests fonctionnels)
•	les pages (une couche métier qui sera utilisée pour décrire les étapes des tests)
•	Les données (c'est l'ensemble des données en entrée pour chaque test)
•	Exécution (se sont les fichiers de configuration des exécutions)

Dans la suite du document on détaille ces composants un par un.
5- Installation
5-1- Prerequis
Le Framework Mozium est testé sur les deux platefomes Windows et Linux. Néaumoins il sera aussi fonctionnel sur Mac si on change juste les drivers Selenium utilisés contre celles compatibles avec Mac.
La machine qui doit exécuter les tests doit avoir :
•	Java 7 ou plus
•	Eclipse
•	Plugin eclipse: TestNG
•	Maven

Comme on a vue prècèdament, on aurait besoin de deux couches. Le Framework sera utiliser pour le moment comme un projet eclipse et dans le future il sera déployé dans un dépôt comme Nexus et juste référensé dans le projet de test.
5-2-Étapes d'installation :

Étape 1 : 
Importer dans eclipse le projet Mozium : (La description du Framework sera dans le developper guide) 
 
eclipse va importer toutes les dépendanses dans .m2 
Étape 2:
Créer un projet Maven dans eclipse. 
Étape 3 : 
Dans le pom.xml, référenser le Framework : 
 
Étape 4: 
Commencer à Développer les tests.
5-3 Structure du projet de test

Un projet testProject peut être importer sur eclipse qui peut servir comme un bon support d'exemples. 
 
Ce projet définit la structure générique d'un projet de test. En effet on trouve dans :
•	src/main/java : toutes les pages forment la couche métier relative à une société
•	src/main/ressources : touts les fichiers de configuration 
o	Configurations de Mozium par environnement  
o	data : description des données dans des fichier json  
o	configiguration de Selenium : ces fichiers seront utilisés pour monter la Selenium grid en local. En cas de connexion remote, on utilisera pas ces fichiers  
o	configuration des exécutions : se sont des fichiers XMLs qui suivent la norme de TestNG. Chaque fichier correspondra à une configuration d'une exécution  
•	src/test/java : tous les tests seront décrits ici.
•	poom.xml : la ou on décrira le projet, les dépendances et puis les profiles d'exécutions. ces profiles seront utiles lors de l'intégration continue en appelant les tests avec Maven.
 
6-Implémentation des tests
Une fois la structure du projet de test est mise en place, on peut à présent commencer à voir le détails de chaque entité composant un test complet. 
L'exemple décrit dans cette section est l'ouverture d'une page Google et puis la recherche d'un mot clé et d'afficher la page des résultats.
pour écrire un test on commence toujours à le dérouler manuellement en premier temps. Et puis on pense à décomposer notre tests avec des pages. chaque page correspondra à un une page JSP ou un écran spécifique dans le workflow ou un composant. C'est au testeur de décomposer ces tests en vue de mieux les réutisier les fonctionnalités de sa page.
6-1- Page
Une page est comme un POJO ou un bean. Elle possède des attributs qui correspondent aux composants HTML utilisés par le test et des méthodes qui correspondent aux comportements de la page.
package com.google.pages; 

import com.mozium.api.Assertion; 
import com.mozium.api.MoziumElement; 
import com.mozium.api.MoziumPage; 
import com.mozium.api.web.workStation.Navigator; 
import com.mozium.framework.WebLocator; 
import com.mozium.framework.Selector; 
import com.mozium.framework.helpers.web.LocalisationHelper; 

public class GooglePage extends MoziumPage { 

@WebLocator(identifier = "q", selector = Selector.name, value = "#searchedKey") 
private MoziumElement input_Search; 

@Locator(identifier = "btnG", selector = Selector.name) 
private TestElement btn_Search; 

@Locator(identifier = "//*[@id='vs0p1']", selector = Selector.xpath) 
private TestElement link_Accor; 


@Override 
public String getUrl() { 
return "http://www.google.com"; 
} 

public GooglePage openPage() { 
Navigator.openUrl(getUrl()); 
return this; 
} 

public GooglePage search() { 
input_Search.type(); 
btn_Search.click(); 
return this; 
} 

public void verifyResult() { 

// first way [bad way] 
boolean isPresent = MoziumLocalisationHelper 
.isElementPresent(input_Search); 
boolean isTextPresent = LocalisationHelper.isTextPresent("#searchedKey"); 
boolean isElementHasValue = LocalisationHelper.getElementValue( 
input_Search).equals("Moez Ben Aissa"); 
boolean isElementHasAttribut = LocalisationHelper.getElementAttribut( 
input_Search, "class").equals("gsfi"); 
Assertion.assertEquals(true, isElementHasAttribut && isTextPresent 
&& isElementHasValue && isPresent); 

// second way 
Assertion.assertElementPresent(input_Search); 
Assertion.assertEqualsToElementValue(input_Search, "Moez Ben Aissa"); 
Assertion 
.assertEqualsToElementAttribut(input_Search, "class", "gsfi"); 
Assertion.assertTextPresent("#searchedKey"); 
} 

}

La construction d'une page est très simple mais il est très important de la faire correctement.

A retenir :
•	Une page doit toujours hériter de TestPage .
•	Une page doit implémenter getUrl(). Il n'y a pas un traitement spécifique pour cette méthode elle juste utiliser pour indiquer la le lien correspandant à la cette page. Il sert dans l'investigation et pour ouvrir cette page.
•	TestElement ce sont les éléments de la page. Ils seront décrits par les composant HTML de la page html à tester. 
o	Normalisation: Il est préférable de préfixer les noms des variable par leurs types HTML. ça facilite l'investigation plus tard.
•	Locator est le descripteur des TestElements. Il est composé de trois champs. L'identifiant, le Selector(name/id/xpath/ linkText/ cssSelector...), et value pour certaints composant (input/ textArea/ select... )
•	#searchedKey Quand la valeur est décrite dans un fichier data, on préfixe la variable par #. Mozium se charge d'injecter la bonne valeur pendant l'exécution du test.
•	openPage, search, verifyResult : Correspondent aux comportement de la page. Les méthode renvois généralement des Pages pour pouvoir chaîner les actions(on vois ça plus tard dans les tests ) 
o	Normalisation:on préfix les methodes par "open" si la méthode est utilisée pour ouvrier une page, par "verfiy" si elle est utilisée pour valider une page.
•	Navigator c'est une des classe exposée par l'API de Mozium pour pouvoir manipuler les browsers et les composants HTML. On trouve aussi dans l'API les classes : Wait, Mouse, KeyBoard, JavaScriptExecutor, Alert, Cookies, Window (See java Doc for more info)
•	LocalisationHelper est un helper que Mozium expose pour faire des vérifications sur les composants HTML
•	Assertion pour faire des assertion sur différents situations
•	input_Search représente un exemple de TestElement. A travers ces objets Mozium expose une API complète pour manipuler tous type de composants HTML.
→ Les APIs de Mozium seront exposés dans la section Annexe. Et en résumé tout ce qui est dans com.mozium.api.* sera utilisé pour décrire les pages. 

6-2- Test
package com.google.tests.search; 

import org.testng.annotations.Test; 

import com.google.pages.GooglePage; 
import com.mozium.framework.InjectData; 

public class TestSearchOnGoogle { 

@InjectData(json = "./data/google/googleSearch.json") 
@Test(groups = "Google", description = "test the search google page") 
public void testSearch() { 
new GooglePage(). 
openPage(). 
search(). 
verifyResult(); 
} 

@InjectData(json = "./data/google/googleSearchAccor.json") 
@Test(groups = "Google", description = "test the search google page") 
public void testOpenAccorSite(){ 
new GooglePage(). 
openPage(). 
findAccor().gotoAccor(); 
} 
}

A retenir :
•	TestSearchOnGoogle un Test est une suite de tests fonctionnels 
o	Normalisation:Le nom de cette suite doit commencer par Test
•	testSearch est un test fonctionnel 
o	Normalisation:Le nom du test doit commencer par test
•	@Test cette annotation désigne que la méthode testSearch est un test. c'est une annotation TestNG (org.testng.annotations.Test). Elle sert à gérer les tests (enable/ description/Groupe[utile dans les reports]/dependsOnMethods[gestion des dépendances entre les tests])
•	@InjectData spécifier quel fichier de données à utiliser avec chaque test.
→ On remarque que en lisant les étapes d'un test on peut directement identifier ses étapes. En renvoyant la page dans chaque méthode de page, on peut chaîner toutes les étapes dans une seule instruction. 

6-2- Data
{ 
"searchedKey":"google", 
"KeyTest":"test" 
}

A retenir :
•	Le format des fichiers data est le Json
•	Un fichier data est une structure <key, value>
•	Ces keys seront référencés dans les pages comme suit : #key
 
7- exécution
Une fois les tests sont écrits on passe à l'étape de l'exécution des tests.
Plusieurs fichiers seront mises en place pour gérer les exécutions.
les fichiers .xml de testNG auront la responsabilité de configurer quels tests à inclure dans l'exécution
Les fichiers .json de Mozium qui auront la responsabilité de configurer les paramètres de l'exécution
Le fichier poom.xml qui définira des profiles qui pointeront vers les fichier XMLs(qui utilisent les fichier .json à leur tour). Cette configuration ne sera utiliser que si on lance les test via maven.
7-1-fichiers .xml
 
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" > 
<suite thread-count="4" verbose="0" name="Local Test suite [test suite]" 
parallel="tests"> 
<listeners> 
<listener class-name="com.mozium.session.MoziumExecutionManager" /> 
<listener class-name="com.mozium.session.test.TestSessionManager" /> 
<listener class-name="org.uncommons.reportng.JUnitXMLReporter" /> 
<listener class-name="org.uncommons.reportng.HTMLReporter" /> 
</listeners> 

<parameter name="configfile" 
value="./com/mozium/framework/config/Chrome-local-config.json"></parameter> 

<test name="TestGoogle"> 
<classes> 
<class name="com.google.tests.search.TestSearchOnGoogle"> 
<methods> 
<include name="testSearch"></include> 
<include name="testOpenAccorSite"></include> 
</methods> 
</class> 
</classes> 
</test> 


</suite>

A retenir :
•	Ce fichier de configuration utilise pleinement le format TestNG.
•	Les listners sont obligatoires et ils faut pas changer leurs ordres aussi. Il sont utilisés par Mozium pour gère le cycle de vie des tests
•	configfile pointe sur la configuration qu'on va la voir par la suite des paramètres de l'execution
•	<test> représente la configuration des tests qu'on va inclure dans l'exécution
•	thread-count & parallel seront utiliser pour configurer si l'exécution est parallèle ou séquentiel. Dans le cas du parallèle on spécifie le nombre de thread à lancer. Il doit généralement correspondre aux nombre de noeuds de tests configurés.
→ Cette configuration est plus pour pour l'identification des tests qu'on va inclure. pour plus de détails consultez le format de TestNG.
7-2-fichiers .xml
 
{ 
"timeOut": 10, 
"generateScreenShotsOnFailure":true, 
"retryTestingCount":1, 
"highlightActiveElement":false, 
"localExecution": true, 
"generateDocumentation" : true, 
"browserName":"firefox", 
"version":null, 
"platform":"ANY", 
"hubUrl":"http://127.0.0.1:4444/wd/hub", 
"startUrl":"http://www.google.com", 
"proxyUrl":null 

}

A retenir :
•	Le format de ce fichier de configuration est le json
•	timeOut : c'est le timeout de chaque action exécuté par un comosant HTML(TestElement)
•	.generateScreenShotsOnFailure : générer des screenShot dans les répertoire target/screenShot quand un test ne passe pas
•	retryTestingCount : Si la valeur de ce paramètre est >1, chaque test qui ne passe pas sera re-exécuter autant de fois que la valeur configurée. Ce concept est très utile car il élimine les cas d'erreur de genre problème de connexion, retard master slave, lenteur dans le site …. toujours une seule trace et un seul screenShot seront générés
•	highlightActiveElement : cette fonctionnalité est utile lors du déboguage, elle permet de voir les éléments HTML manipulés par le test.
•	generateDocumentation générer une auto-documentation des étapes de chaque tests. Finie la documentation qui est séparée et généralement déphasé par rapport aux tests.
•	localExecution indique si l'exécution sera locale ou remote. locale c-a-d que Mozium va se charger de monter la grille de selenium. remote c-a-d que les tests lors de l'exécution ils vont juste se connecter sur une grille distante via le paramètre hubUrl. mozium-remoteGridConfig est un projet qui contient l'esenble des fichiers pour construire un grille distante. Il contient un fichier setup qui lance la grille en un click.
•	browserName correspond au browser sur le quel on veut tester notre application
•	version la version du browser
•	platform correspond au système d'eploitation. Le mot ANY indique la détection automatique du OS
•	hubUrl ce paramètre est très important. c'est le point de connectivité avec la grille de Selenium. Il indique l'URL du HUB.
•	startUrl c'est l'URL qui va être lancée quand une session de test est lancée
•	proxyUrl quand on a un proxy pour accéder à notre application à tester on le spécifie dans ce paramètre
→ Cette configuration porte sur la nature de l'exécution et pas sur les données à exécuter. On peut faire une configuration par environnement et après se pointer dessus chaque fois qu'aurait besoin
7-3- poom.xml
 
<profiles> 

<profile> 
<id>P_Chrome-Local</id> 
<activation> 
<activeByDefault>true</activeByDefault> 
</activation> 
<properties> 
<testConfig.xml>./src/main/resources/local-Chrome-testing.xml</testConfig.xml> 
</properties> 
</profile> 

<profile> 
<id>P_Firefox-Local</id> 
<activation> 
<activeByDefault>true</activeByDefault> 
</activation> 
<properties> 
<testConfig.xml>./src/main/resources/local-Firefox-testing.xml</testConfig.xml> 
</properties> 
</profile> 

<profile> 
<id>P_Chrome-Prod</id> 
<activation> 
<activeByDefault>true</activeByDefault> 
</activation> 
<properties> 
<testConfig.xml>./src/main/resources/prod-Chrome-testing.xml</testConfig.xml> 
</properties> 
</profile> 

</profiles>

A retenir :
•	la configuration des profiles sera utiliser lorsqu'on lance les tests via mvn test -p Profile
•	Cette configuration sera utile quand on lance les tests sur Hudson par exemple
 
8- Analyse
Une fois les tests sont exécutés on va avoir besoin d'analyser le résultats.
Plusieurs sources de d'analyse sont disponibles :
1.	message d'erreur : Mozium renvois toujours des messages simples à comprendre. Il rajoute aussi la cause technique de l'erreur. Les messages d'erreru seront aussi rajouter dans les screenShout générés pour cetraliser l'information.
2.	Screen shott : Mozium génère les screenShot quand un tests ne passe pas dans target/screenShot
3.	Report : Mozium expose deux type de reporting : ReportNG et puis le native rapport de testNG
4.	Documentation : C'est un fichier HTML qui sera généré à l'issue de chaque exécution. Quand un test ne passe, l'étape sera remplacer par le screenShot. Ce fichier sert énormément si on veux reproduire les étapes d'un test, comprendre l'acheminement du scénarios et puis pour investiguer derrière les erreurs. Une bonne pratique qui peut servir énormément si on archive cette documentation après chaque release. La documentation est utilie aussi car elle permet de sauvegarder un synchronisation entre les tests et leurs documentations. Et il permet par ailleurs de gagner le temps de mise à jours de la documentation et des tests.
 
9- Stratégie de test

Avant de développer n'importe quel projet, on commence toujours par une phase de recherche, de définition des besoins et de spécification. 
Dans les tests automatiques, c'est pareil. Avant de commencer ton projet de test il faut bien penser à plusieurs facteurs:
•	Découpage de la matière des tests dans des projets. exemple : mobile, web-site1, web-site2….
•	Comme tout commence d'un besoin métier, il faut bien comprendre alors le site qu'on va tester et découper les besoins par leurs criticités. Pour ce point on peut décomposer les tests dans des P0 (les plus critiques, et élémentaires qui font des scénarios de valides), P1(plus complexes, plus longs, inclue les tests de sélection nulle ou négative ou cas extrêmes ), P2(les cas extrêmes, les tests trop longs..)
•	Driver les tests par les données: choisir des données réels qui sont dans toutes les plate-formes (test, prod..).; Ces données doivent être pertinentes et significatives pour un test, comme le cas du multi-localisation(: j'exécute le même test dans plusieurs pays)
•	la maîtrise de la donnée en entrée et en sortie. En entrée, il faut toujours utiliser des données qu'on maîtrise et qu'ils sont connue à l'avance pour bien prévoir les résultats et puis de comparer l'entrée et la sortie qui est le rôle même des tests. La cohérences des données alors est très important(surtout après qu'on exécute nos tests).
•	Un tests doit avoir sa donnée spécifique et doit être indépendant du contexte pour qu'on puisse l'exécuter en continue
•	Prévoir une architecture matériel qui répond aux besoins de l'exécution de nos tests
•	Prévoir le budget adéquat qui correspond aux besoins des tests (Le budget est élevé au début et devient très faible une fois que tout est en place )
•	Les tests exhaustives n'existent pas alors il faut identifier les tests qui sont éligibles pour s'automatiser.
10- Pratiques avancées

Et si on pousse l'utilisation un peu plus loin.
Le POP est une première façon d'organiser les tests. Mais avec Mozium on peut organiser les tests plus finement avec d'autres outils. 
Un premier nouveau est fait avec l'injection des pages imbriquées dans les autres pages. Ceci se fait avec le moyen de l'annotation @InjectPage
Exemple : 
// Inject embedded pages
@InjectPage
private DisplayPage displayPage; 
Le deuxième niveau fins est les composants. Un composant est comme une page techniquement, mais fonctionnellement c'est un composant HTML composite. Comme les menus, les footeurs, les headeurs…
Ces composants peuvent être injectés dans les pages.
Exemple : (dans une page)
@InjectComponent
private GoogleSearchComponent googleSearchComponent; 
Et plus loin, on peut injecter des composants dans des composants.
Exemple : (dans un composant)
@InjectComponent
private GoogleEmbeddeComponent embeddedComponent; 
Note : il n'y que les pages qui sont appelées dans les pages. Les composants ne sont vues que par les pages.
11- Bonnes pratiques
Le Framework de test ne remplace pas vraiment un testeur mais il l'assiste et l'aide énormément pour produit mieux et plus vite. Le Framework est un moteur d'exécution et de génération des résultats. Alors mieux les scriptes d'entrée sont de qualité mieux résultats seront de meilleurs qualité pour mieux analyser. 
Pour ceci dans cette section décrit un ensemble de bonnes pratiques pour écrire les tests:
•	Penser à regrouper toujours vos tests dans des domaines fonctionnels. (@Test(group="profile"). 
o	Ce ci vous permet d'avoir un des reports bien organisés et d'analyser sur le temps quels sont les domaines les plus instables. Cette information peut aider les équipes de développement et de produit à prendre des décisions sur ces sujets.
•	Utiliser toujours des données réels qui monitorisent vos tests 
o	Ce ci vous permet de simuler des cas réels et de voir l'impact réel. Penser toujours à informer les équipe BI pour ne pas inclure les résultats générés par les tests s'il ne sont pas minoritaires
•	Les pages de tests doivent être bien conçues pour qu'il servent un maximum de cas. 
o	plus cette couche de page augmente plus la production augmente, et plus on factorise plus le support devient très facile et rapide
•	La séparation composant-comportement 
o	Ceci est bien renforcé par Mozium, en effet cette séparation sert à avoir une lecture facile des tests, une bonne organisation, et une facilité dans le support car on factorise au mieux les composants et les méthodes
•	Uniformisation de l'écriture des tests 
o	Quand l'écriture est uniforme, il y a une facilité énorme dans la compréhension des tests ,leur prise en main et leurs supports.
•	Règle de nommage des TestElements 
o	En commençant toujours avec les type HTML, on facilite énormément le support des tests.
•	Auto-retry-execution : c'est le faite de re-exécuter les tests plusieurs fois quand en cas d'erreur. Cette bonne pratique est renforcée par Mozium et gère bien les résultats derrière. 
o	Un grand pourcentage des tests ne passent pas pour des raisons non-fonctionnels comme des retards master/slave ou des lenteurs dans le réseau.
•	Auto-correction des tests: La cohérence des données est un facteur très important dans les tests. Chaque fois qu'un test change l'état d'une donnée, il faut la remettre à son état initiale. Plusieurs stratégie de mise à jours des données existent. la plus standard et qui répond à plus de besoin que d'autre et celle de commencer toujours avec des conditions initiales propres. Un test avant de s'exécuter doit corriger. 
o	Cette tâche est la responsabilité du testeur. Elle baisse le temps du support énormément. Ses causes généralement sont dues au erreurs des tests au milieux d'une transaction ou au milieux d'un scénarios qui change la donnée de départ.
•	Erreurs personnalisées : Mozium expose des erreurs simples en cas d'erreur mais le mieux est de renvoyer des erreurs métiers si possible. 
o	Dans un tests il recommander d'inclure des erreurs métiers dans les cas ou on prévois des erreurs. ça facilite aussi la compréhension des causes d'erreurs et puis leurs supports. Ces erreurs peuvent être rajouter aux tests à chaque fois qu'on corrige un tests existant. Il servent aussi à faire des alertes métiers surtout sur les écrans dynamiques. Exemple: j'inclus une assurance dans ma réservation si le montant ne se recalcule pas et n'inclue le prix de l'assurance, c'est un risque métier et du coup je doit renvoyer une erreur métier correspondante.
•	Faire toujours des tests équilibrés en terme de temps d'exécution 
o	Dans une exécution en parallèle plus les tests sont équilibrés plus on utilise au mieux nos ressources et plus le temps des exécutions soit réduit.
•	Construire des exécutions spécifiques pour gagner du temps ou pour assurer plus de qualité; C'est au concepteur des tests d'organiser au mieux les exécutions 
o	On peut ne pas exécuter tous les tests ensembles mais les décomposés dans des exécutions différentes. Exemple : les tests très critiques seront programmés pour s'exécuter en continue sur différents browser. Les tests stables qui ne bouge pas beaucoup dans une autre exécution(comme ça les instable ne prennent pas beaucoup de temps pour nous donner un feedback)
