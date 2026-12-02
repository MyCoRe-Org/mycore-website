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
MCR.URIResolver.xslIncludes.metadatabox=mir/object-page/boxes/metadata/title.xsl,...
MCR.URIResolver.xslIncludes.admindatabox=mir/object-page/boxes/admindata/state.xsl,...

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

### Neue Verzeichnisstruktur der Stylesheets ({{<mcr-ticket "MCR-3779" >}})

Die Stylesheets von MIR liegen nicht mehr flach im Verzeichnis `xslt/`, sondern nach Aufgaben sortiert unterhalb von
`xslt/mir/`, z.B. `mir/object-page/` für die Detailseite, `mir/solr/` für Indexierung und Trefferlisten,
`mir/editor/` für den XEditor, `mir/export/` und `mir/import/` für Transformationen von und nach MODS sowie
`mir/layout/` für die Layouts. Dabei wurden viele Stylesheets einheitlich benannt (Kleinschreibung mit Bindestrich,
ohne Präfix `mir-`). Die Konfiguration von MIR wurde entsprechend angepasst.

Betroffen sind Anwendungen, die

- ein MIR-Stylesheet überschreiben, indem sie eine Datei mit gleichem Pfad in ihrem eigenen `xslt/`-Verzeichnis
  ablegen. Diese Dateien werden nicht mehr verwendet und müssen an den neuen Pfad verschoben werden,
- MIR-Stylesheets über `xsl:include`/`xsl:import`, `xslStyle:`, `xslImport:`/`xslInclude:` oder
  `MCR.ContentTransformer.*.Stylesheet` mit ihrem Pfad referenzieren, z.B. in Properties wie
  `MCR.URIResolver.xslImports.modsmeta` oder `MCR.URIResolver.xslImports.solr-document`,
- ein eigenes Layout verwenden. Das Layout wird jetzt über `xslt/mir/layout/{MIR.Layout.Theme}.xsl` statt
  `xslt/mir-{MIR.Layout.Theme}-layout.xsl` geladen.

Häufig betroffen sind eigene XEditor-Formulare und Editor-Erweiterungen, die das Stylesheet `editor/mir2xeditor` über
`xslStyle:editor/mir2xeditor:` laden, z.B. in `xed:include`, `xed:preload` oder in `MIR.EditorForms.CustomIncludes`.
Diese Aufrufe schlagen fehl und müssen auf den Content-Transformer umgestellt werden:

```properties
# Alt
MIR.EditorForms.CustomIncludes=%MIR.EditorForms.CustomIncludes%,xslStyle:editor/mir2xeditor:webapp:editor/editor-customization.xed
# Neu
MIR.EditorForms.CustomIncludes=%MIR.EditorForms.CustomIncludes%,xslTransform:mir2xeditor:notnull:webapp:editor/editor-customization.xed
```

```xml
<!-- Alt -->
<xed:include uri="xslStyle:editor/mir2xeditor:webapp:editor/editor-includes.xed" ref="title" />
<!-- Neu -->
<xed:include uri="xslTransform:mir2xeditor:notnull:webapp:editor/editor-includes.xed" ref="title" />
```

Die folgenden Stylesheets sind entfallen. Die Migration ist in den jeweiligen Abschnitten beschrieben:

- `metadata/mir-edit.xsl`, `metadata/mir-orcid.xsl` und `modsdetails-external.xsl` (siehe {{<mcr-ticket "MIR-1723" >}})
- `metadata/mir-rights.xsl` (siehe {{<mcr-ticket "MIR-1720" >}})
- `mir-cosmol-layout.xsl` und `mir-cosmol-layout-utils.xsl` (siehe {{<mcr-ticket "MIR-1709" >}})
- `modsmetadata.xsl` und `modsmetadata-legacy.xsl` (siehe {{<mcr-ticket "MIR-1661" >}})
- `mods2datacite.xsl`, `mods2record.xsl` und `utils/mods-utils.xsl` (siehe Abschnitt zu entfernten Stylesheets)

Pfade sind in der folgenden Tabelle relativ zum Verzeichnis `xslt/` des jeweiligen Moduls angegeben.

<details>
<summary>Verschobene und umbenannte Stylesheets</summary>

| Modul | bisher | neu |
| --- | --- | --- |
| `mir-common-resources` | `mycoreclass-duplicate-versioned-labels.xsl` | `mir/classification/mycoreclass-duplicate-versioned-labels.xsl` |
| `mir-common-resources` | `mycoreclass-versioned-labels-and-ids.xsl` | `mir/classification/mycoreclass-versioned-labels-and-ids.xsl` |
| `mir-common-resources` | `mycoreclass-versioned-labels.xsl` | `mir/classification/mycoreclass-versioned-labels.xsl` |
| `mir-common-resources` | `mycoreobject-editor.xsl` | `mir/editor/mycoreobject2xeditor.xsl` |
| `mir-layout` | `mir-flatmir-layout-meta-tags.xsl` | `mir/layout/flatmir-meta-tags.xsl` |
| `mir-layout` | `mir-flatmir-layout-utils.xsl` | `mir/layout/flatmir-utils.xsl` |
| `mir-layout` | `mir-flatmir-layout.xsl` | `mir/layout/flatmir.xsl` |
| `mir-module` | `ashost.xsl` | `mir/editor/as-host.xsl` |
| `mir-module` | `asseries.xsl` | `mir/editor/as-series.xsl` |
| `mir-module` | `badges/mir-badges-base.xsl` | `mir/badges/base.xsl` |
| `mir-module` | `badges/mir-badges-date.xsl` | `mir/badges/date.xsl` |
| `mir-module` | `badges/mir-badges-genre.xsl` | `mir/badges/genre.xsl` |
| `mir-module` | `badges/mir-badges-license.xsl` | `mir/badges/license.xsl` |
| `mir-module` | `badges/mir-badges-oa.xsl` | `mir/badges/oa.xsl` |
| `mir-module` | `badges/mir-badges-orcid.xsl` | `mir/badges/orcid.xsl` |
| `mir-module` | `badges/mir-badges-state.xsl` | `mir/badges/state.xsl` |
| `mir-module` | `badges/mir-badges-utils.xsl` | `mir/badges/utils.xsl` |
| `mir-module` | `basket-objects.xsl` | `mir/basket/objects.xsl` |
| `mir-module` | `basket.xsl` | `mir/basket/add-button.xsl` |
| `mir-module` | `classificationBrowserData-classSubselect.xsl` | `mir/classification/browser-data-class-subselect.xsl` |
| `mir-module` | `classifications.xsl` | `mir/classification/overview.xsl` |
| `mir-module` | `convertjson.xsl` | `mir/import/convert-json.xsl` |
| `mir-module` | `datatable.xsl` | `mir/derivate-page/datatable.xsl` |
| `mir-module` | `disable-user-status-changed.xsl` | `mir/user/registration/disable-user-status-changed.xsl` |
| `mir-module` | `e-mail-disable-user-status-changed.xsl` | `mir/user/registration/mail/disable-user-status-changed.xsl` |
| `mir-module` | `e-mail-events.xsl` | `mir/mail/events.xsl` |
| `mir-module` | `e-mail-new-author-confirmation.xsl` | `mir/user/registration/mail/new-author-confirmation.xsl` |
| `mir-module` | `e-mail-new-author-registered.xsl` | `mir/user/registration/mail/new-author-registered.xsl` |
| `mir-module` | `e-mail-new-author.xsl` | `mir/user/registration/mail/new-author.xsl` |
| `mir-module` | `editor/derivate2xeditor.xsl` | `mir/editor/derivate2xeditor.xsl` |
| `mir-module` | `editor/mir2xeditor.xsl` | `mir/editor/mir2xeditor.xsl` |
| `mir-module` | `editor/mods-node-utils.xsl` | `mir/editor/mods-node-utils.xsl` |
| `mir-module` | `editor/mods2xeditor.xsl` | `mir/editor/mods2xeditor.xsl` |
| `mir-module` | `editor/xeditor2derivate.xsl` | `mir/editor/xeditor2derivate.xsl` |
| `mir-module` | `editor/xeditor2mods.xsl` | `mir/editor/xeditor2mods.xsl` |
| `mir-module` | `embargofilter.xsl` | `mir/export/embargo-filter.xsl` |
| `mir-module` | `fix-classification-options.xsl` | `mir/editor/fix-classification-options.xsl` |
| `mir-module` | `functions/miraccesskeyutil.xsl` | `mir/functions/miraccesskeyutil.xsl` |
| `mir-module` | `functions/mirdateconverter.xsl` | `mir/functions/mirdateconverter.xsl` |
| `mir-module` | `functions/mireditorutils.xsl` | `mir/functions/mireditorutils.xsl` |
| `mir-module` | `functions/mirmapper.xsl` | `mir/functions/mirmapper.xsl` |
| `mir-module` | `functions/mirorcidutil.xsl` | `mir/functions/mirorcidutil.xsl` |
| `mir-module` | `functions/mirstrutils.xsl` | `mir/functions/mirstrutils.xsl` |
| `mir-module` | `functions/mirvalidationhelper.xsl` | `mir/functions/mirvalidationhelper.xsl` |
| `mir-module` | `generate-svg-by-type.xsl` | `mir/layout/generate-svg-by-type.xsl` |
| `mir-module` | `import/complexify-crossref-json-xml.xsl` | `mir/import/enrichment/complexify-crossref-json-xml.xsl` |
| `mir-module` | `import/crossref2mods.xsl` | `mir/import/enrichment/crossref2mods.xsl` |
| `mir-module` | `import/datacite2mods.xsl` | `mir/import/enrichment/datacite2mods.xsl` |
| `mir-module` | `import/gbv-mods2mods.xsl` | `mir/import/enrichment/gbv-mods2mods.xsl` |
| `mir-module` | `import/gbv-sru2mods.xsl` | `mir/import/enrichment/gbv-sru2mods.xsl` |
| `mir-module` | `import/genre2genre.xsl` | `mir/import/enrichment/genre2genre.xsl` |
| `mir-module` | `import/ieee2mods.xsl` | `mir/import/enrichment/ieee2mods.xsl` |
| `mir-module` | `import/jop2mods.xsl` | `mir/import/enrichment/jop2mods.xsl` |
| `mir-module` | `import/lobid2mods.xsl` | `mir/import/enrichment/lobid2mods.xsl` |
| `mir-module` | `import/mods2mycoreobject.xsl` | `mir/import/mods2mycoreobject.xsl` |
| `mir-module` | `import/oadoi2mods.xsl` | `mir/import/enrichment/oadoi2mods.xsl` |
| `mir-module` | `import/pubmed2mods.xsl` | `mir/import/enrichment/pubmed2mods.xsl` |
| `mir-module` | `import/remove-genres.xsl` | `mir/import/remove-genres.xsl` |
| `mir-module` | `import/scopus2mods.xsl` | `mir/import/enrichment/scopus2mods.xsl` |
| `mir-module` | `import/simplify-json-xml.xsl` | `mir/import/enrichment/simplify-json-xml.xsl` |
| `mir-module` | `import/zdb2mods.xsl` | `mir/import/enrichment/zdb2mods.xsl` |
| `mir-module` | `inc/loc-csdgm.xsl` | `mir/import/loc/csdgm.xsl` |
| `mir-module` | `inc/loc-dcmiType.xsl` | `mir/import/loc/dcmi-type.xsl` |
| `mir-module` | `inc/loc-forms.xsl` | `mir/import/loc/forms.xsl` |
| `mir-module` | `inc/loc-iso3166-1.xsl` | `mir/import/loc/iso3166-1.xsl` |
| `mir-module` | `inc/loc-iso639-2.xsl` | `mir/import/loc/iso639-2.xsl` |
| `mir-module` | `inc/loc-mimeType.xsl` | `mir/import/loc/mime-type.xsl` |
| `mir-module` | `includes/mods2dc.xsl` | `mir/export/dc/mods2dc-base.xsl` |
| `mir-module` | `layout/mir-common-layout.xsl` | `mir/layout/common.xsl` |
| `mir-module` | `layout/mir-layout-utils.xsl` | `mir/layout/utils.xsl` |
| `mir-module` | `layout/mir-navigation.xsl` | `mir/layout/navigation.xsl` |
| `mir-module` | `license-filter.xsl` | `mir/editor/license-filter.xsl` |
| `mir-module` | `loc-dc2mods.xsl` | `mir/import/loc/dc2mods.xsl` |
| `mir-module` | `marc-tidy.xsl` | `mir/export/marc/tidy.xsl` |
| `mir-module` | `MARC21slimUtils.xsl` | `mir/export/marc/slim-utils.xsl` |
| `mir-module` | `mcr_directory.xsl` | `mir/derivate-page/directory.xsl` |
| `mir-module` | `mcr_error.xsl` | `mir/layout/error.xsl` |
| `mir-module` | `metadata/mir-abstract.xsl` | `mir/object-page/boxes/abstract.xsl` |
| `mir-module` | `metadata/mir-admindata-box.xsl` | `mir/object-page/boxes/admindata/box.xsl` |
| `mir-module` | `metadata/mir-breadcrumbs.xsl` | `mir/object-page/boxes/breadcrumbs.xsl` |
| `mir-module` | `metadata/mir-browse.xsl` | `mir/object-page/boxes/browse.xsl` |
| `mir-module` | `metadata/mir-citation.xsl` | `mir/object-page/boxes/citation.xsl` |
| `mir-module` | `metadata/mir-collapse-files.xsl` | `mir/object-page/boxes/collapse-files.xsl` |
| `mir-module` | `metadata/mir-epusta.xsl` | `mir/object-page/boxes/epusta.xsl` |
| `mir-module` | `metadata/mir-export.xsl` | `mir/object-page/boxes/export.xsl` |
| `mir-module` | `metadata/mir-file-upload.xsl` | `mir/object-page/boxes/file-upload.xsl` |
| `mir-module` | `metadata/mir-history.xsl` | `mir/object-page/boxes/history/box.xsl` |
| `mir-module` | `metadata/mir-metadata-box.xsl` | `mir/object-page/boxes/metadata/box.xsl` |
| `mir-module` | `metadata/mir-pdf-errorbox.xsl` | `mir/object-page/boxes/workflow/pdf-error.xsl` |
| `mir-module` | `metadata/mir-share.xsl` | `mir/object-page/boxes/share.xsl` |
| `mir-module` | `metadata/mir-thumbnail.xsl` | `mir/object-page/boxes/thumbnail.xsl` |
| `mir-module` | `metadata/mir-video.js.xsl` | `mir/object-page/boxes/videojs.xsl` |
| `mir-module` | `metadata/mir-viewer.xsl` | `mir/object-page/boxes/viewer.xsl` |
| `mir-module` | `metadata/mir-workflow-hook.xsl` | `mir/object-page/boxes/workflow/hook.xsl` |
| `mir-module` | `metadata/mir-workflow.xsl` | `mir/object-page/boxes/workflow/box.xsl` |
| `mir-module` | `metadata/mods-metadata-base.xsl` | `mir/object-page/boxes/base.xsl` |
| `mir-module` | `metadata/mods-metadata-page.xsl` | `mir/object-page/layout.xsl` |
| `mir-module` | `metadata/mods-metadata.xsl` | `mir/object-page/boxes.xsl` |
| `mir-module` | `metadata/static/mir-history-static.xsl` | `mir/object-page/boxes/history/static.xsl` |
| `mir-module` | `mets/mets-amd.xsl` | `mir/mets/amd.xsl` |
| `mir-module` | `mets/mets-dfg.xsl` | `mir/mets/dfg.xsl` |
| `mir-module` | `mets/mets-dfgProfile.xsl` | `mir/mets/dfg-profile.xsl` |
| `mir-module` | `mets/mets-iview.xsl` | `mir/mets/iview.xsl` |
| `mir-module` | `migrate-openaire.xsl` | `mir/migration/openaire.xsl` |
| `mir-module` | `mir-mods-utils.xsl` | `mir/mods/utils.xsl` |
| `mir-module` | `mir-solr.xsl` | `mir/solr/indexing/fields.xsl` |
| `mir-module` | `mir-utils.xsl` | `mir/utils/common.xsl` |
| `mir-module` | `mir2schemaOrg.xsl` | `mir/export/mods2schemaorg.xsl` |
| `mir-module` | `mods-addPreceding.xsl` | `mir/editor/mods-add-preceding.xsl` |
| `mir-module` | `mods-dc-meta.xsl` | `mir/object-page/head/dc-meta.xsl` |
| `mir-module` | `mods-highwire.xsl` | `mir/object-page/head/highwire.xsl` |
| `mir-module` | `mods-seo-meta.xsl` | `mir/object-page/head/seo-meta.xsl` |
| `mir-module` | `mods.xsl` | `mir/mods/object-types.xsl` |
| `mir-module` | `mods2csv.xsl` | `mir/export/mods2csv.xsl` |
| `mir-module` | `mods2dc-mode-dc.xsl` | `mir/object-page/head/mods2dc-mode-dc.xsl` |
| `mir-module` | `mods2dc.xsl` | `mir/export/dc/mods2dc.xsl` |
| `mir-module` | `mods2epicur.xsl` | `mir/export/mycoreobject2epicur.xsl` |
| `mir-module` | `mods2html.xsl` | `mir/mods/mods2html.xsl` |
| `mir-module` | `mods2marcxml.xsl` | `mir/export/marc/mods2marcxml.xsl` |
| `mir-module` | `mods2mods-classmapping.xsl` | `mir/export/mods2mods-class-mapping.xsl` |
| `mir-module` | `mods2oai_dc.xsl` | `mir/export/dc/mycoreobject2oai-dc.xsl` |
| `mir-module` | `mods2pica3.xsl` | `mir/export/mods2pica3.xsl` |
| `mir-module` | `mods2xMetaDissPlus.xsl` | `mir/export/mycoreobject2xmetadissplus.xsl` |
| `mir-module` | `modshitlist-external.xsl` | `mir/mods/hitlist-external.xsl` |
| `mir-module` | `mycoreobject-copyof.xsl` | `mir/editor/mycoreobject-copy-of.xsl` |
| `mir-module` | `mycoreobject-datacite-mir.xsl` | `mir/export/datacite/mycoreobject2datacite-base.xsl` |
| `mir-module` | `mycoreobject-migrate-name-displayform.xsl` | `mir/migration/mycoreobject-name-display-form.xsl` |
| `mir-module` | `mycoreobject-openaire.xsl` | `mir/export/datacite/mycoreobject2openaire.xsl` |
| `mir-module` | `mycoreobject-podcast.xsl` | `mir/export/mycoreobject2podcast.xsl` |
| `mir-module` | `mycoreobject-xml.xsl` | `mir/export/mycoreobject2xml.xsl` |
| `mir-module` | `new-author-created.xsl` | `mir/user/registration/new-author-created.xsl` |
| `mir-module` | `new-author-verified.xsl` | `mir/user/registration/new-author-verified.xsl` |
| `mir-module` | `orcid/mir-orcid-export-ui.xsl` | `mir/orcid/export.xsl` |
| `mir-module` | `orcid/mir-orcid-user-ui.xsl` | `mir/user/orcid-settings.xsl` |
| `mir-module` | `RDF-mods-journal-mir.xsl` | `mir/import/rdf-mods-journal.xsl` |
| `mir-module` | `relatedItem-subselect.xsl` | `mir/editor/related-item-subselect.xsl` |
| `mir-module` | `response-facets.xsl` | `mir/solr/response/facets.xsl` |
| `mir-module` | `response-mir-utils.xsl` | `mir/solr/response/utils.xsl` |
| `mir-module` | `response-mir.xsl` | `mir/solr/response/results.xsl` |
| `mir-module` | `response-person.xsl` | `mir/solr/response/person.xsl` |
| `mir-module` | `response-resultlist.xsl` | `mir/solr/response/resultlist.xsl` |
| `mir-module` | `response2mycoreobject.xsl` | `mir/solr/response/response2mycoreobject.xsl` |
| `mir-module` | `rules-helper.xsl` | `mir/acl/rules-helper.xsl` |
| `mir-module` | `strip-namespaces.xsl` | `mir/import/enrichment/strip-namespaces.xsl` |
| `mir-module` | `sword/dissemin-mods2mycore-mods.xsl` | `mir/sword/dissemin-mods2mycore-mods.xsl` |
| `mir-module` | `sword/jats2mods.xsl` | `mir/sword/jats2mods.xsl` |
| `mir-module` | `sword/mycoreobject2dissemin-status.xsl` | `mir/sword/mycoreobject2dissemin-status.xsl` |
| `mir-module` | `sword/ojsmets2mods.xsl` | `mir/sword/ojs-mets2mods.xsl` |
| `mir-module` | `toc/custom-toc-layouts.xsl` | `mir/object-page/boxes/toc/custom-layouts.xsl` |
| `mir-module` | `toc/mycoreobject-toc.xsl` | `mir/object-page/boxes/toc/box.xsl` |
| `mir-module` | `toc/render-toc.xsl` | `mir/object-page/boxes/toc/render.xsl` |
| `mir-module` | `toc/solr-facets2toc.xsl` | `mir/object-page/boxes/toc/solr-facets2toc.xsl` |
| `mir-module` | `toc/solr-fields4toc.xsl` | `mir/solr/indexing/fields4toc.xsl` |
| `mir-module` | `toc/toc-layouts2options.xsl` | `mir/editor/toc-layouts2options.xsl` |
| `mir-module` | `toc/toc-layouts2solr-json-facet-query.xsl` | `mir/object-page/boxes/toc/layouts2solr-json-facet-query.xsl` |
| `mir-module` | `user-profile/user-actions-base.xsl` | `mir/user/actions/base.xsl` |
| `mir-module` | `user-profile/user-actions-default.xsl` | `mir/user/actions/default.xsl` |
| `mir-module` | `user-profile/user-profile-attribute-utils.xsl` | `mir/user/attributes/utils.xsl` |
| `mir-module` | `user-profile/user-profile-attributes-base.xsl` | `mir/user/attributes/base.xsl` |
| `mir-module` | `user-profile/user-profile-attributes-defaults.xsl` | `mir/user/attributes/defaults.xsl` |
| `mir-module` | `user-profile/user-profile-attributes-orcid.xsl` | `mir/user/attributes/orcid.xsl` |
| `mir-module` | `user-profile/user-profile-attributes-owners-and-roles.xsl` | `mir/user/attributes/owners-and-roles.xsl` |
| `mir-module` | `user.xsl` | `mir/user/profile.xsl` |
| `mir-module` | `workflow-util.xsl` | `mir/object-page/boxes/workflow/utils.xsl` |
| `mir-module` | `xeditor-custom.xsl` | `mir/editor/xeditor-custom.xsl` |
| `mir-module` | `xeditor-mir-templates.xsl` | `mir/editor/xeditor-templates.xsl` |
| `mir-wizard` | `dbtypes2options.xsl` | `mir/wizard/db-types2options.xsl` |
| `mir-wizard` | `mir-wizard-layout.xsl` | `mir/wizard/layout.xsl` |
| `mir-wizard` | `MyCoReWizard.xsl` | `mir/wizard/form.xsl` |
| `mir-wizard` | `wizard-orm.xsl` | `mir/wizard/orm.xsl` |
| `mir-wizard` | `wizard-persistence.xsl` | `mir/wizard/persistence.xsl` |
| `mir-wizard` | `wizard-postprocessor.xsl` | `mir/wizard/postprocessor.xsl` |
| `mir-wizard` | `wizard.xsl` | `mir/wizard/results.xsl` |

</details>
