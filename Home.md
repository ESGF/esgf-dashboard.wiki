Welcome to the esgf-dashboard wiki!<div class="container" id="top">
      <h2>ESGF Dashboard</h2>
<p>The ESGF Dashboard system provides a distributed and scalable monitoring framework responsible for capturing usage metrics at the single site level, at the ENES archive level and at the global ESGF level. The Dashboard collects and stores a high volume of heterogeneous metrics, covering aggregated cross and project-specific download statistics as well as the status of the federated archive in terms of published datasets, models and institutes involved.</p>
<p>The Dashboard has a plug-in based architecture composed by (i) an Information Provider, responsible to collect an extended set of data usage information, (ii) a data warehouse system, (iii) a GUI to visualize statistics through a centralized approach.</p>



<h3><a href="http://adm07.cmcc.it/esgf-desktop/HomeDesktop.action">Visit the dashboard →</a></h3>
<p>The ESGF Dashboard extends the functionalities provided by the data node adding
"monitoring-based" features. It extends the data node by providing a back-end
monitoring system and a front-end user interface for monitoring purposes.</p>
<h3>Architecture</h3>
<p>The module consists of three major components: the user interface, the
information provider and the dashboard catalog. The user interface (front-end
part) provides several views at different levels (global, peer group, host and
service). The information provider (back-end part) periodically collects the
metrics information (i.e. service availability, failure type, etc.) about the
P2P infrastructure. The dashboard catalog (back-end part) is a new part of the
esgcet database modeling the most relevant dashboard-related concepts. A new
namespace has been created to properly manage the new tables</p>
<p><img alt="ESGF architecture diagram" src="http://aims.llnl.gov/esgf-site/media/images/dashboardarch.png"></p>
<h3>Usage</h3>
<h4>Configuring the Dashboard</h4>
<p>The dashboard does not require any configuration.
The needed pieces of information about the P2P infrastructure are provided by
the node manager (through the registration.xml file) and are automatically
extracted and stored into the dashboard catalog by the information provider.
Anyway, if the geolocation information (latitude, longitude and city)
automatically provided by the geoip library are not sufficiently accurate, they
can be changed in the esgf.properties file. The two properties about the
geolocation are:</p>
<ul>
<li><code>node.geolocation.lat</code></li>
<li><code>node.geolocation.lon</code></li>
</ul>
<h4>Starting/Stopping the Dashboard components</h4>
<p>The information provider can be started/stopped running the following command:</p>
<pre><code>[root@adm07 bin]# ./ip.service
Usage: ./ip.service {start|stop|status|restart|version}
</code></pre>
<h4>Logging</h4>
<p>The information provider stores all the information into two log files:</p>
<pre><code>/var/log/esgf-dashboard-ip.log = it contains all of the log information since the first run
/var/log/esgf-dashboard-ip.log.last = it contains all of the log information related just to the last run
</code></pre>
<h4>Useful queries</h4>
<p>Here is a list of useful queries related to the Dashboard.</p>
<ul>
<li>
<p>Get the older statistics timestamp stored into the database:</p>
<pre><code>esgcet=# select max(timestamp) from service_status;
max = 2012-01-17 17:36:44.894609
</code></pre>
</li>
<li>
<p>Get the last statistics timestamp stored into the database:</p>
<pre><code>esgcet=# select max(timestamp) from service_status;
min = 2012-01-12 22:50:40.703723
</code></pre>
</li>
<li>
<p>Remove statistics older than a specific timestamp:</p>
<pre><code>esgcet=# delete from service_status where timestamp &amp;lt; '2012-01-13';
DELETE 45
</code></pre>
</li>
<li>
<p>Check again the new 'older' timestamp:</p>
<pre><code>esgcet=# select min(timestamp) from service_status;
min = 2012-01-13 00:02:07.010275
</code></pre>
</li>
</ul>      <hr>
 