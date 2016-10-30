# Welcome to the ICGWS1617 Wiki!

## HowTo: Vermeiden von Staus und Merge-Errors auf der A9 Richtung Git Repository 
<ol>
<li>
### 1. Fetch and merge changes from the remote
In der Shell mit $ git fetch und $ git merge ~branchname~
</li>
<li>
### 2. Create a branch to work on a new project feature
Branche(s?) anzeigen lassen: $ git branch
Einen neuen branch erstellen: $ git branch ~sinnvoller branchname~
Branch wechseln: $ git checkout ~branchname~
Branch mit dem aktuellen branch mergen: $ git merge ~branchname~
Branch löschen: $ git branch -d ~branchname~
</li>
<li>
### 3. Develop the feature on your branch and commit your work
Commiten: $ git commit -m "~sinnvolle Nachricht~"
Richtig Zucker wäre es, wenn ihr euch eure Projekte so wählt, das eure commit messages nicht länger als 50 Zeichen sind (Sonst ist das cancer für Leute, die die Shell benutzen). Danke im Vorraus.
</li>
<li>
### 4. Fetch and merge from the remote again (in case new commits were made while you were working)
Siehe 1.
</li>
<li>
### 5. Push your branch up to the remote for review
Pushen: $ git push
Status überprüfen: $ git status
</li>




+++++++  

Hier einmal ganz kurz zur Arbeit mit Git!
Jedes Gruppenmitglied macht bitte seinen eigenen Branch für seine Änderungen. Bevor man diese Änderungen merged, committed man sie auf den eigenen Branch, pullt dann den remote und merged erst dann! So vermeidet man, dass Code zerschossen wird und, dass es zu riesiger Verwirrung und/oder viel Arbeit für einzelene kommt.
