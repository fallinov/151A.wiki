        <h2>Vue d'ensemble</h2>
        <h3> Portée</h3>
      <p> Ce document fournit les lignes directrices pour le formatage de code et la documentation pour les contributeurs individuels et les équipes contributrices aux projets PHP de la DIVTEC. </p>
      <p>Les sujets traités dans les conventions de codage sont :</p>
      <ul>
          <li>Formatage des fichiers PHP</li>
        <li>Conventions de nommage</li>
        <li>Style de code</li>
      </ul>
      <h3>Buts</h3>
      <p> De bonnes conventions de codage sont importantes dans tout projet de développement, et plus particulièrement lorsque plusieurs développeurs travaillent en même temps sur le projet. Avoir ces conventions permet de s'assurer que le code est de haute qualité, peu buggé et facilement maintenu.</p>
        <h2>Formatage des fichiers PHP</h2>
      <h3> Général</h3>
      <p>Pour les fichiers contenant uniquement du code PHP, la balise de fermeture (&quot;?&gt;&quot;) n'est jamais permise. Elle n'est pas requise par PHP. Ne pas l'inclure permet de se prémunir des problèmes liés à l'injection accidentelle d'espaces blancs dans la sortie.</p>
      <h3>Indentation</h3>
      <p>Utilisez une indentation de 4 espaces, sans tabulations.</p>
      <h3>Longueur maximum d'une ligne</h3>
      <p>La longueur souhaitée d'une ligne est de 80 caractères, c'est-à-dire que les développeurs devraient avoir pour but de ne pas dépasser les 80 caractères pour des raisons pratiques. Cependant, des lignes plus longues sont acceptables.</p>
      <p>La longueur maximum de toute ligne de code PHP est de 120 caractères.</p>
      <h3>Terminaison de lignes</h3>
      <p>La terminaison de ligne est la terminaison standard pour les fichier textes UNIX. Les lignes doit finir seulement avec un &quot;linefeed&quot; (LF). Les linefeeds sont représentés comme 10 en ordinal, ou 0x0A en hexadécimal.</p>
      <p>Note : N'utilisez pas de retour chariots (CR) comme le font les Macintosh (0x0D) ou de combinaison retour chariot/linefeed (CRLF) comme le font les ordinateurs sous Windows (0x0D, 0x0A).</p>
      <h3>Noms de fichiers</h3>
      <p> Pour tous les  fichiers, seuls des caractères alphanumériques, tirets bas et tirets demi-cadratin (&quot;-&quot;) sont autorisés. Les espaces et les caractères spéciaux sont interdits.      </p>
      <p>Note : L'utilisation de la &quot;notationCamel&quot; est réservée aux fichier décrivant des Class, objets.</p>
      <p>Tout fichier contenant du code PHP doit se terminer par l'extension &quot;.php&quot;. Ces exemples montrent des noms de fichiers acceptables :</p>
      <pre>
personnes.php
personnes_ajout.php
personnes-ajout.php 
personnesAjout.php</pre>
      <h3>Fonctions et méthodes</h3>
      <p> Les noms de fonctions ne peuvent contenir que des caractères alphanumériques. Les tirets bas (&quot;_&quot;) ne sont pas permis. Les nombres sont autorisés mais déconseillés.</p>
      