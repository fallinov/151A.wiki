    <h2>Vue d'ensemble</h2>

    <h3>Portée</h3>

    <p>Ce document fournit les lignes directrices pour le formatage de code et
    la documentation pour les contributeurs individuels et les équipes
    contributrices aux projets PHP de la DIVTEC.</p>

    <p>Les sujets traités dans les conventions de codage sont :</p>

    <ul>
        <li>Formatage des fichiers PHP</li>

        <li>Conventions de nommage</li>

        <li>Style de code</li>
    </ul>

    <h3>Buts</h3>

    <p>De bonnes conventions de codage sont importantes dans tout projet de
    développement, et plus particulièrement lorsque plusieurs développeurs
    travaillent en même temps sur le projet. Avoir ces conventions permet de
    s'assurer que le code est de haute qualité, peu buggé et facilement
    maintenu.</p>

    <h2>Formatage des fichiers PHP</h2>

    <h3>Général</h3>

    <p>Pour les fichiers contenant uniquement du code PHP, la balise de
    fermeture (&quot;?&gt;&quot;) n'est jamais permise. Elle n'est pas requise
    par PHP. Ne pas l'inclure permet de se prémunir des problèmes liés à
    l'injection accidentelle d'espaces blancs dans la sortie.</p>

    <h3>Indentation</h3>

    <p>Utilisez une indentation de 4 espaces, sans tabulations.</p>

    <h3>Longueur maximum d'une ligne</h3>

    <p>La longueur souhaitée d'une ligne est de 80 caractères, c'est-à-dire que
    les développeurs devraient avoir pour but de ne pas dépasser les 80
    caractères pour des raisons pratiques. Cependant, des lignes plus longues
    sont acceptables.</p>

    <p>La longueur maximum de toute ligne de code PHP est de 120
    caractères.</p>

    <h3>Terminaison de lignes</h3>

    <p>La terminaison de ligne est la terminaison standard pour les fichier
    textes UNIX. Les lignes doit finir seulement avec un &quot;linefeed&quot;
    (LF). Les linefeeds sont représentés comme 10 en ordinal, ou 0x0A en
    hexadécimal.</p>

    <p>Note : N'utilisez pas de retour chariots (CR) comme le font les
    Macintosh (0x0D) ou de combinaison retour chariot/linefeed (CRLF) comme le
    font les ordinateurs sous Windows (0x0D, 0x0A).</p>

    <h3>Noms de fichiers</h3>

    <p>Pour tous les fichiers, seuls des caractères alphanumériques, tirets bas
    et tirets demi-cadratin (&quot;-&quot;) sont autorisés. Les espaces et les
    caractères spéciaux sont interdits.</p>

    <p>Note : L'utilisation de la &quot;notationCamel&quot; est réservée aux
    fichier décrivant des Class, objets.</p>

    <p>Tout fichier contenant du code PHP doit se terminer par l'extension
    &quot;.php&quot;. Ces exemples montrent des noms de fichiers acceptables
    :</p>
    <pre>
personnes.php
personnes_ajout.php
personnes-ajout.php 
personnesAjout.php
</pre>

    <h3>Fonctions et méthodes</h3>

    <p>Les noms de fonctions ne peuvent contenir que des caractères
    alphanumériques. Les tirets bas (&quot;_&quot;) ne sont pas permis. Les
    nombres sont autorisés mais déconseillés.</p>

    <p>Les noms de fonctions doivent toujours commencer avec une lettre en
    minuscule. Quand un nom de fonction est composé de plus d'un seul mot, la
    première lettre de chaque mot doit être mise en majuscule. C'est ce que
    l'on appelle communément la &quot;notationCamel&quot;.</p>

    <p>La clarté est conseillée. Le nom des fonctions devrait être aussi
    explicite que possible, c'est un gage de compréhension du code.</p>

    <p>Voici des exemples de noms acceptables pour des fonctions :</p>
    <pre>
validerFormulaire()
afficherProduit()
supprimerPersonne()        
</pre>

    <h3>Variables</h3>

    <p>Les noms de variables ne peuvent contenir que des caractères
    alphanumériques. Les tirets bas ne sont pas permis. Les nombres sont
    autorisés mais déconseillés.</p>

    <p>Tout comme les noms de fonction (cf la section ci-dessus), les noms de
    variables doivent toujours commencer par un caractère en minuscule et
    suivre la convention de capitalisation de la &quot;notationCamel&quot;.</p>

    <p>La clarté est conseillée. Les variables devraient toujours être aussi
    claires que pratiques. Des noms de variables comme &quot;$i&quot; et
    &quot;$n&quot; sont déconseillé pour tout autre usage que les petites
    boucles. Si une boucle contient plus de 20 lignes de code, les variables
    pour les indices doivent avoir des noms descriptifs.</p>

    <h3>Constantes</h3>

    <p>Les constantes peuvent contenir des caractères alphanumériques et des
    tirets bas. Les nombres sont autorisés.</p>

    <p>Les constantes doivent toujours être en majuscule, cependant les mots
    pouvant les composer doivent être séparés par des tiret-bats
    (&quot;_&quot;).</p>

    <p>Par exemple, UTILISATEUR_NOM est permis mais UTILISATEURNOM ne l'est
    pas.</p>

    <h2>Style de codage</h2>

    <h3>Démarcation du code PHP</h3>

    <p>Les codes PHP doivent toujours être délimités dans la forme complète,
    par les balises PHP standards :</p>
    <pre>
&lt;?php    ?&gt;
</pre>

    <p>Les balises courtes d'ouvertures (&quot;&lt;?&quot;) ne sont pas
    autorisées. Pour les fichiers ne contenant que du code PHP, la balise de
    fermeture doit toujours être omise (Voir Général).</p>

    <h3>Chaînes de caractères</h3>

    <h4>Chaînes littérales</h4>

    <p>Lorsqu'une chaîne est littérale (c'est-à-dire qu'elle ne contient pas de
    substitution de variables), l'apostrophe ou guillemet simple doit être
    utilisé pour démarquer la chaîne :</p>
    <pre>
$a = 'Exemple de chaîne de caractères';
</pre>

    <h4>Chaînes de caractères littérales avec apostrophes</h4>

    <p>Lorsque qu'une chaîne littérale contient des apostrophes, il est permis
    de les démarquer en utilisant les guillemets doubles. Ceci est
    particulièrement conseillé pour les requêtes SQL :</p>
    <pre>
$sql = &quot;SELECT `id`, `name` from `people` &quot;
     . &quot;WHERE `name`='Eric' OR `name`='Caroline'&quot;;
</pre>

    <p>La syntaxe ci-dessus est préférée à l'échappement des apostrophes car
    elle est plus facile à lire.</p>

    <h4>Substitution de variables</h4>

    <p>La substitution des variables est permise en utilisant une de ces deux
    formes :</p>
    <pre>
$greeting = &quot;Bonjour $name, bienvenue !&quot;;
           
$greeting = &quot;Bonjour {$name}, bienvenue !&quot;;
</pre>

    <p>Pour des raisons d'uniformité, cette forme n'est pas permise :</p>
    <pre>
$greeting = &quot;Bonjour ${name}, bienvenue !&quot;;
</pre>

    <h4>Concaténation de chaînes</h4>

    <p>Les chaînes peuvent êtres concaténées en utilisant l'opérateur
    &quot;.&quot;. Un espace doit toujours être ajouté avant, et après cet
    opérateur, cela permet d'améliorer la lisibilité :</p>
    <pre>
$company = 'Zend' . ' ' . 'Technologies';
</pre>

    <p>Lors de la concaténation de chaînes avec l'opérateur &quot;.&quot;, il
    est permis de couper le segment en plusieurs lignes pour améliorer la
    lisibilité. Dans ces cas, chaque nouvelle ligne doit être remplie avec des
    espaces, de façon à aligner le &quot;.&quot; sous l'opérateur &quot;=&quot;
    :</p>
    <pre>
$sql = &quot;SELECT `id`, `name` FROM `people` &quot;
     . &quot;WHERE `name` = 'Caroline' &quot;
     . &quot;ORDER BY `name` ASC &quot;;        
</pre>

    <h3>Tableaux</h3>

    <h4>Tableaux indexés numériquement</h4>

    <p>L'utilisation d'indices négatifs n'est pas permise.</p>

    <p>Un tableau indexé peut commencer avec n'importe quel nombre positif,
    cependant cette méthode est déconseillée. Il est conseillé de commencer
    l'indexation à 0.</p>

    <p>Lors de la déclaration de tableaux indexés avec la construction array,
    un espace doit être ajouté après chaque virgule délimitante, pour améliorer
    la lisibilité :</p>
    <pre>
$sampleArray = array(1, 2, 3, 'Jean', 'Némarre');
</pre>

    <p>Il est aussi permis de déclarer des tableaux indexés sur plusieurs
    lignes en utilisant la construction array. Dans ce cas, chaque nouvelle
    ligne doit être remplie par des espaces jusqu'à ce que cette ligne
    s'aligne, comme il est montré dans l'exemple suivant :</p>
    <pre>
$sampleArray = array(1, 2, 3, 'Jean', 'Némarre',
                     $a, $b, $c,
                     56.44, $d, 500);
</pre>

    <p>Autre solutions, commencer sur la première igne et indenter les lignes
    suivantes d'un niveau puis terminer la déclarariont au même niveau avec
    &quot;);&quot;.</p>
    <pre>
$sampleArray = array(1, 2, 3, 'Jean', 'Némarre',
    $a, $b, $c,
    56.44, $d, 500,
);
</pre>

    <p>Lorsque qu'on utilise cette déclaration, nous encourageons l'utilisation
    d'une &quot;virgule de fuite&quot; pour le dernier élément du tableau. Cela
    facillite l'ajout de nouvelles valeurs et évites les erreurs d'oubli de
    virgule.</p>

    <h4>Tableaux associatifs</h4>

    <p>Lorsque de la déclaration de tableaux associatifs avec la construction
    array, il est conseillé de séparer la définition sur plusieurs lignes. Dans
    ce cas, chaque ligne successive doit être remplie par des espaces pour que
    les clés et les valeurs soient alignées :</p>
    <pre>
$sampleArray = array('firstKey'  =&gt; 'firstValue',
                     'secondKey' =&gt; 'secondValue');
</pre>

    <p>Alternative avec &quot;virgule de fuite&quot; :<br></p>
    <pre>
$sampleArray = array(
    'firstKey'  =&gt; 'firstValue',
    'secondKey' =&gt; 'secondValue',
);
</pre>

    <h3>Fonctions et méthodes</h3>

    <h4>Déclaration de fonctions et de méthodes</h4>

    <p>L'accolade ouvrante est toujours écrite sous le nom de la fonction. Il
    n'y a pas d'espace entre le nom de la fonction et les parenthèses des
    arguments. Il n'y a pas d'espace entre la parenthèse fermante et
    l'accolade.</p>

    <p>Voici un exemple d'une déclaration permise d'une fonction de classe
    :</p>
    <pre>
/**<br>* Bloc de documentation<br>*/<br>public function bar()<br>{<br>    // contenu de la fonction<br>    // qui doit être indenté avec 4 espaces<br>}<br>
</pre>

    <p>In cases where the argument list exceeds the maximum line length, you
    may introduce line breaks. Additional arguments to the function or method
    must be indented one additional level beyond the function or method
    declaration. A line break should then occur before the closing argument
    paren, which should then be placed on the same line as the opening brace of
    the function or method with one space separating the two, and at the same
    indentation level as the function or method declaration. The following is
    an example of one such situation:</p>

    <p>Au cas ou la liste des arguments dépasse le maximum de caractères
    authorisés par ligne, vous devez ajouter un saut de ligne. Les arguments
    additionnel seront simplement indentés d'une unité pour chaque ligne
    suivante.</p>

    <p>Il faudra ajouté un retour après le dernier argument, fermer la
    parenthèse, ajouter un espace et ouvrir une accolade sur la même ligne.</p>
    <pre>
/**
* Documentation Block Here
*/
public function bar($arg1, $arg2, $arg3,
    $arg4, $arg5, $arg6
) {
    // all contents of function
    // must be indented four spaces
}
</pre>

    <p>Le passage par référence est permis uniquement dans la déclaration de la
    fonction :</p>
    <pre>
/**
* Bloc de documentation
*/
public function bar(&amp;$baz)
{
    // all contents of function
    // must be indented four spaces
}
</pre>

    <p>L'appel par référence est interdit.</p>

    <p>La valeur de retour ne doit pas être entourée de parenthèses. Ceci peut
    gêner à la lecture et peut aussi casser le code si une méthode est modifiée
    plus tard pour retourner par référence.</p>
    <pre>
/**
* INCORRECT
*/
public function bar()
{
    return($this-&gt;bar);
}

/**
* CORRECT
*/
public function bar()
{
    return $this-&gt;bar;
}    
</pre>

    <h4>Usage de fonctions et méthodes</h4>

    <p>Les arguments d'une fonction sont séparés par un espace après la virgule
    de délimitation. Voici un exemple d'un appel de fonction qui prend trois
    arguments :</p>
    <pre>
threeArguments(1, 2, 3);
</pre>

    <p>L'appel par référence est interdit. Référez vous à la section sur la
    déclaration de fonctions pour la méthode correcte de passage des argument
    par référence.</p>

    <p>Pour les fonctions dont les arguments peuvent être des tableaux, l'appel
    à la fonction doit inclure la construction &quot;array&quot; et peut être
    divisé en plusieurs ligne pour améliorer la lecture. Dans ces cas, les
    standards d'écriture de tableaux s'appliquent aussi :</p>
    <pre>
threeArguments(array(1, 2, 3), 2, 3);

threeArguments(array(1, 2, 3, 'Zend', 'Studio',
                     $a, $b, $c,
                     56.44, $d, 500), 2, 3);

threeArguments(array(
    1, 2, 3, 'Zend', 'Studio',
    $a, $b, $c,
    56.44, $d, 500
), 2, 3);
</pre>

    <h3>Structure de contrôle</h3>

    <h4>If / Else / Elseif</h4>

    <p>Les structure de contrôles basées sur les constructions if et elseif
    doivent avoir un seul espace avant la parenthèse ouvrante de la condition,
    et un seul espace après la parenthèse fermante.</p>

    <p>Pour la condition entre les parenthèses, les opérateurs doivent être
    séparés par des espaces pour une meilleure lisibilité. Les parenthèses
    internes sont conseillées pour améliorer le regroupement logique de longues
    conditions.</p>

    <p>L'accolade ouvrante est écrite sur la même ligne que la condition.
    L'accolade fermante est toujours écrite sur sa propre ligne. Tout contenu
    présent à l'intérieur des accolades doit être indenté par 4 espaces.</p>
    <pre>
if ($a != 2) {
    $a = 2;
}       
</pre>

    <p>If the conditional statement causes the line length to exceed the
    maximum line length and has several clauses, you may break the conditional
    into multiple lines. In such a case, break the line prior to a logic
    operator, and pad the line such that it aligns under the first character of
    the conditional clause. The closing paren in the conditional will then be
    placed on a line with the opening brace, with one space separating the two,
    at an indentation level equivalent to the opening control statement.</p>

    <p>Si la condition dépasse le nombre maximum de caractères authorisés, on
    aoutera un retour avant chaque opérateur logique.</p>

    <p>Dans ce cas, chaque ligne successive doit être remplie par des espaces
    pour que opérateurs logiques soient alignés. On fermera la condition sur
    une nouvelle ligne au même niveau que le début de la condition, suivi d'un
    espace et de l'accolade d'ouverture.</p>
    <pre>
if (($a == $b)
    &amp;&amp; ($b == $c)
    || (Foo::CONST == $d)
) {
    $a = $d;
}
</pre>

    <p>Pour les instruction &quot;if&quot; qui incluent &quot;elseif&quot; ou
    &quot;else&quot;, les conventions de formatage sont similaires à celles de
    la construction &quot;if&quot;. Les exemples suivants montrent le formatage
    approprié pour les structures &quot;if&quot; avec &quot;else&quot; et/ou
    les constructions &quot;elseif&quot; :</p>
    <pre>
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
    &amp;&amp; ($b == $c)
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
</pre>

    <p>PHP permet que ces instructions soient écrites sans accolades dans
    certaines circonstances.</p>

    <p>La convention de codage ne fait pas de différentiation et <strong>toutes
    les instructions &quot;if&quot;, &quot;elseif&quot; et &quot;else&quot;
    doivent utiliser des accolades</strong>.<br></p>

    <h4>Switch</h4>

    <p>Les instructions de contrôle avec &quot;switch&quot; ne doivent avoir
    qu'un seul espace avant la parenthèse ouvrante de l'instruction
    conditionnelle, et aussi un seul espace après la parenthèse fermante.</p>

    <p>Tout le contenu à l'intérieur de l'instruction &quot;switch&quot; doit
    être indenté avec 4 espaces. Le contenu sous chaque &quot;case&quot; doit
    être indenté avec encore 4 espaces supplémentaires.</p>
    <pre>
switch ($numPeople) {
    case 1:
        break;
         
    case 2:
        break;
         
    default:
        break;
}
</pre>

    <p><strong>La construction default ne doit jamais être oubliée dans une
    instruction switch.</strong></p>

    <p>NOTE : Il est parfois pratique d'écrire une clause case qui passe à
    travers le case suivant en omettant l'inclusion de break ou return. Pour
    distinguer ce cas d'un bug, toute clause case ne contenant pas break ou
    return doit contenir le commentaire &quot;// break intentionally
    omitted&quot;.</p>

    <h3>Documentation intégrée</h3>

    <h4>Format de la documentation</h4>

    <p>Tous les blocs de documentation (&quot;docblocks&quot;) doivent être
    compatible avec le format phpDocumentor. La description du format
    phpDocumentor n'est pas du ressort de ce document. Pour plus d'information,
    visitez » http://phpdoc.org/</p>

    <p>Tous les fichiers de code source doivent contenir un docblock du
    fichier, en haut de chaque fichier.</p>

    <p>Ci-dessous vous trouverez des exemples de tels docblocs.</p>

    <h4>Fichiers</h4>

    <p>Chaque fichier qui contient du code PHP doit avoir un bloc d'entête en
    haut du fichier qui contient au minimum ces balises phpDocumentor :</p>
    <pre>
/**
* Description courte du fichier
*
* Description longue du fichier s'il y en a une
* 
* @author Jean Némarre &lt;j.nemarre@divtec.ch&gt;
* @copyright  Copyright (c) 2015 DIVTEC, Porrentruy, CH (http://www.divtec.ch)
* @version    1.0.1
*/
</pre>

    <p>Version automatique :</p>
    <pre>
* @version    $Id:$
</pre>

    <h4>Fonctions</h4>

    <p>Chaque fonction, méthode, doit avoir un docblock contenant au minimum
    :</p>

    <ul>
        <li>Une description de la fonction</li>

        <li>Tous les arguments</li>

        <li>Toutes les valeurs de retour possibles</li>
    </ul>

    <p>&nbsp;</p>
    <pre>
/**
* Retourne le nom et l'âge passés en paramètres 
*
* @param    string        nom de la personne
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
</pre>