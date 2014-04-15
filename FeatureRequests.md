**Sven**:
> 1. Einfache Möglichkeit, FireTag auf "off" (private) zu stellen, d.h. keine Kommunikation mit PIMO und natürlich auch keine Vorschläge und auch keine Annotationen! Im Falle von Offline, dies auch deutlich(!!!) sichtbar machen, z.b. durch einen dunkelgrauen Hintergrund der Sidebar. Der User soll nicht AUS VERSEHEN, die Sidebar ausgeschaltet haben/lassen.
> 2. Außerdem: Wann immer die Sidebar NICHT SICHTBAR ist, soll auch die Kommunikation mit der PIMO verhindert werden. Das macht das Privacy-Handling deutlich und einfacher.
> 3. Button in Sidebar zum Aufrufen der Options (statt aufwendig über Add-ons/extensions/FireTag/Einstellungen gehen zu müssen)

* Main-Windows : fixed in https://github.com/wagnerand/FireTag/commit/1b1086d974b66e7a3d17f2ba172449f2b7c7f66e
* Tb-Compose-Window: fixed in https://github.com/wagnerand/FireTag/commit/9ac0651da8e5b561454a524c8c1625f81081c665

***

**Heiko**:
<del>
> Für die Suggestions AUCH DAS SUBJECT (und den Body) zum Pimo Server schicken.
</del>
Ist bereits implementiert.
> Den Sender und die Recipients in der Sidebar anzeigen (diejenigen, die in der Pimo bekannt sind).

Warten auf API-Methode...

***

**Heiko**:
> teilweise Schwierigkeiten mit message-ids (Prozentzeichen in der message-id). 
> Beispiel: Message-ID: <CF2CEECC.8FBA%jorgen.nilsson@ltu.se>
> Die Email wird versucht, zu Annotieren, das Rebirth klappt dabei nur halb (Thing wird erzeugt, aber keine GroundingOccurrence), und firetag zeigt nach der Annotation auch nix an. --> Zum Reproduzieren: Emails von Jörgen (Heiko fragen).

Server-Problem, Sven weiß Bescheid.

***

**Heiko**:
> Inferred concepts: einfach auflisten aller Annotationen des Threads
 * aktuell: Inferred concepts schlägt concepts vor, wenn sie in allen anderen emails des Threads vorkommen
 * Lösungsvorschlag: bis auf weiteres einfach alle Konzepte im Thread einsammeln und vorschlagen. ist für die aktuellen Use Cases (wenig Annotationen, Annotation aufwändig, daher hat die einzelne eine Aussagekraft, also wiederverwenden) eher geeignet als ein overflow an vorschlägen. Wenn das mal unser Problem wird, köönnen wir das separat angehen.
 * Weiteres Bsp: Reply zu einer E-mail -> da sollte bei inferred Concepts dann auch mind. die Konzepte der Vorgängermail kommen, mit obigem Lösungsvorschlag passt das.
 * ursprüngliche Idee: in einem Thread können unterschiedliche Themen auftauchen, daher sollten nicht alle Themen vorgeschlagen werden, wenn sie (nur einmal) irgendwo im Thread vorkommen.
 * Nachteil: in einen Thread reinspringen und annotieren hilft nicht viel, die anderen emails müssen da manuell auf den stand gebracht werden. Selbst ein Reply, erhält nicht die Konzeptvorschläge des Vorgängers (bspw. Tasks) wenn viele replys eintreffen spoilen die mir die Vorschläge

Warten auf API-Methode...
 * btw.: dann auch gerade im Compose-Window das Inferred-Concepts überprüfen für den Fall eines Reply auf eine bereits annotierte E-Mail: dann sollte dort auch die annotierten Konzepte der Vorgängermail/Threads als Inferred Concepts auftauchen. Tut es z.Z.nicht.
***

**Heiko**:
> Option in Filter: do not show finished Tasks

Warten auf API-Methide...

***

**Heiko**:
>* email2task
 * easily create a task from an email: one click (one button): take the email's subject (without Re etc.) as label, the body as wikiText; create the task & annotate the email as usual

**Andreas**:
>Ich weiß nicht, ob das in die Zuständigkeit von FireTag fällt.
**Heiko**:
>Dafür müssen wir eine API-Funktion zur Verfügung stellen. Man bräuchte nur den Button.

Warten auf API-Methode...

