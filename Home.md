Welcome to the esgf-dashboard wiki!<div class="container" id="top">
      <h2>ESGF Dashboard</h2>
<p>The ESGF Dashboard system provides a distributed and scalable monitoring framework responsible for capturing usage metrics at the single site level, at the ENES archive level and at the global ESGF level. The Dashboard collects and stores a high volume of heterogeneous metrics, covering aggregated cross and project-specific download statistics as well as the status of the federated archive in terms of published datasets, models and institutes involved.</p>
<p>The Dashboard has a plug-in based architecture composed by (i) an Information Provider, responsible to collect an extended set of data usage information, (ii) a data warehouse system, (iii) a GUI to visualize statistics through a centralized approach.</p>
<h3>Dashboard Information Provider</h3>
<p>The Information Provider, included into the ESGF software stack, can be configured to collect information at the single site level (data node) or to gather statistics from other nodes (collector node).</p>
<p>At the data node level, it retrieves the THREDDS web catalog downloads information, discovers the related metadata from the SOLR service on the reference ESGF index node and aggregates the data into the storage database. At the collector node level, instead, the Information Provider federates the local statistics by querying the ESGF REST APIs service of a set of data nodes.</p>
<p>An extension of the esgcet database was required to properly catalog a huge collection of data and to extract relevant and reliable information to be used as solid support for decision-makers. To this purpose, the data warehouse, supporting the Information Provider, includes not only logging information but also project-specific metadata, geolocation of the clients, status of the published datasets and so on.</p>
<p>All the downloads information gathered on the data nodes are properly processed by an Extraction-Transformation-Loading (ETL) system included in the ESGF Dashboard and ingested into the data warehouse to be collected through the ESGF REST APIs service by the reference collector node.</p>
<h4><a href="https://github.com/ESGF/esgf-stats-api">esgf-stats-api github repository →</a></h4>
<h3>Dashboard user interface</h3>
<p>The system offers an analytics web interface enriched with a set of simple and attractive graphical widgets (e.g. charts, maps, reports) giving the users a comprehensive view about data usage statistics.</p>
<p>The ESGF Dashboard UI is as web application installed on a collector node through which the user can access the different metrics/statistics.</p>
<p>The visualized statistics resulting from the aggregation process of the Information Provider are:<br>
* total volume of the downloads;<br>
   * total number of the downloads;<br>
   * total number of successful downloads;<br>
   * total number of downloads related to a replicated file;<br>
   * average duration of the download time.</p>
<p>All these metrics are visualized through intuitive and interactive widgets.</p>
<h4><a href="https://github.com/ESGF/esgf-dashboard-ui">esgf-dashboard-ui github repository →</a></h4>
<h4><a href="http://esgf-ui.cmcc.it:8080/esgf-dashboard-ui/pages/index.html">Visit the dashboard user interface →</a></h4>
