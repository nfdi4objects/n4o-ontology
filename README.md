# NFDI4O Objects Ontology, Object Biography, Minimal Dataset

Primäres Ziel ist der Aufbau einer von der NFDI4Objects getragenen sogenannten N4O Objects Ontology (N4O OO) - eine auf dem CIDOC-CRM basierende Anwendungsontologie - für den in Task Area 5 "Storage, Access and Dissemination" entwickelten [Wissensgraphen](https://github.com/nfdi4objects/n4o-graph) sowie eines Objekt-Kerndatenschemas (N4O OCMDP), um die heterogenen Daten des multidisziplinären Konsortiums zusammenzuführen. Die Entwicklung des Minimaldatensatzes und der N4O Objects Ontology als dessen RDF-Umsetzung für Anwendungen des Semantic Web werden vor allem durch das fachliche Arbeitsprogramm der Task Areas 1-4 “Documentation”, “Collecting”, “Analysis & Experiments” sowie “Protecting” bestimmt. Es werden dabei Themengebiete wie Fund und Ausgrabung, (digitale) Rekonstruktion und Annotation, Sammlung und Provenienzforschung, Kunstgeschichte, Restaurierung/Konservierung, Laboranalysen (Genombestimung, Datierung, Materialbestimmung u.s.w.), statistische Analysen, Bauforschung oder auch Denkmalpflege berührt. 
Die Koordination und forschungsgetriebene Umsetzung erfolgt in der Temporary Working Group ["N4O Object Core Metadata Profile (OCMDP) & Material Cultural Heritage Crosswalk Ontology (MaCHeCO)"](https://www.nfdi4objects.net/portal/twgs/twg2024-1_omds_oo/) sowie im Rahmen der Bearbeitung von [Use Cases](https://nfdi4objects.wisski.data.fau.de/use_cases) innerhalb der Forschungsumgebung [WissKI](https://wiss-ki.eu/) am FAU Competence Center for Research Data and Information, die bei der Entwicklung, Implementierung und Erprobung von Ontologie und Datenmodellen anhand von aussagekräftigen Beispielobjekten zum Einsatz kommt. Über aktive Mitarbeit in dieser freuen wir uns sehr!

In Task Area 6 "Qualification, Integration, Harmonisation" entwickeln das Competence Center for Research Data and Information der FAU Erlangen-Nürnberg und die Klassik Stiftung Weimar in enger Zusammenarbeit mit dem Konsortium eine integrierte Wissensbasis über Objekte. Dabei entsteht u. a. auf Grundlage bestehender Modelle und Standards ein CIDOC-CRM basiertes Datenmodell zur Beschreibung und Repräsentation von Objektbiografien (ObjectBiography). WissKI als Forschungsumgebungssoftware dient der Implementierung und der Erprobung der Tragfähigkeit anhand von Beispieldaten. 

Um die Transparenz und Nachnutzbarkeit des Objektbiografie-Datenmodells zu gewährleisten, werden neben der Ontologie und den WissKI Pathbuilder Templates auch eine tabellarische Dokumentation des Datenmodells sowie die bei seiner Erprobung entstandenen RDF-Daten bereitgestellt. Der Feldkatalog dokumentiert die Erfassungsfelder in ihrem fachlichen Kontext, die zugrunde liegenden semantischen Pfade, Beispielwerte, Kardinalitäten sowie die für die Implementierung in WissKI relevanten Identifikatoren. Die veröffentlichten RDF-Daten ermöglichen es, die praktische Anwendung der semantischen Modellierungsmuster anhand konkreter Objektbiografien nachzuvollziehen, eigene SPARQL-Abfragen zu entwickeln und die Modellierungsmuster auch unabhängig von WissKI in anderen Forschungsdateninfrastrukturen nachzunutzen.
 
Inhalte des Repositorys

- die N4O Objects Ontology in OWL
- WissKI Pathbuilder Templates mit dem Datenmodell der Objektbiografie bzw. Object Biography & Minimaldatensatz bzw. Minimal Dataset in XML sowie eine tabellarische Dokumentation des Objektbiografie-Datenmodells (Feldkatalog) im XLSX- und CSV-Format mit Feldbezeichnungen, Beispielwerten, semantischen Pfaden, Kardinalitäten, WissKI Field IDs und weiteren technischen Angaben.
- Einen RDF-Export aus dem Triplestore (GraphDB) der WissKI-Entwicklungsinstanz mit den im Rahmen der Use Cases erfassten Objektbiografien als Anwendungsbeispiele für die semantischen Modellierungsmuster.
- Folien mit Erläuterungen zur Ontologie- und Datenmodellentwicklung

Publikationen in NFDI4Objects finden sich hier bei [Zenodo](https://zenodo.org/communities/nfdi4objects/records?q=&l=list&p=1&s=10&sort=newest).

Neben der hier dokumentierten N4O OO gibt es unter <https://nfdi4objects.github.io/crm-rdf-ap/> ein Anwendungsprofil von CIDOC-CRM in RDF für den NFDI4Objects Knowledge Graphen. Die genaue Abstimmung steht noch aus.


## Nachnutzung, Lizenzierung und Zitierweise (Reuse and Citation)

Die in diesem Repository bereitgestellten Materialien dienen der sammlungs-, institutions- und disziplinübergreifenden Nachnutzung der im Rahmen von NFDI4Objects entwickelten Ontologie und Datenmodelle. Sie können als Grundlage für die semantische Erschließung von Objekten und deren Biografien, die Integration heterogener Forschungsdaten sowie die Entwicklung eigener ontologiebasierter Forschungsumgebungen herangezogen werden.

Die Bereitstellung in unterschiedlichen Formaten ermöglicht sowohl die unmittelbare Nachnutzung in WissKI als auch die systemunabhängige Übertragung der semantischen Modellierungsmuster auf andere Anwendungen und Forschungsdateninfrastrukturen.

### Lizenzierung (License)

Sofern nicht anders angegeben, stehen die im Rahmen von NFDI4Objects entwickelten und in diesem Repository bereitgestellten Materialien unter der Lizenz [Creative Commons Namensnennung – Nicht-kommerziell – Weitergabe unter gleichen Bedingungen 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/).

Dies umfasst insbesondere:

- die N4O Objects Ontology,
- die Datenmodelle Object Biography und Minimal Dataset,
- die WissKI Pathbuilder Templates und korrespondierender Feldkatalog für das Datenmodell Objektbiografien,
- die tabellarischen Datenmodelldokumentationen,
- die zur Veranschaulichung der Modellierungsmuster bereitgestellten RDF-Beispieldaten, soweit die entsprechenden Rechte vorliegen,
- die begleitenden Dokumentationsmaterialien.

Die Materialien dürfen unter den Bedingungen der Lizenz für nichtkommerzielle Zwecke vervielfältigt, weitergegeben, angepasst und weiterentwickelt werden. Dabei sind die Urheberschaft und die Quelle anzugeben, vorgenommene Änderungen kenntlich zu machen und veröffentlichte Bearbeitungen unter derselben oder einer kompatiblen Lizenz bereitzustellen.

Eingebundene externe Ontologien, Vokabulare, Normdaten und Materialien Dritter unterliegen weiterhin ihren jeweiligen Lizenz- und Nutzungsbedingungen.

### Zitierweise (Citation)

Bei der wissenschaftlichen und technischen Nachnutzung der Ontologie, der Datenmodelle, ihrer Implementierungen und Dokumentationen sowie der bereitgestellten RDF-Beispieldaten bitten wir um eine entsprechende Quellenangabe.

Für die Zitierung wird empfohlen, die jeweils verwendete Version bzw. den jeweiligen Entwicklungsstand anzugeben. Sofern versionierte Veröffentlichungen mit einem Digital Object Identifier (DOI) vorliegen, sollte vorzugsweise der DOI der konkret nachgenutzten Version verwendet werden.

**Empfohlene Zitierweise:**

Wagner, Sarah/Gerber, Anja/Görz, Günther (2026): *NFDI4Objects – N4O Objects Ontology, Object Biography and Minimal Dataset*. Version [Versionsnummer bzw. Entwicklungsstand]. NFDI4Objects, Task Area 6. https://github.com/nfdi4objects/n4o-ontology.

Bei der Nachnutzung einzelner Bestandteile sollte zusätzlich die Bezeichnung der jeweiligen Ressource angegeben werden, beispielsweise „Object Biography – Field Catalogue“ oder „Object Biography – WissKI Pathbuilder Template“.

## Ansprechpartnerinnen:

Dr. Sarah Wagner  
Friedrich-Alexander-Universität Erlangen-Nürnberg  
sarah.wagner@fau.de

Anja Gerber  
Klassik Stiftung Weimar  
anja.gerber@klassik-stiftung.de

