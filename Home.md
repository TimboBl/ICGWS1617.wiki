# Welcome to the ICGWS1617 Wiki!

## HowTo: Vermeiden von Staus und Merge-Errors auf der A9 Richtung Git Repository 
<ol>
<li>
###Fetch and merge changes from the remote
<p>In der Shell mit $ git fetch und $ git merge ~branchname~</p>
</li>
<li>
###Create a branch to work on a new project feature
<p>Branche(s?) anzeigen lassen: $ git branch
Einen neuen branch erstellen: $ git branch ~sinnvoller branchname~
Branch wechseln: $ git checkout ~branchname~
Branch mit dem aktuellen branch mergen: $ git merge ~branchname~
Branch löschen: $ git branch -d ~branchname~</p>
</li>
<li>
###Develop the feature on your branch and commit your work
<p>Commiten: $ git commit -m "~sinnvolle Nachricht~"
Richtig Zucker wäre es, wenn ihr euch eure Projekte so wählt, das eure commit messages nicht länger als 50 Zeichen sind (Sonst ist das cancer für Leute, die die Shell benutzen). Danke im Vorraus.</p>
</li>
<li>
###Fetch and merge from the remote again (in case new commits were made while you were working)
<p>Siehe 1.</p>
</li>
<li>
###Push your branch up to the remote for review
<p>Pushen: $ git push
Status überprüfen: $ git status</p>
</li>




+++++++  

Hier einmal ganz kurz zur Arbeit mit Git!
Jedes Gruppenmitglied macht bitte seinen eigenen Branch für seine Änderungen. Bevor man diese Änderungen merged, committed man sie auf den eigenen Branch, pullt dann den remote und merged erst dann! So vermeidet man, dass Code zerschossen wird und, dass es zu riesiger Verwirrung und/oder viel Arbeit für einzelene kommt.
