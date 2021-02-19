<table style="width:100%;">
<colgroup>
<col style="width: 4%" />
<col style="width: 19%" />
<col style="width: 13%" />
<col style="width: 16%" />
<col style="width: 26%" />
<col style="width: 13%" />
<col style="width: 4%" />
<col style="width: 0%" />
<col style="width: 0%" />
</colgroup>
<thead>
<tr class="header">
<th> </th>
<th>OOAPI endpoint</th>
<th>OOAPI attribuut</th>
<th>OOAPI omschrijving</th>
<th><span style="color: rgb(0,0,0);"><a href="https://osirisstudent.avans.nl/student_prdosi/OnderwijsCatalogusZoekExamenprogramma.do">Avans</a> (Osiris)</span></th>
<th><span style="color: rgb(0,0,0);"><a href="https://vu.nl/nl/studiegids/2017-2018/bachelor/a-b/aardwetenschappen/index.aspx?view=module&amp;origin=50051354&amp;id=50043615">Vrije Universiteit</a> (SAP)</span></th>
<th><span style="color: rgb(0,0,0);"><a href="https://www.rug.nl/ocasys/frw/vak/show?code=PSB3N-IO10">Rijksuniversiteit Groningen</a> (Progress)</span></th>
<th><a href="https://github.com/emrex-eu/" class="uri">https://github.com/emrex-eu/</a></th>
<th>ECTS spec?</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td>name</td>
<td>The name of this course</td>
<td><strong>Naam</strong><br />
Cursusnaam</td>
<td><p><strong>Naam</strong><br />
Cursusnaam</p></td>
<td><p><strong>Vaknaam</strong><br />
Cursusnaam</p></td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Uitgebreide vaknaam</strong><br />
Uitgebreidere naam?</td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td>courseId</td>
<td>Unique id of this course</td>
<td><strong>Cursus</strong><br />
<span>Cursuscode</span></td>
<td><p><strong>Vakcode</strong><br />
Vakcode</p></td>
<td><strong>Vakcode</strong><br />
<span>Vakcode</span></td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td>/courses/{courseId}</td>
<td>abbreviation</td>
<td><p>The abbreviation used to identify this course</p></td>
<td><p> </p></td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td>ects</td>
<td><p>The number of EC's that is earned when the course is completed successfully</p></td>
<td><strong>Studiepunten</strong> (ECTS)<br />
Aantal studiepunten (float)</td>
<td><strong>Credits</strong><br />
Aantal studiepunten (float)</td>
<td><strong>ECTS</strong><br />
Aantal studiepunten (integer/float?)</td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td><span style="color: rgb(38,50,56);">description</span></td>
<td><p>The description of this course</p></td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td>level</td>
<td><p>The level (from a limited list) of this course</p></td>
<td> </td>
<td><strong>Niveau</strong><br />
(integer?)</td>
<td><strong>Niveau</strong><br />
(string)</td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Categorie</strong><br />
?</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Cursustype</strong><br />
?</td>
<td> </td>
<td><strong>Vaksoort</strong><br />
bachelor/master</td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td>mainLanguage</td>
<td><p>The main language in which this course is given, RFC3066</p></td>
<td><strong>Voertaal</strong><br />
Taal (string)</td>
<td><strong>Voertaal</strong><br />
Taal (string)</td>
<td>Voertaal<br />
Talen (array?)</td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Aangeboden door</strong><br />
Instelling/faculteit/academie (array)</td>
<td><strong>Faculteit</strong><br />
Faculteit die het vak aanbiedt</td>
<td><strong>Faculteit</strong><br />
<span>Faculteit die het vak aanbiedt</span></td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Is onderdeel van</strong><br />
Opleiding waar cursus onderdeel van uitmaakt</td>
<td> </td>
<td><strong>Opgenomen in</strong><br />
<span>Opleiding waar cursus onderdeel van uitmaakt</span></td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Contactpersoon</strong><br />
Naam + tel + mail contactpersoon</td>
<td><strong>Coördinator</strong><br />
Vakcoördinator</td>
<td><strong>Coördinator</strong><br />
<span>Vakcoördinator</span></td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Examinator</strong><br />
Vakexaminator</td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td> </td>
<td>_links/lecturers</td>
<td><p>Links to the persons affiliated to this course as lecturer</p></td>
<td><strong>Docenten</strong><br />
Docenten die het vak geven (array)</td>
<td><strong><strong>Docenten</strong><br />
</strong>Docenten die het vak geven (array)</td>
<td><strong><strong>Docenten</strong><br />
</strong><span>Docenten die het vak geven (array)</span></td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Jaar</strong><br />
Cursusjaar</td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td>schedule<br />
<br />
<br />
</td>
<td><p>A description of the timeframes, when this course takes place</p></td>
<td><strong>Periode</strong><br />
Omschrijving periode/semester (string?)</td>
<td> </td>
<td><strong>Periode</strong><br />
<span>Omschrijving periode/semester (string?)</span><br />
<br />
</td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td><span>_links/schedules</span></td>
<td><span>Link to the list of schedules for this course</span></td>
<td> </td>
<td> </td>
<td><strong>Rooster</strong><br />
Link naar het rooster</td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Uren per week</strong><br />
Aantal uur per week (integer)</td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Aanvangsblok</strong><br />
Omschrijving aanvangsperiode (string?)</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td>format</td>
<td><p>The format in which this course is given</p></td>
<td><strong>Onderwijsvorm</strong><br />
Deeltijd/voltijd</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Opmerking</strong></td>
<td><strong>Overige informatie</strong><br />
(string)</td>
<td><strong>Opmerkingen</strong><br />
(string)</td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td>enrollment</td>
<td>The extra information that is provided for enrollment</td>
<td><strong>Aanmeldingsprocedure</strong><br />
(array)</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><p><strong>Plaatsingsprocedure</strong><br />
(array)</p></td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Aantal onvoldoende toetsen</strong><br />
?</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td>goals</td>
<td><p>The description of the main goal of this course</p></td>
<td><strong>Cursusdoelen</strong><br />
?</td>
<td><strong>Doel vak</strong><br />
Omschrijving vakdoelen</td>
<td><strong>Leerdoelen</strong><br />
Omschrijving leerdoelen (string)</td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><span><strong>Inhoud</strong><br />
<span>?</span></span></td>
<td><strong>Inhoud vak</strong><br />
Omschrijving van de vakinhoud</td>
<td><strong>Omschrijving</strong><br />
Omschrijving van het vak</td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><span><strong>Competenties</strong><br />
<span>?</span></span></td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td>requirements</td>
<td>The requirements needed to enter this course</td>
<td><span><strong>Ingangseisen</strong><br />
<span>?</span></span></td>
<td> </td>
<td><strong>Entreevoorwaarden</strong><br />
(string)</td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><span><strong>Ingangseisen toets</strong><br />
<span>?</span></span></td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><span><strong>Voorkennis</strong><br />
<span>?</span></span></td>
<td><strong>Vereiste voorkennis</strong><br />
Opsomming voorkennis (string)</td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><span><strong>Voorkennis kan worden opgedaan met</strong><br />
<span>?</span></span></td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Doelgroep<br />
</strong>Uitleg doelgroep (string)</td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><strong>Lesmethode(n)</strong><br />
De werkvormen (bv. hoorcollege, werkcollege)</td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td><span style="color: rgb(38,50,56);">literature</span></td>
<td><p>An overview of the literature that is used in this course</p></td>
<td><span><strong>Bronnen van zelfstudie</strong><br />
<span>?</span></span></td>
<td><strong>Literatuur<br />
</strong>Opsomming literatuur (string)</td>
<td><p><strong>Literatuur</strong><br />
Opsomming literatuur (array met titel, auteur, isbn, prijs)</p></td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><p><strong>Verpicht materiaal</strong><br />
<span>?</span></p></td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><span><strong>Aanbevolen materiaal</strong><br />
<span>?</span></span></td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><span><strong>Kosten</strong><br />
<span>?</span></span></td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td><span><strong>Werkvormen</strong><br />
(array)</span></td>
<td><strong>Onderwijsvorm</strong><br />
Opsomming van de onderwijsvormen (string)</td>
<td><strong>Onderwijsvorm</strong><br />
(string)</td>
<td> </td>
<td> </td>
</tr>
<tr class="even">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td>exams</td>
<td><p>A description of the way exams for this course are taken</p></td>
<td><span><strong>Toetsen</strong><br />
(array)</span></td>
<td><strong>Toetsvorm</strong><br />
Uitleg toetsvorm (string)</td>
<td><strong>Toetsvorm</strong><br />
(string)</td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td> </td>
<td><span>/courses/{courseId}</span></td>
<td>link</td>
<td><p>The url containing the address of the website with more information about the course</p></td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
</tbody>
</table>


