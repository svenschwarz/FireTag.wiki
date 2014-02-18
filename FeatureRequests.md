**Heiko**:
> Inferred concepts: einfach auflisten aller Annotationen des Threads
  * aktuell: Inferred concepts schlägt concepts vor, wenn sie in allen anderen emails des Threads vorkommen
 * ursprüngliche Idee: in einem Thread können unterschiedliche Themen auftauchen, daher sollten nicht alle Themen vorgeschlagen werden, wenn sie (nur einmal) irgendwo im Thread vorkommen.
 * Nachteil: in einen Thread reinspringen und annotieren hilft nicht viel, die anderen emails müssen da manuell auf den stand gebracht werden. Selbst ein Reply, erhält nicht die Konzeptvorschläge des Vorgängers (bspw. Tasks)
wenn viele replys eintreffen spoilen die mir die Vorschläge
 * Lösungsvorschlag: bis auf weiteres einfach alle Konzepte im Thread einsammeln und vorschlagen. ist für die aktuellen Use Cases (wenig Annotationen, Annotation aufwändig, daher hat die einzelne eine Aussagekraft, also wiederverwenden) eher geeignet als ein overflow an vorschlägen. Wenn das mal unser Problem wird, köönnen wir das separat angehen.
 * Weiteres Bsp: Reply zu einer E-mail -> da sollte bei inferred Concepts dann auch mind. die Konzepte der Vorgängermail kommen, mit obigem Lösungsvorschlag passt das.

**Andreas**:
> Das aktuelle Verhalten wurde explizit so von Sven definiert, der Lösungsvorschlag war eine Alternative, die jedoch verworfen wurde.
Das zweite Beispiel macht aber durchaus Sinn.
**Heiko**:Prima. Wir lernen auch dazu :-). Also, wenn Zeit bitte obiges Verhalten einbauen. Danke!

**Sven**:
> Besser: Eine Methode im Pimo-Server, die das richtig macht. Die Logik würde ich aus dem Client eher raus holen wollen.
***

**Heiko**:
> Option in Filter: do not show finished Tasks

***

**Heiko**:
>* email2task
 * easily create a task from an email: one click (one button): take the email's subject (without Re etc.) as label, the body as wikiText; create the task & annotate the email as usual

**Andreas**:
>Ich weiß nicht, ob das in die Zuständigkeit von FireTag fällt.
**Heiko**:
>Dafür müssen wir eine API-Funktion zur Verfügung stellen. Man bräuchte nur den Button.

***

**Sven**:
> 1. Einfache Möglichkeit, FireTag auf "off" (private) zu stellen, d.h. keine Kommunikation mit PIMO und natürlich auch keine Vorschläge und auch keine Annotationen! Im Falle von Offline, dies auch deutlich(!!!) sichtbar machen, z.b. durch einen dunkelgrauen Hintergrund der Sidebar. Der User soll nicht AUS VERSEHEN, die Sidebar ausgeschaltet haben/lassen.
> 2. Außerdem: Wann immer die Sidebar NICHT SICHTBAR ist, soll auch die Kommunikation mit der PIMO verhindert werden. Das macht das Privacy-Handling deutlich und einfacher.
> 3. Button in Sidebar zum Aufrufen der Options (statt aufwendig über Add-ons/extensions/FireTag/Einstellungen gehen zu müssen)

***

**Heiko**:
> Für die Suggestions AUCH DAS SUBJECT (und den Body) zum Pimo Server schicken.
> Den Sender und die Recipients in der Sidebar anzeigen (diejenigen, die in der Pimo bekannt sind).

***