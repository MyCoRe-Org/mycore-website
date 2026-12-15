---
title: "Migration MyCoRe LTS 2026.06 nach 2026.12"
mcr_version: ['2026.12']
author: []
description: "Diese Seite fasst Systemanforderungen für die Nutzung des MyCoRe LTS 2026.12 und die Migration von Version
2026.06 zu 2026.12 zusammen."
date: "2000-01-01"
---

{{< mcr-comment >}} Publish this page by setting the date and removing icon and property 'pre' from menus.de.yaml {{< /mcr-comment >}}
<div class="alert alert-warning">
    Diese Seite ist <strong>Work in Progress</strong>. <br />
    Sie wird im Rahmen der Fertigstellung des aktuellen MyCoRe-Releases weiter ergänzt!
</div>

## Systemanforderungen MyCoRe LTS 2026.12 [TODO: UPDATE]

Für den Betrieb einer MyCoRe-Anwendung unter LTS 2026.12 sind folgende Voraussetzungen zu erfüllen:

### Betriebssystem

MyCoRe LTS 2026.12 ist auf diesen Betriebssystemen im Einsatz. Höhere Versionen sollten kein Problem darstellen.

- Open SuSE Leap 15.6 oder höher
- SuSE SLES 15.6 oder höher
- Ubuntu 24.04 LTS
- CentOS 8
- RHEL 8
- Windows 11 für Test- und Entwicklungssysteme

### Standardsoftware

Zur Arbeit mit MyCoRe LTS 2026.12 sind folgende Softwarekomponenten erforderlich bzw. empfohlen.
Diese sind alle von Drittanbietern und im Normalfall in den Distributionen enthalten.

- Java 25 (OpenJDK) (muss ggf. extern nachinstalliert werden)
- Tomcat 10.1.x bzw. Jetty 11.x (alternativ ein System mit Unterstützung von Servlet-6.0 und JakartaEE)
- SOLR 9.8.1 oder höher
- eine <a href="https://docs.jboss.org/hibernate/orm/6.5/javadocs/org/hibernate/dialect/package-summary.html">hibernate-fähige</a>
  relationale Datenbank wie PostgreSQL 16 oder höher, MySQL/Maria-DB 10 oder höher, DB2; für Testzwecke genügt auch die integrierte Datenbank H2
- Git 2.26 oder höher
- Apache Maven 3.6.3 oder höher

## Neuerungen

- Kleinere Neuerung 1
- Kleinere Neuerung 2
- Kleinere Neuerung 3

### Zentrale Vue-/Vite-Infrastruktur im neuen Modul `mycore-vue` ({{<mcr-ticket "MCR-3810" >}})

Alle Vue-Anwendungen von MyCoRe nutzen jetzt eine gemeinsame Vue-/Vite-/TypeScript-Toolchain im neuen Maven-Modul
`mycore-vue`: eine `package.json`, eine `yarn.lock` und ein `node_modules` für alle Apps. Dependency- und
Security-Updates für Vue erfolgen damit an genau einer Stelle. Die Vue-Apps selbst bleiben in ihren fachlichen
Modulen (`mycore-webtools`, `mycore-webcli`, `mycore-jobqueue`, `mycore-acl`); ihre Ausgabeverzeichnisse und URLs
ändern sich nicht. Ebenfalls in das neue Modul gewandert sind das `MCRVueRootServlet` und seine i18n-Schlüssel.
Die Alt-Frontends auf Basis von AngularJS und Grunt (METS-Editor, WCMS2, Classeditor, ACL-Editor2, Upload und
Viewer) sind nicht betroffen und behalten ihren eigenen Build.

### Größere Neuerung 1 ({{<mcr-ticket "MCR-XXXX" >}})

Beschreibung

### Größere Neuerung 2 ({{<mcr-ticket "MCR-XXXX" >}})

Beschreibung

## Migrationsschritte

### Geänderte Funktionen in `property.xsl` ({{<mcr-ticket "MCR-3719" >}}) / ({{<mcr-ticket "MCR-3921" >}})

Durch `property.xsl` wurden ursprünglich zwei Funktionen bereitgestellt;
eine, `one`, die den Wert zu einem Property-Namen zurückliefert und
eine, `all`, die alle Sub-Properties zu einem Präfix zurückliefert.
Letztere Funktion gibt eine geschachtelte XML-Elementstruktur zurück.

Im Rahmen der XSLT3-Umstellung wurde eine weitere Funktion, `map`, hinzugefügt,
die dasselbe tut wie `all`, dabei aber eine XSL-Map zurückliefert.

Mit MCR-3719 wurden die bereitgestellten Funktionen überarbeitet:

- Die Methode `mcrproperty:one` wurde in `mcrproperty:get` umbenannt.  
  Aufrufe der Form `mcrproperty:one('MCR.Foo.Bar')` müssen durch `mcrproperty:get('MCR.Foo.Bar')` ersetzt werden.
- Die Methode `mcrproperty:map` wurde in `mcrproperty:get-sub-properties` umbenannt.  
  Aufrufe von `mcrproperty:map('MCR.Foo.Bars')` müssen durch `mcrproperty:get-sub-properties('MCR.Foo.Bars')` ersetzt werden.
- Die Methode `mcrproperty:all` wurde entfernt.  
  Aufrufe der Form `mcrproperty:all('MCR.Foo.Bars')/entry[@key='baz']` müssen durch
  - `map:get(mcrproperty:get-sub-properties('MCR.Foo.Bars'), 'baz')` (Hilfsmethode),
  - `mcrproperty:get-sub-properties('MCR.Foo.Bars')('baz')` (Funktionsaufruf) oder
  - `mcrproperty:get-sub-properties('MCR.Foo.Bars')?'baz'` (Lookup-Operator) ersetzt werden.
- Die Methode `mcrproperty:get-boolean` wurde hinzugefügt.  
  Sie kann verwendet werden, um einen Konfigurationseintrag als boolschen Wert zu interpretieren.  
  Ist kein Konfigurationswert vorhanden, wird `false` zurückgeliefert.
- Die Methode `mcrproperty:get-or-else` wurde hinzugefügt.  
  Sie kann verwendet werden, um einen Standardwert vorzugeben, falls kein Konfigurationswert vorhanden ist.

> Die Verwendung von Properties als XSL-Parameter (`<xsl:param name=​'MCR.Foo.Bar'>`) auf oberster Ebene eines Stylesheets sollte durch
> `<xsl:variable name=​"Bar" select=​"mcrproperty:get('MCR.Foo.Bar')" />` auf oberster Ebene des Stylesheets oder, besser,
> `<xsl:variable name=​"bar" select=​"mcrproperty:get('MCR.Foo.Bar')" />` am Verwendungsort ersetzt werden,
> um Probleme mit undefinierten oder doppelt definierten Parametern im Zusammenhang mir `xsl:include` / `xsl:import` zu vermeiden.
{.note}

### Überarbeitung der Generatoren für persistente Identifikatoren ({{<mcr-ticket "MCR-3723" >}})

Die Generatoren für persistente Identifikatoren wurden stark überarbeitet.
Dies erfordert kleinere Anpassungen in eigenen Implementierungen und an der Konfiguration.

Die folgenden Klassen wurden umbenannt:

| bisher | neu |
| ---------------------------- | -------------------------------- |
| `MCRDNBURNGenerator` | `MCRDNBURNGeneratorBase` |
| `MCRCountingDNBURNGenerator` | `MCRCountingDNBURNGeneratorBase` |


Zudem gibt es mehrere neue Implementierungen von `MCRPIGenerator`; z.B. `MCROtherPIDOIGenerator`, die
eine DOI basierend auf dem Werte eines bereits vergebenen Identifikators, z.B. einer URN, erstellen kann.

Alle Implementierungen von `MCRPIGenerator` wurden auf den annotationsbasierten Konfigurationsmechanismus
umgestellt. Hierbei wurden für alle Klassen Konfigurationsproxies angelegt. Die ehemals zur Konfiguration eingesetzten
Methoden `setProperties(Map)` und `init(String)` wurden entfernt. Alle Klassen verfügen nun über Konstruktoren, die
alle von der jeweiligen Implementierung benötigten Werte aufnehmen. Eigener Java-Code muss ggf. angepasst werden.
Eigene Implementierungen müssen ggf. analog hierzu umgestellt werden.

### Flexible Datumsformatierung für Generatoren für persistente Identifikatoren ({{<mcr-ticket "MCR-3760" >}})

Die Generatoren für persistente Identifikatoren, die formatierte Datumsangaben verwenden, implementieren hierzu unterschiedliche Strategien.
Es wurde ein neues Interface `MCRDateFormatter` und diverse Implementierungen erstellt, u.A. für alle von Generatoren verwendeten Strategien.

`MCRGenericPIGenerator` wurde dahingehend erweitert, dass eine beliebige Strategie verwendet werden kann.
Die sonstigen Generatoren, die formatierte Datumsangaben verwenden, wurden nicht angepasst.

Die Strategie zum Formatieren von Datumsangaben kann bei `MCRGenericPIGenerator` über den Konfigurationswert `DateFormatter` gesetzt werden.
Der alte Konfigurationswert `DateFormat` behält zunächst seine Funktion, wird aber nachrangig verwendet, wenn beide Werte vorhanden sind.

Eine Konfiguration der Form

```properties
# Alt
MCR.PI.Generator.TypeYearCountURN.Class=org.mycore.pi.MCRGenericPIGenerator
...
MCR.PI.Generator.TypeYearCountURN.DateFormat=yyyyMMdd
...
```

sollte bereits äquivalent in  

```properties
# Neu
MCR.PI.Generator.TypeYearCountURN.Class=org.mycore.pi.MCRGenericPIGenerator
...
MCR.PI.Generator.TypeYearCountURN.DateFormatter.Class=org.mycore.common.date.MCRSimpleDateFormatter
MCR.PI.Generator.TypeYearCountURN.DateFormatter.Format=yyyyMMdd
MCR.PI.Generator.TypeYearCountURN.DateFormatter.Locale=ROOT
...
```

geändert werden.

Statt `MCRSimpleDateFormatter` kann alternativ z.B. `MCRISO8601DateFormatter` oder `MCRFLDateScrambler` verwendet werden.

### Ersatz von `MCRCreateDateDOIGenerator` durch generischen Generator ({{<mcr-ticket "MCR-3723" >}})

`MCRCreateDateDOIGenerator` wurde auf Basis von `MCRGenericPIGenerator` neu implementiert und wird in einem zukünftigen Release entfernt.

Eine Konfiguration der Form

```properties
# Alt
MCR.PI.Generator.CreateDateDOI.Class=org.mycore.pi.MCRCreateDateDOIGenerator
MCR.PI.Generator.CreateDateDOI.DateFormat=yyyy-MM-dd
MCR.PI.Generator.CreateDateDOI.Prefix=10.1234
MCR.PI.Generator.CreateDateDOI.CountPrecision=6
```

sollte bereits äquivalent in

```properties
# Neu
MCR.PI.Generator.CreateDateDOI.Class=org.mycore.pi.MCRGenericPIGenerator
MCR.PI.Generator.CreateDateDOI.GeneralPattern=10.1234/$ObjectDate-$Count
MCR.PI.Generator.CreateDateDOI.DateFormatter.Class=org.mycore.common.date.MCRISO8601DateFormatter
MCR.PI.Generator.CreateDateDOI.DateFormatter.Format=yyyy-MM-dd
MCR.PI.Generator.CreateDateDOI.DateFormatter.Locale=en
MCR.PI.Generator.CreateDateDOI.CountPrecision=6
MCR.PI.Generator.CreateDateDOI.Type=doi
```

geändert werden.

> Es ist angedacht, dass alle anderen Implementierung ebenfalls derart umgestellt und anschließend entfernt werden sollen,
> nachdem die Fähigkeiten von `MCRGenericPIGenerator` entsprechend erweitert worden sind.
{.note}

### Methoden in `MCRConfigurationBase` und `MCRConfiguration2` ({{<mcr-ticket "MCR-3785" >}})

MyCoRe stellt die Klassen `MCRConfigurationBase` und `MCRConfiguration2` bereit, wobei `MCRConfigurationBase`
im Wesentlichen die aus `mycore.properites`-Dateien eingelesenen Konfigurationseinträge bereitstellt und
`MCRConfiguration2` eine *nettere* API für die Verwendung dieser Konfigurationseinträge anbietet.

Ein wichtiger Unterschied ist hier, dass `MCRConfigurationBase` Einträge mit leeren Werten,
wie alle anderen Einträge auch, bereitstellt. `MCRConfiguration2` hingegen ignoriert Einträge mit leeren Werten
und behandelt diese wie nicht vorhandene Einträge.

Hiervon abweichend haben die Methoden `MCRConfiguration2#getPropertiesMap` und `MCRConfiguration2#getSubPropertiesMap`
jeweils alle Einträge berücksichtigt, inklusive Einträgen mit leeren Werten. Daher wurden diese Methoden
nach `MCRConfigurationBase` verschoben und in `MCRConfiguration2` äquivalente Methoden hinzugefügt,
die Einträge mit leeren Werten ignorieren. Zudem wurden die Namen der Methoden leicht angepasst.

Dementsprechend müssen in eigenem Java-Code
- Aufrufe von `MCRConfiguration2#getPropertiesMap` entweder durch `MCRConfigurationBase#getAllPropertiesMap`
  oder durch `MCRConfiguration2#getAllPropertiesMap` ersetzt werden und 
- Aufrufe von `MCRConfiguration2#getSubPropertiesMap` entweder durch `MCRConfigurationBase#getSubpropertiesMap`
  oder durch `MCRConfiguration2#getSubpropertiesMap` ersetzt werden,

je nachdem, ob man einen 1-zu-1-Ersatz für die alte Methode benötigt, oder ob man das Verhalten der neuen
Methode bevorzugt (z.B. weil man angenommen hatte, das sich die alte Methode bereits mit den sonstigen
Methoden aus `MCRConfiguration2` harmonisch verhalten hat).

Grundsätzlich ist es empfehlenswert, jeweils die neue Methode zu verwenden, es sei denn es gibt wichtige Gründe dafür,
Konfigurationseinträge mit leeren Werten zu verarbeiten.

### `MCRVueRootServlet` in ein neues Modul und Paket verschoben ({{<mcr-ticket "MCR-3811" >}})

Das `MCRVueRootServlet` liegt nicht mehr in `mycore-webtools`, sondern im neuen Modul `mycore-vue`.
Damit ändert sich auch sein Paket:

| bisher | neu |
| --- | --- |
| `org.mycore.webtools.vue.MCRVueRootServlet` | `org.mycore.frontend.vue.MCRVueRootServlet` |

Eine als `deprecated` markierte Kompatibilitätsklasse unter dem alten Namen gibt es nicht. Anzupassen sind daher:

- jede eigene `web.xml` bzw. `web-fragment.xml`, die das Servlet über `<servlet-class>` einbindet,
- jede eigene Ableitung des Servlets sowie alle `import`-Anweisungen im eigenen Java-Code,
- die `pom.xml` von Anwendungen, die ihre MyCoRe-Module einzeln auflisten, statt `mycore-meta` oder die
  MyCoRe-BOM zu verwenden. Sie benötigen zusätzlich eine Abhängigkeit auf `org.mycore:mycore-vue`.

Die URL-Muster (`url-pattern`) und die Namen der `init-param` (`heading`, `properties`, `permission`,
`wrapWebPage`) bleiben unverändert. Ein Neubau der eigenen Vue-Apps ist wegen des Umzugs nicht nötig.

### i18n-Schlüssel des Vue-Servlets umbenannt ({{<mcr-ticket "MCR-3811" >}})

Mit dem Servlet sind auch dessen Übersetzungen in die neue Komponente `vue` gewandert und haben dabei
ihr Präfix gewechselt:

| bisher | neu |
| --- | --- |
| `component.webtools.error.MCRVueRootServlet.*` | `component.vue.error.MCRVueRootServlet.*` |
| `component.webtools.vue.error.*` | `component.vue.error.*` |

Betroffen sind der Schlüssel `accessDenied` des Servlets sowie die Texte der Fehlerseiten unterhalb von
`general`, `401`, `403` und `404`. In der englischen Fassung hießen die beiden allgemeinen Schlüssel bisher
fälschlich `component.webtools.vue.error.genral.message` und `component.webtools.vue.error.genral.description`.
Dieser Tippfehler wurde beim Umzug korrigiert.

Wer einen dieser Texte in den eigenen `messages_de.properties` bzw. `messages_en.properties` überschrieben hat,
muss die Schlüssel dort entsprechend umbenennen. Andernfalls greifen wieder die Standardtexte von MyCoRe.

### Property `MCR.Vue.Properties` in die Komponente `vue` verschoben ({{<mcr-ticket "MCR-3811" >}})

Die Property `MCR.Vue.Properties` wird nicht mehr von `mycore-webtools` vorbelegt, sondern von `mycore-vue`.
Name und Standardwert (`MCR.NameOfProject`) bleiben gleich, die Datei wechselt von
`components/webtools/config/mycore.properties` nach `components/vue/config/mycore.properties`.

Überschreibungen in der `mycore.properties` der Anwendung wirken unverändert. Zu beachten ist lediglich die
geänderte Komponenten-Priorität: `mycore-vue` hat Priorität 78, `mycore-webtools` hat 85. Wer den Wert in einer
eigenen Komponente mit einer Priorität zwischen 78 und 85 setzt, überschreibt die Vorbelegung jetzt wie erwartet;
zuvor gewann in diesem Fall die Vorbelegung aus `mycore-webtools`.

### Geänderte Modul-Abhängigkeiten ({{<mcr-ticket "MCR-3811" >}})

Mit dem Umzug haben sich zwei transitive Abhängigkeiten verschoben:

- `mycore-webcli` hängt nicht mehr von `mycore-webtools` ab, sondern von `mycore-vue`. Anwendungen, die
  `mycore-webtools` bisher nur transitiv über `mycore-webcli` bezogen haben, müssen es explizit in ihre
  `pom.xml` aufnehmen.
- `org.jsoup:jsoup` ist zusammen mit dem Servlet nach `mycore-vue` gewandert und ist in `mycore-webtools` keine
  direkte Abhängigkeit mehr. Wer jsoup im eigenen Java-Code verwendet und es bisher transitiv über
  `mycore-webtools` erhalten hat, muss es selbst deklarieren.

Die Module `mycore-webtools`, `mycore-webcli`, `mycore-jobqueue` und `mycore-acl` ziehen `mycore-vue` jeweils
im Scope `runtime` nach, das Servlet steht zur Laufzeit also weiterhin überall dort zur Verfügung, wo es bisher
schon verfügbar war.

### Zentraler Frontend-Build für Vue-Apps im MyCoRe-Reactor ({{<mcr-ticket "MCR-3810" >}})

Dieser Schritt betrifft nur Module und Overlays, die eine eigene Vue-App innerhalb des MyCoRe-Reactors bauen.
Anwendungen mit einem eigenständigen Frontend-Build außerhalb des Reactors sind nicht betroffen.

- Die einzelnen `package.json`- und `yarn.lock`-Dateien der Apps sind entfallen. Abhängigkeiten und Build-Skripte
  stehen zentral in `mycore-vue/package.json`, pro App gibt es ein Skript `build:<app>`.
- `yarn install` läuft nur noch einmal, nämlich in `mycore-vue`. Der Build einer App bleibt eine Ausführung des
  `frontend-maven-plugin` im besitzenden Modul, allerdings mit
  `<workingDirectory>${basedir}/../mycore-vue</workingDirectory>` und dem App-Skript als `<arguments>`.
- Der isolierte Bau eines einzelnen Moduls (`mvn -pl <modul> install`) setzt jetzt ein vorhandenes
  `mycore-vue/node_modules` voraus. Andernfalls ist `-am` nötig, damit `mycore-vue` zuvor gebaut wird.
- Die alten `node_modules`-Verzeichnisse in den Modulen werden bei `mvn clean` einmalig mit entfernt.
- Die Toolchain wurde dabei vereinheitlicht und angehoben, unter anderem auf vite 8, `@vitejs/plugin-vue` 6,
  vue-tsc 3, eslint 10 und vitest 4. Da vite 8 mit rolldown bündelt, gehören Bundler-Einstellungen jetzt unter
  `build.rolldownOptions` statt unter das veraltete `build.rollupOptions`. `vite-plugin-eslint` und
  `rollup-plugin-external-globals` sind entfallen.

Wie eine eigene App an die gemeinsame Toolchain angeschlossen wird, beschreibt `mycore-vue/README.md`.

### Anpassung am Interface `MCREnrichmentDebugger` ({{<mcr-ticket "MCR-3874" >}})

Die Signatur von `MCREnrichmentDebugger#debugResolved(String, Element)` wurde zu
`MCREnrichmentDebugger#debugResolved(String, MCRDataSourceResult)` geändert.
Eigene Implementierungen müssen angepasst werden. Das Element kann nun über `MCRDataSourceResult#element()`
abgerufen werden.

### Filter im Klassifikationseditor über eigene Property aktivieren ({{<mcr-ticket "MCR-3913" >}})

Der Klassifikationseditor kann über dem Kategorienbaum ein Filterfeld anzeigen, das Kategorien über den
Solr-Klassifikationsindex sucht. Bisher wurde dieses Feld nur angezeigt, wenn `MCR.Category.DAO.Class` exakt auf
`org.mycore.solr.classification.MCRSolrCategoryDAO` gesetzt war. Unterklassen davon sowie die Indexierung über
`MCREventedCategoryDAOImpl` und `MCRSolrClassificationEventHandler` wurden dabei nicht erkannt.

Das Filterfeld wird jetzt über eine eigene Property gesteuert, die standardmäßig deaktiviert ist:

```properties
MCR.classeditor.solrFilter.enabled=true
```

Anwendungen, die den Filter nutzen, müssen die Property in ihrer `mycore.properties` setzen. Voraussetzung ist
weiterhin ein befüllter Solr-Klassifikationsindex. MIR setzt die Property bereits.

### Anlegen von Derivaten prüft `add-derivate` am Elternobjekt ({{<mcr-ticket "MCR-3856" >}})

Das Pool-Privileg `create-{projekt}_derivate` bzw. `create-derivate` wird beim Anlegen eines Derivats nicht mehr
geprüft. Stattdessen muss der Benutzer am **Elternobjekt** zusätzlich zu `writedb` die Berechtigung
`add-derivate` haben.

Was zu tun ist:

- **ACL-Regeln:** Für jede Regel, die bisher das Pool-Privileg `create-{projekt}_derivate` bzw. `create-derivate`
  vergeben hat, muss dieselbe Regel für die Berechtigung `add-derivate` am Objekt angelegt werden. Bei Strategien
  mit Fallback (z.B. `MIRStrategy`) genügt eine Regel an `default`, `default_{base}` oder `default_{type}`. Die
  Standardstrategie `MCRDerivateIDStrategy` berücksichtigt nur Regeln für die exakte Objekt-ID. Hier muss die
  Regel für bestehende Objekte einmalig per CLI angelegt werden, z.B. für alle MODS-Objekte:

  ```
  select objects with solr query +objectType:mods in core main
  update permission add-derivate for selected with rulefile ${app.home}/config/acl/grant-editors.xml
  ```
- **Eigene `mycore.properties`:** Nur wenn `MCR.Access.Strategy.CreatorPermissions` überschrieben ist, muss
  `add-derivate` ergänzt werden, damit Ersteller weiterhin Derivate an ihren Objekten anlegen dürfen.
  Der neue Standardwert ist `writedb,add-derivate`.
- **Eigener Java-Code:** Aufrufe von `MCRMetadataManager#checkCreatePrivilege` für Derivate durch
  `MCRAccessManager.checkPermission(objectId, MCRAccessManager.PERMISSION_ADD_DERIVATE)` am Elternobjekt ersetzen.

### Prüfziffern bei importierten URNs ({{<mcr-ticket "MCR-3841" >}})

Bereits seit einiger Zeit integriert die DNB beim Generieren von URNs keine Prüfziffer mehr in die generierten URNs.

In MyCoRe ist der vormals von der DNB zum Berechnen von Prüfziffern verwendete Algorithmus weiterhin vorhanden und
wird weiterhin beim Generieren von URNs verwendet.

Bisher wurde beim Importieren von URNs mit dem CLI-Kommando `try to control {0} with pi service {1}` oder
`try to control {0} with pi service {1} with additional {2}` die letzte Stelle der importierten URN durch
eine berechnete Prüfziffer ersetzt. Dies geschieht nun nicht mehr pauschal, sodass auch neuere,
von der DNB generierte URNs korrekt (unverändert) importiert werden können.

Wer einen Arbeitsablauf hat, der darauf angewiesen ist, dass beim Importieren von URNs mit einem der genannten
Kommandos die Prüfziffer berechnet wird (oder direkt mit `MCRDNBURParser` arbeitet und auf diese Verhalten angewiesen ist),
muss bei den betroffenen URNs nun explizit ein `?` als letztes Zeichen setzen. Endet eine URN derart,
wird dieses `?` durch eine berechnete Prüfziffer ersetzt.

> Die genannten Kommandos verändern weiterhin nur die beim Importieren in die Datenbank übernommene URN,
> nicht die Metadaten des behandelten Objekts (z.B. den Wert im `<mods:identifier type="urn"/>`-Element
> im Falle des MODS-Datenmodells). Die Metadaten müssen weiterhin separat aktualisiert werden.
{.warning}

### Kachel-Dateien des Bildbetrachters verwenden den vollständigen Dateinamen ({{<mcr-ticket "MCR-3891" >}})

Die Kachel-Dateien (`.iview2`) unterhalb von `MCR.Module-iview2.DirectoryForTiles` wurden bisher nach dem Bildpfad
ohne Dateiendung benannt. Dateien, die sich nur in der Endung unterscheiden (z.B. `talk.jpg` und `talk.tif` oder
`scan.pdf` und `scan.jpg` beim PDF-Vorschaubild), teilten sich dadurch eine Kachel-Datei und überschrieben sich
gegenseitig. Jetzt wird der vollständige Dateiname verwendet, aus `talk.iview2` wird also `talk.jpg.iview2`.

Bestehende Kachel-Dateien werden nach dem Update nicht mehr gefunden. Bild- und Vorschauanzeige funktionieren erst
wieder, wenn die Kacheln migriert sind. Dazu muss nach dem Deployment einmalig folgendes CLI-Kommando ausgeführt
werden:

```
migrate tiles of all derivates
```

Für einzelne Derivate gibt es zusätzlich `migrate tiles of derivate {0}`. Die Migration geht für jede Kachel-Datei
nach dem alten Schema so vor:

- Passt genau eine Datei des Derivats, wird die Kachel-Datei umbenannt.
- Passen mehrere Dateien, ist die Herkunft nicht eindeutig. Die Kachel-Datei wird gelöscht und die Kacheln aller
  betroffenen Dateien werden neu erzeugt.
- Passt keine Datei, ist die Kachel-Datei verwaist und wird gelöscht.

Bereits migrierte Kachel-Dateien werden übersprungen, das Kommando kann also gefahrlos mehrfach ausgeführt werden.

Eigener Java-Code sollte statt der als `deprecated` markierten Methode `MCRImage#getTiledFile` die Methode
`MCRImage#getTiledPath` verwenden.

### E-Mails und `xed:post-processor` über Content-Transformer ({{<mcr-ticket "MCR-3862" >}})

`MCRMailer` und der XSL-Post-Processor des XEditors können jetzt einen konfigurierten Content-Transformer
(`MCR.ContentTransformer.{id}`) verwenden, statt ein Stylesheet direkt über seinen Namen zu laden. Damit lassen sich
die Stylesheets wie alle anderen Transformationen über Properties austauschen oder zu Ketten kombinieren. Die
bisherigen Varianten funktionieren weiterhin, sind aber als `deprecated` markiert und protokollieren eine Warnung:

| bisher | neu |
| --- | --- |
| `MCRMailer#sendMail(Document, String xsl, ...)` | `MCRMailer#sendMailWithTransformer(Document, String transformerId, ...)` |
| Request-Parameter `xsl` des Servlets `MCRMailer` | Request-Parameter `transformer` |
| `<xed:post-processor xsl="..." transformer="..." />` | `<xed:post-processor contentTransformer="..." />` |
| `MCR.MODS.RSSFeedImporter.{id}.XSL2BuildNotificationMail` | `MCR.MODS.RSSFeedImporter.{id}.NotificationMailTransformer` |

Ist `contentTransformer` gesetzt, werden die Attribute `xsl` und `transformer` ignoriert. Ein Post-Processor wird also
z.B. so umgestellt:

```xml
<!-- Alt -->
<xed:post-processor xsl="editor/xeditor2mods.xsl" />

<!-- Neu -->
<xed:post-processor contentTransformer="xeditor2mods" />
```

```properties
MCR.ContentTransformer.xeditor2mods.Stylesheet=xslt/editor/xeditor2mods.xsl
```

Der `MCRMailEventHandler` aus `mycore-wfc` verwendet jetzt den Content-Transformer `e-mail-events`. Er ist mit
`MCR.ContentTransformer.e-mail-events.Stylesheet=xslt/e-mail-events.xsl` vorbelegt, ein eigenes `e-mail-events.xsl`
wird also weiterhin verwendet.

### Schritt 1 ({{<mcr-ticket "MCR-XXXX" >}})

Beschreibung

### Schritt 2 ({{<mcr-ticket "MCR-XXXX" >}})

Beschreibung
