---

title: "Migration MIR LTS 2026.06 nach 2026.12"
mcr_version: ['2026.12']
author: ['']
description: "Listet die einzelnen Schritte zur Migration von MIR LTS 2026.06 nach 2026.12 auf."
date: "2000-01-01"

---
{{< mcr-comment >}} Publish this page by setting the date and removing icon and property 'pre' from menus.de.yaml {{< /mcr-comment >}}
<div class="alert alert-warning">
  Diese Seite ist <strong>Work in Progress</strong>. <br />
  Sie wird im Rahmen der Fertigstellung des aktuellen MIR-Releases weiter ergänzt!
</div>

## Migrationsanleitung MIR

Hier sind weitere Schritte zur MIR-Migration gelistet, die neben der
[Migrationsanleitung für MyCoRe]({{< ref migrate_mcr2026_12 >}}) noch relevant sind.

### Entfernung des Layouts CosmoL ({{<mcr-ticket "MIR-1709" >}})

Das nicht mehr gepflegte Layout CosmoL wurde entfernt. Anwendungen, die in ihrer `mycore.properties` noch

```properties
MIR.Layout.Theme=cosmol
```

gesetzt haben, müssen auf das Layout `flatmir` umgestellt werden, da sonst keine Seite mehr gerendert werden kann:

```properties
MIR.Layout.Theme=flatmir
```

### Modulare Metadaten- und Admin-Box ({{<mcr-ticket "MIR-1661" >}})

Mit diesem Ticket wurde das Stylesheet `modsmetadata.xsl`, das
bisher die Metadaten-Box und die Admin-Box der Detailseite erzeugt hat, in einzelne Felder aufgeteilt. Jedes Feld (z.
B. `title`, `dates.issued`, `identifier`) ist nun ein eigenes Template in einem eigenen Modul. Welche Felder in 
welcher Reihenfolge angezeigt werden, wird über Properties gesteuert, auf Wunsch auch abhängig vom Genre.
Die Ausgabe entspricht der bisherigen Darstellung.

Die Stylesheets `modsmetadata.xsl` und `modsmetadata-legacy.xsl` sind entfallen. Eigene Anpassungen, die diese
Stylesheets überschrieben haben, müssen auf Feld-Module umgestellt werden (siehe Beispiel unten).

Folgende Properties sind neu:

```properties
# Module mit den Feld-Templates der Metadaten-Box bzw. Admin-Box
MCR.URIResolver.xslIncludes.metadatabox=metadata/metadata-box/mods/title.xsl,...
MCR.URIResolver.xslIncludes.admindatabox=metadata/admindata-box/state.xsl,...

# Angezeigte Felder und deren Reihenfolge
MIR.MetadataBox.Fields=title,conference,name,parent,related-item,...
MIR.AdmindataBox.Fields=state,created,created.by,note,modified,modified.by,object-id,identifier.intern,version
```

Zusätzlich kann die Feldliste der Metadaten-Box pro Genre angepasst werden. Ist für ein Genre keine eigene Liste
gesetzt, wird die Liste des übergeordneten Genres verwendet (z.B. `thesis` für `dissertation`), sonst die
Standardliste. Mit `none` wird die Metadaten-Box für ein Genre ausgeblendet:

```properties
MIR.MetadataBox.Fields.thesis=title,dates.accepted,dates.issued,name,corporate,identifier,language,subject,classification,note
MIR.MetadataBox.Fields.article=none
```

Das Property `MIR.Metadata.Admindata.ShowRealUserName` wurde in `MIR.AdmindataBox.ShowRealUserName` umbenannt und ist
nun deprecated. Wer die Anzeige von Klarnamen in der Admin-Box aktiviert hat, muss das Property umbenennen:

```properties
MIR.AdmindataBox.ShowRealUserName=true
```

#### Beispiel: Feld für ein Genre überschreiben

Soll für Abschlussarbeiten statt der Titelzeile nur der übersetzte Titel angezeigt werden, genügt ein eigenes Modul
mit einem Template für das Feld `title` und einer höheren `priority`. Das Attribut `genres` enthält das Genre des
Dokuments samt übergeordneten Genres, das Template greift also z.B. auch für `dissertation` und `master_thesis`.
Das ursprüngliche Template muss dafür nicht angepasst werden:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="3.0"
  xmlns:mirobject="http://www.mycore.de/xslt/mirobject"
  xmlns:mods="http://www.loc.gov/mods/v3"
  xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
  exclude-result-prefixes="#all">

  <xsl:template match="field[@name='title'][contains-token(@genres, 'thesis')]" mode="metadata-box-field" priority="1">
    <xsl:param name="object" as="element(mycoreobject)" />

    <xsl:call-template name="meta-row-from-nodes">
      <xsl:with-param name="nodes" select="mirobject:mods($object)/mods:titleInfo[@type='translated']/mods:title" />
      <xsl:with-param name="label-key" select="'mir.title.type.translated'" />
    </xsl:call-template>
  </xsl:template>

</xsl:stylesheet>
```

Das Modul (z.B. `xslt/metadata/custom/thesis-title.xsl`) wird anschließend an die Liste der Module angehängt:

```properties
MCR.URIResolver.xslIncludes.metadatabox=%MCR.URIResolver.xslIncludes.metadatabox%,metadata/custom/thesis-title.xsl
```

> Neue Felder werden auf die gleiche Weise ergänzt: Template mit einem neuen Feldnamen (z.B.
> `match="field[@name='access-condition']"`) anlegen, Modul an `MCR.URIResolver.xslIncludes.metadatabox` anhängen
> und den Feldnamen in `MIR.MetadataBox.Fields` an der gewünschten Stelle eintragen. Existieren für ein Feld zwei
> Templates mit gleicher `priority`, bricht die Transformation mit einem Fehler ab.
{.note}

### Verbesserte Personensuche ({{<mcr-ticket "MIR-1718" >}})

Die Personensuche wurde ein Stück weit verbessert, sodass Namen, deren erster Buchstabe Diakritika/Akzente hat,
nun besser unterstützt werden (sofern der Buchstabe aus dem Bereich A-Z stammt, für andere Buchstaben, z.B.
Griechische oder Kyrillische, wurde ein weiterer Button mit Beschriftung `…` hinzugefügt).

Hierfür muss das Solr-Schema aktualisiert und die Metadaten neu indexiert werden.
Dies kann mit den folgenden Kommandos erledigt werden:

- `reload solr configuration main in core main`
- `rebuild solr metadata index in core main`
- `optimize solr index in core main`
- `repair metadata search of type mods`

Das zur Suche verwendete Muster wird nun nicht mehr über den Parameter `terms.regex`,
sondern über den Parameter `regex` an das Servlet zur Personensuche übergeben.
Entsprechende Eintragungen, z.B. in der Datei `actionmappings.xml` oder anderen Verlinkungen,
müssen angepasst werden. 

In den Mustern kann auf die spezielle Behandlung von Umlauten verzichtet werden.
Insbesondere in der Datei `actionmappings.xml` kann also z.B. `terms.regex=%5Ba%7C%C3%A4%7C%C3%84%5D.*`
durch `regex=a.*` ersetzt werden.

Mit dem neuen Konfigurationswert `MIR.Search.PersonIndex.HideButtonRegex` kann eingestellt werden, 
ob das zur Suche verwendete Muster angezeigt werden soll, wenn einer der Buttons verwendet wurde.

### Konfigurierbare Aktionen für Objekte, Derivate und Trefferlisten ({{<mcr-ticket "MIR-1723" >}})

Die Aktionsmenüs der Detailseite (Bearbeiten, Derivat hinzufügen, Kopieren, Löschen, Zugriffsschlüssel, ORCID-Export
usw.), die Menüs an den Derivaten und die Aktionen in der Trefferliste sind jetzt nach dem gleichen Prinzip aufgebaut
wie die Metadaten-Box (siehe {{<mcr-ticket "MIR-1661" >}}): Jede Aktion ist ein eigenes Template in einem eigenen
Modul, welche Aktionen in welcher Reihenfolge erscheinen, wird über Properties gesteuert. Die Darstellung entspricht
der bisherigen.

```properties
# Module mit den Aktions-Templates
MCR.URIResolver.xslIncludes.objectactions=mir/object-page/boxes/actions/edit.xsl,...
MCR.URIResolver.xslIncludes.derivateactions=mir/object-page/boxes/derivate-actions/edit.xsl,...
MCR.URIResolver.xslIncludes.resultactions=mir/solr/response/actions/basket.xsl,...

# Angezeigte Aktionen und deren Reihenfolge
MIR.ObjectActions=no-access,no-rights,edit,edit-admin,workflow,add-derivate,register-pi,imageware,copy,new-version,delete,edit-xml,create-child,manage-access-keys,set-access-key,orcid-export
MIR.DerivateActions=edit,mets-editor,md5,zip,delete,manage-access-keys
MIR.ResultActions=basket,edit,orcid-export
```

Wie bei der Metadaten-Box können die Listen für Objekt- und Derivat-Aktionen pro Genre angepasst werden (z.B.
`MIR.ObjectActions.thesis`). Mit `none` werden für ein Genre keine Aktionen angezeigt.

Eine neue Aktion wird über ein Template mit eigenem Namen ergänzt, das an die Liste der Module angehängt und in die
Liste der Aktionen eingetragen wird. Die Templates erhalten den Kontext als Tunnel-Parameter, z.B. `object-id`,
`write` oder `guest`:

```xml
<xsl:template match="action[@name='my-action']" mode="object-action">
  <xsl:param name="object-id" as="xs:string" tunnel="yes" />
  <xsl:param name="write" as="xs:boolean" tunnel="yes" />

  <xsl:if test="$write">
    <li>
      <a href="{$WebApplicationBaseURL}my-action?id={$object-id}" class="dropdown-item">...</a>
    </li>
  </xsl:if>
</xsl:template>
```

```properties
MCR.URIResolver.xslIncludes.objectactions=%MCR.URIResolver.xslIncludes.objectactions%,custom/actions/my-action.xsl
MIR.ObjectActions=%MIR.ObjectActions%,my-action
```

Für Derivate lautet der Modus `derivate-action`, für Trefferlisten `result-action`.

Die Stylesheets `mir/object-page/boxes/edit.xsl` (bisher `metadata/mir-edit.xsl`),
`mir/object-page/boxes/orcid.xsl` (bisher `metadata/mir-orcid.xsl`) und `mir/mods/details-external.xsl` (bisher
`modsdetails-external.xsl`) sind entfallen. Die Darstellung von Objekten im Warenkorb liegt jetzt in
`mir/mods/basket-content.xsl`. Eigene Anpassungen dieser Stylesheets müssen auf Aktions-Module umgestellt werden.
