This page contains all the routes available to regular users that require authentication.
> NOTE: Authentication is done by submitting the following data in your POST request:
> ```json
>{
>    "id": "my_user_id",
>    "password": "my_password"
>}
>```
> Incorrect information will return a `403 FORBIDDEN`

### Mods
<table>
<colgroup>
<col style="width: 1%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 34%" />
<col style="width: 54%" />
</colgroup>
<thead>
<tr class="header">
<th>Method</th>
<th>Route</th>
<th>Action</th>
<th>Returns</th>
<th>Expected Data</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>POST</td>
<td>/api/v1/mods</td>
<td>Uploads and registers a mod</td>
<td><code>200 OK</code> - The mod has been registered and data has been returned<br> <code>400 BAD REQUEST</code> - The mod had no <code>file</code> zipfle multipart content<br> <code>400 BAD REQUEST</code> - POST request was missing a parameter, see reponse for more information</td>
<td><pre><code class="highlight highlight-source-json">{ 
    "title": "mod name", 
    "authors": ["author_id", "author_id"], 
    "tagline": "short description of the mod", 
    "description": "long description of the mod", 
    "website": "website for more info about the mod" 
    // OPTIONAL: 
    "icon": "URL to an icon image", 
    "status": "development status of the mod" 
}</code></pre> + A multipart zipfile <code>file</code></td>
</tr>
<tr class="even">
<td>PATCH</td>
<td>/api/v1/mods/<mod_id></td>
<td>Edits a mod</td>
<td><code>200 OK</code> - The mod has been edited and data has been returned<br> <code>400 BAD REQUEST</code> - The mod had no <code>file</code> zipfle multipart content<br> <code>404 NOT FOUND</code> - A mod with id <code>mod_id</code> was not found on the server</td>
<td><pre><code class="highlight highlight-source-json">{
    // ALL OPTIONAL
    "title": "mod name",
    "authors": ["author_id", "author_id"],
    "tagline": "short description of the mod",
    "description": "long description of the mod",
    "website": "website for more info about the mod"
    "icon": "URL to an icon image",
    "status": "development status of the mod"
}</code></pre> + A multipart zipfile <code>file</code></td>
</tr>
<tr class="odd">
<td>POST</td>
<td>/api/v1/mods/<mod_id>/reviews</td>
<td>Create a review</td>
<td><code>200 OK</code> - A review was placed<br> <code>400 BAD REQUEST</code> - A POST parameter was missing from the request body<br> <code>404 NOT FOUND</code> - A mod with id <code>mod_id</code> was not found on the server</td>
<td><pre><code class="highlight highlight-source-json">{
    "author": "your username",
    "content": "review content",
    "rating": 5  // Integer between 0 and 5
}</code></pre></td>
</tr>
</tbody>
</table>