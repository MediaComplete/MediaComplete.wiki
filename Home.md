# Media Complete

API docs are available at: https://mediacomplete.github.io/Documentation/API

### External Resources
Our project uses a number of 3rd party libraries and services to achieve its goal. 
External Services:
<table>
  <tr><th class="short">Service</th><th>Usage</th><th class="short">Reference</th></tr>
  <tr><td class="short">Doreso</td><td>Identifies music files based on audio data</td><td class="short">http://doreso.com, http://developer.doreso.com/doc3.html</td></tr>
  <tr><td class="short">Spotify</td><td>Provides metadata once we've identified a song</td><td class="short">https://developer.spotify.com/web-api/</td></tr>
</table>

Third Party Libraries:
<table>
  <tr><th>Library</th><th>Usage</th><th>Reference</th></tr>
  <tr><td>Microsoft .NET / WPF</td><td>Provides the runtime and GUI infrastructure for the application</td><td>https://msdn.microsoft.com/en-us/library/ms754130(v=vs.110).aspx</td></tr>
  <tr><td>NAudio</td><td>Provides utilities for playing music</td><td>https://github.com/naudio/NAudio</td></tr>
  <tr><td>FFMPEG</td><td>Samples and converts audio for identification</td><td>https://ffmpeg.org/</td></tr>
  <tr><td>Taglib#</td><td>Allows us to read and edit music metadata</td><td>https://github.com/mono/taglib-sharp</td></tr>
  <tr><td>M3U.NET</td><td>Allows reading and writing of playlist files (Note - we currently own this project as well - Github coming soon)</td><td>https://www.nuget.org/packages/M3U.NET/</td></tr>
  <tr><td>MultiSelectTreeView</td><td>A more customizable treeview UI element</td><td>https://github.com/dg9ngf/MultiSelectTreeView</td></tr>
  <tr><td>Json.NET</td><td>A library for parsing JSON responses from the webservices we access</td><td>http://www.newtonsoft.com/json</td></tr>
  <tr><td>Lucene.NET</td><td>A searching library for quickly finding songs in the user's library</td><td>https://lucenenet.apache.org/</td></tr>
  <tr><td>Autofac</td><td>A library to abstractly expose services throughout our application</td><td>http://autofac.org/</td></tr>
  <tr><td>NUnit</td><td>A more advanced test library than the out-of-the-box unit tests.</td><td>http://nunit.org/</td></tr>
  <tr><td>Moq</td><td>A mocking framework for our unit tests</td><td>http://www.moqthis.com/</td></tr>
  <tr><td>SHFB (Sandcastle)</td><td>Generates API docs for our Lib project</td><td>https://github.com/EWSoftware/SHFB</td></tr>
</table>

<style>
table {
  width: 100%;
}
.short {
  width: 25%;
}
</style>