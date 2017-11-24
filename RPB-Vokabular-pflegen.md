Die Schlagwort-Systematiken der Rheinland-Pfälzischen Bibliographie liegen unter https://github.com/hbz/lobid-vocabs/tree/master/rpb. Dort sind die Dateien **rpb.ttl** (Systematik der Rheinland-Pfälzischen Bibliographie) und **rpb2.ttl** (RPB-Sachgruppen und Zusätze) abgelegt.

Um die Dateien bearbeiten zu können, wird ein Nutzerkonto bei https://github.com benötigt. Legen Sie dort ein kostenloses Benutzerkonto an (mit dem kostenpflichtigen Konto könnten Sie Daten dort speichern, die nicht von jedem einsehbar sind). Es empfiehlt sich einen kurzen Nickname zu nutzen.
Programme werden auf GitHub in sogenannten "Repositories" gespeichert. Dort gibt es einen master-branch, der den Zustand der aktuell laufenden Anwendung bzw. der Systematik darstellt, wie sie die Nutzer sehen sollen. Da sich jedoch auch immer mal Fehler einschleichen können, arbeitet man mit anderen Branches, die zu Beginn 1-zu-1-Kopien des Master-Branch sind. Wenn die Änderungen vollzogen sind, stellt man eine Anfrage an einen Kollegen, einen sogenannten "pull request". Zu Beginn möchten wir dies auch so handhaben, später können LBZ-Mitarbeiter dann das Vokabular auch selbst pflegen. Im folgenden werden die Schritte anhand des aktuellen Jira-Tickets gezeigt. 

Zuerst wird ein Branch angelegt.
[[https://github.com/ChristophEwertowski/imagesForWiki/blob/master/branchAnlegen.png]]
Hierzu den Branch-Reiter öffnen und den Namen des neuen Branches eingeben (z.B. Ticket-Nr.) und "Create branch from master" auswählen. Die Datei rpb.ttl im Ordner auswählen.

[[https://github.com/ChristophEwertowski/imagesForWiki/blob/master/notationFehlt.png]]
In der Datei rpb.ttl fehlt die Notation "582010" mit dem Schlagwort "Klimaschutz". Es muss also ein neuer Eintrag angelegt werden. Als Vorlage kann man sich die anderen Einträge zum Beispiel nehmen. Der Eintrag müsste also folgendermaßen aussehen:
```
<http://purl.org/lobid/rpb#n582010>
    a skos:Concept ;
    skos:broader <http://purl.org/lobid/rpb#n580000> ;
    skos:notation "rpb582010" ;
    skos:prefLabel "Klimaschutz"@de .
```
Die erste URL verweist auf den Eintrag für die Notation auf der Seite, auf der die Systematik hinterlegt ist. Sollte der Ort der Systematik sich verändern, kann der Verweis angepasst werden.
Diese URL beschreibt ein `skos:Concept`; ein `Concept`, dessen Bedeutung von `skos` definiert wird. Mit SKOS, oder dem Simple Knowledge Organisation System lassen sich Vokabulare, Theasauri oder Klassifikationen maschinenlesbar beschreiben. Die Definition lässt sich nachschlagen, indem man an die Auflösung des Prefix `skos:` `Concept` anhängt. Die Prefixe werden zu Beginn der Datei definiert. Die URL ist also http://www.w3.org/2004/02/skos/core#Concept. 
Die Bedeutung dieses Abschnittes lässt sich wie folgt "übersetzen": Die URL beschreibt eine Idee, die "Klimaschutz"  in deutscher Sprache genannt und durch eine Notation ausgedrückt wird sowie eine übergeordnete Idee hat. Die übergeordnete Idee (`skos:broader`), wird bei `http://purl.org/lobid/rpb#n580000` beschrieben.
```
<http://purl.org/lobid/rpb#n582000>
    a skos:Concept ;
    skos:broader <http://purl.org/lobid/rpb#n580000> ;
    skos:narrower <http://purl.org/lobid/rpb#n582020>, <http://purl.org/lobid/rpb#n582030>, <http://purl.org/lobid/rpb#n582040>, <http://purl.org/lobid/rpb#n582050>, <http://purl.org/lobid/rpb#n582060>, <http://purl.org/lobid/rpb#n582070> ;
    skos:notation "rpb582000" ;
    skos:prefLabel "Umweltschutz"@de .
```
Wie hier zu sehen ist, handelt es sich um die Notation, die mit "Umweltschutz" benannt wird. Wenn "Klimaschutz" ein Teil von "Umweltschutz" ist, sollte es auch ausgedrückt werden. Dazu `<http://purl.org/lobid/rpb#n582010>` `skos:narrower` hinzufügen.

## Bearbeitung
Am einfachsten kann die Datei durch Klick auf den Stift bearbeitet werden. Verpflichtend muss eine Überschrift für die Änderung eingegeben werden. 
Da die Datei jedoch schon ziemlich lang ist, ist die Bearbeitung auf der Seite recht mühsam. Im Folgenden deswegen einige Tastaturkommandos, die im Terminal ausgeführt werden können. Damit können die Dateien lokal auf dem Rechner bearbeitet werden. 

1. (Einmalig) Das Programm Git installieren (https://git-scm.com/downloads). Einen neuen Ordner anlegen. Mithilfe von `cd PfadXY` in den Ordner navigieren und mit `git init` ein lokales Repositorium erstellen. `git clone https://github.com/hbz/lobid-vocabs.git`, um das Repositorium zu kopieren.
2. `git checkout -b Branchname` um einen neuen Branch zu erstellen. Mit einem Editor die Datei rpb.ttl verändern und speichern. Die Änderungen gegenüber der vorherigen Datei können mit `git diff` eingesehen werden.
3. `git add PfadXY/rpb.ttl`, um die Änderung vorzumerken. `git commit` ausführen, um die Änderung lokal zu speichern. (Mit `git status` können die veränderten Dateien angesehen werden.)
4. Beim ersten Mal die Änderungen mit `git push -u origin Branchname` ins Repositorium verschieben. `-u` erstellt die Verbindung zum Online-Repositorium und braucht bei späteren nicht gesetzt werden.
5. Pull request öffnen und kurze Beschreibung.
[[https://github.com/ChristophEwertowski/imagesForWiki/blob/master/openPullRequest.png]] 
Auf der rechten Seite @acka47 (Adrian Pohl) oder @ChristophEwertowski zuweisen. Entweder werden sie dann mit dem master-branch gemergt, also die Änderungen übertragen oder es werden Fragen gestellt bzw. auf Fehler hingewiesen.

