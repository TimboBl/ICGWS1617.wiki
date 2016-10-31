# Welcome to the ICGWS1617 Wiki!

## HowTo: Vermeiden von Staus und Merge-Errors auf der A9 Richtung Git Repository 
<ol>
<li>
<h3>Fetch and merge changes from the remote</h3>
<p>In der Shell mit $ git fetch und $ git merge ~branchname~</p>
<p>Fetch bedeutet hier, dass ihr nur die Änderungen aus dem Repo holt die online sind. Eure Änderungen werden nicht verändert! Das bedeutet, dass ihr git fetch aufrufen könnt, und alle remote changes gepullt werden aber ihr keinen commit machen müsst.
</li>
<li>
<h3>Create a branch to work on a new project feature</h3>
<p>Branche(s?) anzeigen lassen: $ git branch
Einen neuen branch erstellen: $ git branch ~sinnvoller branchname~
Branch wechseln: $ git checkout ~branchname~
Branch mit dem aktuellen branch mergen: $ git merge ~branchname~
Branch löschen: $ git branch -d ~branchname~</p>
</li>
<li>
<h3>Develop the feature on your branch and commit your work</h3>
<p>Commiten: $ git commit -m "~sinnvolle Nachricht~"
Richtig Zucker wäre es, wenn ihr euch eure Projekte so wählt, das eure commit messages nicht länger als 50 Zeichen sind (Sonst ist das cancer für Leute, die die Shell benutzen). Danke im Vorraus.</p>
</li>
<li>
<h3>Fetch and merge from the remote again (in case new commits were made while you were working)</h3>
<p>Siehe 1.</p>
</li>
<li>
<h3>Push your branch up to the remote for review</h3>
<p>Pushen: $ git push
Status überprüfen: $ git status</p>
</li>
</ol>

<h3>How To: Merge-Error beheben</h3>

<p>Git wird euch in eure Datei, durch die der Error entsteht, eine Markierung mit dem Konflikt reinschreiben. Dies hat ungefähr die Form:<br>
<<<<<<< HEAD<br>
Code aus dem Repository<br>
======<br>
Euer Code<br>
>>>>>>> ~Euer Branchname~<br>
Ihr müsst dann alle Zeichen sowie den überflüssigen Code entfernen, den Git hinzugefügt hat. Anschließend solltest ihr wieder normal pushen können. Der HEAD ist dabei der aktuellste Commit auf dem Repo!</p>

<p>
+++++++  
Hier einmal ganz kurz zur Arbeit mit Git!
Jedes Gruppenmitglied macht bitte seinen eigenen Branch für seine Änderungen. Bevor man diese Änderungen merged, committed man sie auf den eigenen Branch, pullt dann den remote und merged erst dann! So vermeidet man, dass Code zerschossen wird und, dass es zu riesiger Verwirrung und/oder viel Arbeit für einzelene kommt.
</p>