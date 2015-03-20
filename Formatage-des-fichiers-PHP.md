# Formatage des fichiers PHP

##  Général

Pour les fichiers contenant uniquement du code PHP, la balise de fermeture (&quot;?&gt;&quot;) n'est jamais permise. Elle n'est pas requise par PHP. Ne pas l'inclure permet de se prémunir des problèmes liés à l'injection accidentelle d'espaces blancs dans la sortie.

## Indentation

Utilisez une indentation de 4 espaces, sans tabulations.

## Longueur maximum d'une ligne

La longueur souhaitée d'une ligne est de 80 caractères, c'est-à-dire que les développeurs devraient avoir pour but de ne pas dépasser les 80 caractères pour des raisons pratiques. Cependant, des lignes plus longues sont acceptables.

La longueur maximum de toute ligne de code PHP est de 120 caractères.

## Terminaison de lignes

La terminaison de ligne est la terminaison standard pour les fichier textes UNIX. Les lignes doit finir seulement avec un &quot;linefeed&quot; (LF). Les linefeeds sont représentés comme 10 en ordinal, ou 0x0A en hexadécimal.

Note : N'utilisez pas de retour chariots (CR) comme le font les Macintosh (0x0D) ou de combinaison retour chariot/linefeed (CRLF) comme le font les ordinateurs sous Windows (0x0D, 0x0A).

## Noms de fichiers

Pour tous les  fichiers, seuls des caractères alphanumériques, tirets bas et tirets demi-cadratin (&quot;-&quot;) sont autorisés. Les espaces et les caractères spéciaux sont interdits.      

Note : L'utilisation de la &quot;notationCamel&quot; est réservée aux fichier décrivant des Class, objets.

Tout fichier contenant du code PHP doit se terminer par l'extension &quot;.php&quot;. Ces exemples montrent des noms de fichiers acceptables : 

<pre>personnes.php
personnes_ajout.php
personnes-ajout.php 
personnesAjout.php</pre>

## Fonctions et méthodes

Les noms de fonctions ne peuvent contenir que des caractères alphanumériques. Les tirets bas (&quot;_&quot;) ne sont pas permis. Les nombres sont autorisés mais déconseillés.

Les noms de fonctions doivent toujours commencer avec une lettre en minuscule. Quand un nom de fonction est composé de plus d'un seul mot, la première lettre de chaque mot doit être mise en majuscule. C'est ce que l'on appelle communément la &quot;notationCamel&quot;.

La clarté est conseillée. Le nom des fonctions devrait être aussi explicite que possible, c'est un gage de compréhension du code.

Voici des exemples de noms acceptables pour des fonctions :
<pre>validerFormulaire()
afficherProduit()
supprimerPersonne()        </pre>

## Variables

Les noms de variables ne peuvent contenir que des caractères alphanumériques. Les tirets bas ne sont pas permis. Les nombres sont autorisés mais déconseillés.

Tout comme les noms de fonction (cf la section ci-dessus), les noms de variables doivent toujours commencer par un caractère en minuscule et suivre la convention de capitalisation de la &quot;notationCamel&quot;.

La clarté est conseillée. Les variables devraient toujours être aussi claires que pratiques. Des noms de variables comme &quot;$i&quot; et &quot;$n&quot; sont déconseillé pour tout autre usage que les petites boucles. Si une boucle contient plus de 20 lignes de code, les variables pour les indices doivent avoir des noms descriptifs.

## Constantes

Les constantes peuvent contenir des caractères alphanumériques et des tirets bas. Les nombres sont autorisés.

Les constantes doivent toujours être en majuscule, cependant les mots pouvant les composer doivent être séparés par des tiret-bats (&quot;_&quot;).

Par exemple, UTILISATEUR_NOM est permis mais UTILISATEURNOM ne l'est pas.