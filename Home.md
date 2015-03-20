Convention de codage PHP

Extrait des convention de codage PHP de Zend Framework

Vue d'ensemble

Portée

Ce document fournit les lignes directrices pour le formatage de code et la documentation pour les contributeurs individuels et les équipes contributrices aux projets PHP de la DIVTEC.

Les sujets traités dans les conventions de codage sont :

Formatage des fichiers PHP
Conventions de nommage
Style de code
Buts

De bonnes conventions de codage sont importantes dans tout projet de développement, et plus particulièrement lorsque plusieurs développeurs travaillent en même temps sur le projet. Avoir ces conventions permet de s'assurer que le code est de haute qualité, peu buggé et facilement maintenu.

Formatage des fichiers PHP

Général

Pour les fichiers contenant uniquement du code PHP, la balise de fermeture ("?>") n'est jamais permise. Elle n'est pas requise par PHP. Ne pas l'inclure permet de se prémunir des problèmes liés à l'injection accidentelle d'espaces blancs dans la sortie.

Indentation

Utilisez une indentation de 4 espaces, sans tabulations.

Longueur maximum d'une ligne

La longueur souhaitée d'une ligne est de 80 caractères, c'est-à-dire que les développeurs devraient avoir pour but de ne pas dépasser les 80 caractères pour des raisons pratiques. Cependant, des lignes plus longues sont acceptables.

La longueur maximum de toute ligne de code PHP est de 120 caractères.

Terminaison de lignes

La terminaison de ligne est la terminaison standard pour les fichier textes UNIX. Les lignes doit finir seulement avec un "linefeed" (LF). Les linefeeds sont représentés comme 10 en ordinal, ou 0x0A en hexadécimal.

Note : N'utilisez pas de retour chariots (CR) comme le font les Macintosh (0x0D) ou de combinaison retour chariot/linefeed (CRLF) comme le font les ordinateurs sous Windows (0x0D, 0x0A).

Noms de fichiers

Pour tous les fichiers, seuls des caractères alphanumériques, tirets bas et tirets demi-cadratin ("-") sont autorisés. Les espaces et les caractères spéciaux sont interdits.

Note : L'utilisation de la "notationCamel" est réservée aux fichier décrivant des Class, objets.

Tout fichier contenant du code PHP doit se terminer par l'extension ".php". Ces exemples montrent des noms de fichiers acceptables :

personnes.php
personnes_ajout.php
personnes-ajout.php 
personnesAjout.php
Fonctions et méthodes

Les noms de fonctions ne peuvent contenir que des caractères alphanumériques. Les tirets bas ("_") ne sont pas permis. Les nombres sont autorisés mais déconseillés.

Les noms de fonctions doivent toujours commencer avec une lettre en minuscule. Quand un nom de fonction est composé de plus d'un seul mot, la première lettre de chaque mot doit être mise en majuscule. C'est ce que l'on appelle communément la "notationCamel".

La clarté est conseillée. Le nom des fonctions devrait être aussi explicite que possible, c'est un gage de compréhension du code.

Voici des exemples de noms acceptables pour des fonctions :

validerFormulaire()
afficherProduit()
supprimerPersonne()        
Variables

Les noms de variables ne peuvent contenir que des caractères alphanumériques. Les tirets bas ne sont pas permis. Les nombres sont autorisés mais déconseillés.

Tout comme les noms de fonction (cf la section ci-dessus), les noms de variables doivent toujours commencer par un caractère en minuscule et suivre la convention de capitalisation de la "notationCamel".

La clarté est conseillée. Les variables devraient toujours être aussi claires que pratiques. Des noms de variables comme "$i" et "$n" sont déconseillé pour tout autre usage que les petites boucles. Si une boucle contient plus de 20 lignes de code, les variables pour les indices doivent avoir des noms descriptifs.

Constantes

Les constantes peuvent contenir des caractères alphanumériques et des tirets bas. Les nombres sont autorisés.

Les constantes doivent toujours être en majuscule, cependant les mots pouvant les composer doivent être séparés par des tiret-bats ("_").

Par exemple, UTILISATEUR_NOM est permis mais UTILISATEURNOM ne l'est pas.

Style de codage

Démarcation du code PHP

Les codes PHP doivent toujours être délimités dans la forme complète, par les balises PHP standards :

<?php    ?>
Les balises courtes d'ouvertures ("<?") ne sont pas autorisées. Pour les fichiers ne contenant que du code PHP, la balise de fermeture doit toujours être omise (Voir Général).

Chaînes de caractères

Chaînes littérales

Lorsqu'une chaîne est littérale (c'est-à-dire qu'elle ne contient pas de substitution de variables), l'apostrophe ou guillemet simple doit être utilisé pour démarquer la chaîne :

$a = 'Exemple de chaîne de caractères';
Chaînes de caractères littérales avec apostrophes

Lorsque qu'une chaîne littérale contient des apostrophes, il est permis de les démarquer en utilisant les guillemets doubles. Ceci est particulièrement conseillé pour les requêtes SQL :

$sql = "SELECT `id`, `name` from `people` "
     . "WHERE `name`='Eric' OR `name`='Caroline'";
La syntaxe ci-dessus est préférée à l'échappement des apostrophes car elle est plus facile à lire.

Substitution de variables

La substitution des variables est permise en utilisant une de ces deux formes :

$greeting = "Bonjour $name, bienvenue !";
           
$greeting = "Bonjour {$name}, bienvenue !";
Pour des raisons d'uniformité, cette forme n'est pas permise :

$greeting = "Bonjour ${name}, bienvenue !";
Concaténation de chaînes

Les chaînes peuvent êtres concaténées en utilisant l'opérateur ".". Un espace doit toujours être ajouté avant, et après cet opérateur, cela permet d'améliorer la lisibilité :

$company = 'Zend' . ' ' . 'Technologies';
Lors de la concaténation de chaînes avec l'opérateur ".", il est permis de couper le segment en plusieurs lignes pour améliorer la lisibilité. Dans ces cas, chaque nouvelle ligne doit être remplie avec des espaces, de façon à aligner le "." sous l'opérateur "=" :

$sql = "SELECT `id`, `name` FROM `people` "
     . "WHERE `name` = 'Caroline' "
     . "ORDER BY `name` ASC ";        
Tableaux

Tableaux indexés numériquement

L'utilisation d'indices négatifs n'est pas permise.

Un tableau indexé peut commencer avec n'importe quel nombre positif, cependant cette méthode est déconseillée. Il est conseillé de commencer l'indexation à 0.

Lors de la déclaration de tableaux indexés avec la construction array, un espace doit être ajouté après chaque virgule délimitante, pour améliorer la lisibilité :

$sampleArray = array(1, 2, 3, 'Jean', 'Némarre');
Il est aussi permis de déclarer des tableaux indexés sur plusieurs lignes en utilisant la construction array. Dans ce cas, chaque nouvelle ligne doit être remplie par des espaces jusqu'à ce que cette ligne s'aligne, comme il est montré dans l'exemple suivant :

$sampleArray = array(1, 2, 3, 'Jean', 'Némarre',
                     $a, $b, $c,
                     56.44, $d, 500);
Autre solutions, commencer sur la première igne et indenter les lignes suivantes d'un niveau puis terminer la déclarariont au même niveau avec ");".

$sampleArray = array(1, 2, 3, 'Jean', 'Némarre',
    $a, $b, $c,
    56.44, $d, 500,
);
Lorsque qu'on utilise cette déclaration, nous encourageons l'utilisation d'une "virgule de fuite" pour le dernier élément du tableau. Cela facillite l'ajout de nouvelles valeurs et évites les erreurs d'oubli de virgule.

Tableaux associatifs

Lorsque de la déclaration de tableaux associatifs avec la construction array, il est conseillé de séparer la définition sur plusieurs lignes. Dans ce cas, chaque ligne successive doit être remplie par des espaces pour que les clés et les valeurs soient alignées :

$sampleArray = array('firstKey'  => 'firstValue',
                     'secondKey' => 'secondValue');
Alternative avec "virgule de fuite" :
$sampleArray = array(
    'firstKey'  => 'firstValue',
    'secondKey' => 'secondValue',
);
Fonctions et méthodes

Déclaration de fonctions et de méthodes

L'accolade ouvrante est toujours écrite sous le nom de la fonction. Il n'y a pas d'espace entre le nom de la fonction et les parenthèses des arguments. Il n'y a pas d'espace entre la parenthèse fermante et l'accolade.

Voici un exemple d'une déclaration permise d'une fonction de classe :

/**
* Bloc de documentation
*/
public function bar()
{
    // contenu de la fonction
    // qui doit être indenté avec 4 espaces
}
In cases where the argument list exceeds the maximum line length, you may introduce line breaks. Additional arguments to the function or method must be indented one additional level beyond the function or method declaration. A line break should then occur before the closing argument paren, which should then be placed on the same line as the opening brace of the function or method with one space separating the two, and at the same indentation level as the function or method declaration. The following is an example of one such situation:

Au cas ou la liste des arguments dépasse le maximum de caractères authorisés par ligne, vous devez ajouter un saut de ligne. Les arguments additionnel seront simplement indentés d'une unité pour chaque ligne suivante.

Il faudra ajouté un retour après le dernier argument, fermer la parenthèse, ajouter un espace et ouvrir une accolade sur la même ligne.

/**
* Documentation Block Here
*/
public function bar($arg1, $arg2, $arg3,
    $arg4, $arg5, $arg6
) {
    // all contents of function
    // must be indented four spaces
}
Le passage par référence est permis uniquement dans la déclaration de la fonction :

/**
* Bloc de documentation
*/
public function bar(&$baz)
{
    // all contents of function
    // must be indented four spaces
}
L'appel par référence est interdit.

La valeur de retour ne doit pas être entourée de parenthèses. Ceci peut gêner à la lecture et peut aussi casser le code si une méthode est modifiée plus tard pour retourner par référence.

/**
* INCORRECT
*/
public function bar()
{
    return($this->bar);
}

/**
* CORRECT
*/
public function bar()
{
    return $this->bar;
}    
Usage de fonctions et méthodes

Les arguments d'une fonction sont séparés par un espace après la virgule de délimitation. Voici un exemple d'un appel de fonction qui prend trois arguments :

threeArguments(1, 2, 3);
L'appel par référence est interdit. Référez vous à la section sur la déclaration de fonctions pour la méthode correcte de passage des argument par référence.

Pour les fonctions dont les arguments peuvent être des tableaux, l'appel à la fonction doit inclure la construction "array" et peut être divisé en plusieurs ligne pour améliorer la lecture. Dans ces cas, les standards d'écriture de tableaux s'appliquent aussi :

threeArguments(array(1, 2, 3), 2, 3);

threeArguments(array(1, 2, 3, 'Zend', 'Studio',
                     $a, $b, $c,
                     56.44, $d, 500), 2, 3);

threeArguments(array(
    1, 2, 3, 'Zend', 'Studio',
    $a, $b, $c,
    56.44, $d, 500
), 2, 3);
Structure de contrôle

If / Else / Elseif

Les structure de contrôles basées sur les constructions if et elseif doivent avoir un seul espace avant la parenthèse ouvrante de la condition, et un seul espace après la parenthèse fermante.

Pour la condition entre les parenthèses, les opérateurs doivent être séparés par des espaces pour une meilleure lisibilité. Les parenthèses internes sont conseillées pour améliorer le regroupement logique de longues conditions.

L'accolade ouvrante est écrite sur la même ligne que la condition. L'accolade fermante est toujours écrite sur sa propre ligne. Tout contenu présent à l'intérieur des accolades doit être indenté par 4 espaces.

if ($a != 2) {
    $a = 2;
}       
If the conditional statement causes the line length to exceed the maximum line length and has several clauses, you may break the conditional into multiple lines. In such a case, break the line prior to a logic operator, and pad the line such that it aligns under the first character of the conditional clause. The closing paren in the conditional will then be placed on a line with the opening brace, with one space separating the two, at an indentation level equivalent to the opening control statement.

Si la condition dépasse le nombre maximum de caractères authorisés, on aoutera un retour avant chaque opérateur logique.

Dans ce cas, chaque ligne successive doit être remplie par des espaces pour que opérateurs logiques soient alignés. On fermera la condition sur une nouvelle ligne au même niveau que le début de la condition, suivi d'un espace et de l'accolade d'ouverture.

if (($a == $b)
    && ($b == $c)
    || (Foo::CONST == $d)
) {
    $a = $d;
}
Pour les instruction "if" qui incluent "elseif" ou "else", les conventions de formatage sont similaires à celles de la construction "if". Les exemples suivants montrent le formatage approprié pour les structures "if" avec "else" et/ou les constructions "elseif" :

if ($a != 2) {
    $a = 2;
} else {
    $a = 7;
}

if ($a != 2) {
    $a = 2;
} elseif ($a == 3) {
    $a = 4;
} else {
    $a = 7;
}

if (($a == $b)
    && ($b == $c)
    || (Foo::CONST == $d)
) {
    $a = $d;
} elseif (($a != $b)
          || ($b != $c)
) {
    $a = $c;
} else {
    $a = $b;
} 
PHP permet que ces instructions soient écrites sans accolades dans certaines circonstances.

La convention de codage ne fait pas de différentiation et toutes les instructions "if", "elseif" et "else" doivent utiliser des accolades.
Switch

Les instructions de contrôle avec "switch" ne doivent avoir qu'un seul espace avant la parenthèse ouvrante de l'instruction conditionnelle, et aussi un seul espace après la parenthèse fermante.

Tout le contenu à l'intérieur de l'instruction "switch" doit être indenté avec 4 espaces. Le contenu sous chaque "case" doit être indenté avec encore 4 espaces supplémentaires.

switch ($numPeople) {
    case 1:
        break;
         
    case 2:
        break;
         
    default:
        break;
}
La construction default ne doit jamais être oubliée dans une instruction switch.

NOTE : Il est parfois pratique d'écrire une clause case qui passe à travers le case suivant en omettant l'inclusion de break ou return. Pour distinguer ce cas d'un bug, toute clause case ne contenant pas break ou return doit contenir le commentaire "// break intentionally omitted".

Documentation intégrée

Format de la documentation

Tous les blocs de documentation ("docblocks") doivent être compatible avec le format phpDocumentor. La description du format phpDocumentor n'est pas du ressort de ce document. Pour plus d'information, visitez » http://phpdoc.org/

Tous les fichiers de code source doivent contenir un docblock du fichier, en haut de chaque fichier.

Ci-dessous vous trouverez des exemples de tels docblocs.

Fichiers

Chaque fichier qui contient du code PHP doit avoir un bloc d'entête en haut du fichier qui contient au minimum ces balises phpDocumentor :

/**
* Description courte du fichier
*
* Description longue du fichier s'il y en a une
* 
* @author Jean Némarre <j.nemarre@divtec.ch>
* @copyright  Copyright (c) 2015 DIVTEC, Porrentruy, CH (http://www.divtec.ch)
* @version    1.0.1
*/
Version automatique :

* @version    $Id:$
Fonctions

Chaque fonction, méthode, doit avoir un docblock contenant au minimum :

Une description de la fonction
Tous les arguments
Toutes les valeurs de retour possibles
 

/**
* Retourne le nom et l'âge passés en paramètres 
*
* @param	string        nom de la personne
* @param    integer       age de la personne
* @return   string|null   Chaine contenant le nom et l'âge de la personne ou null si pas d'age
*/
function PersonneNomAge($nom, $age)
{
    if ($age) {
        return $nom . " " . $age . " ans";
    }
    return null;
}