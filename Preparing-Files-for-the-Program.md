# Using the Correct CSV headings

Depending on the function you would like to perform (Update, Mint, Reserve), there may be some adjustment to headings that you would need to make before using the python program. There may be instances where you will receive a request for a DOI Update/Mint where the headings are incorrect. The chart below will describe each heading that is required for DOIs, as well as recommended headings that you should use when possible, for DOI Updates and Minting. 

**Important: For all dates, format them in the 'YYYY-MM-DD' format. For all people, format their names in 'Last Name, First Name Middle Initial/Middle Name|ORCID' (ex: 'Tvrdy, Peyton C|https://orcid.org/0000-0002-9720-4725').**

<table align="center" class="table table-bordered table-hover" style="border: 2px solid rgb(221, 221, 221);">
	<thead>
		<tr>
			<th class="ck_border" scope="col" style="border: 2px solid rgb(221, 221, 221); text-align: center; padding: 10px;"><span style="font-size:14px;"><strong>Required Header</strong></span></th>
			<th class="ck_border" scope="col" style="border: 2px solid rgb(221, 221, 221); text-align: center; padding: 10px;"><span style="font-size:14px;"><strong>Definition</strong></span></th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">ROSAP_URL</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Where the DOI will redirect to</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">sm:Creator OR&nbsp;</span>
			<p><span style="font-size:14px;">sm:Corporate Creator</span></p>
			</td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Creator of the item/resource</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;">
			<p><span style="font-size:14px;">Title</span></p>
			</td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Title of item/resource</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;">
			<p><span style="font-size:14px;">sm:Corporate Publisher</span></p>
			</td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Publisher of the item/resource</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Published Date</span><span style="font-size:14px;"></span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Date of Publication of item/resource</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;">
			<p><span style="font-size:14px;">sm:Format</span></p>
			<span style="font-size:14px;"></span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Format of the item/resource</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;"></span>
			<p><span style="font-size:14px;">sm:Resource Type</span></p>
			<span style="font-size:14px;"></span><span style="font-size:14px;"></span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Resource type of the item/resource from Workroom.</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); text-align: center; padding: 10px;"><span style="font-size:14px;"><strong>Optional Headings</strong></span><span style="font-size:14px;"></span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); text-align: center; padding: 10px;"><span style="font-size:14px;"><strong>Definition</strong></span><span style="font-size:14px;"></span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Workroom ID</span><span style="font-size:14px;"></span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Workroom Accession Number (ex: 99001)</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">ROSAP ID or&nbsp;ROSAP_ID</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">CDC SWAT ID (ex: dot:23812)</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">sm:Collection</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Collection Name [must match collection value in constants.py]</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">sm:Digital Object Identifier</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">DOI (required for updates/mints, not required for reserves)</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Alternative Title</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Alternative Title of item/resource</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">sm:Creator<span style="font-size:14px;"><span style="font-size:14px;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</span></span></span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size: 14px;">Person creator of item/resource [Optional if&nbsp;<span style="font-size:14px;">sm:Corporate Creator recorded]; [If recording ORCID iD separate ID with | character, ex: Doe, Jane|0000-0000-0000-1234]</span></span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">sm:Corporate Creator</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size: 14px;">Corporate creator of item/resource [<span style="font-size: 14px;">Optional if&nbsp;<span style="font-size:14px;">sm:Creator recorded]</span></span></span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">sm:Corporate Contributor</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Corporate contributor of item/resource</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">sm:Contributor</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Person contributor of item/resource&nbsp;<span style="font-size: 14px;"><span style="font-size:14px;">[If recording ORCID iD separate ID with &quot;|&quot;/pipe character, ex: Doe, Jane|0000-0000-0000-1234]</span></span></span></td>
		</tr>
<tr>
<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Personal Publisher(s)</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Used for when a personal publishes a resource independently of a corporate entity (Rare).</span></td>
</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">sm:Key words</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Keywords separated by a new line character or &quot;, &quot;</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">sm:Report Number</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">This is the USDOT report number. If there is more than one report number, please separate with a &quot;;&quot; character (ex: FAA-1234;USDOT 123904)</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Grants, Contracts, Cooperative Agreements&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">This is where you record any and all contract numbers. If there is more than one contract number, please separate with a &quot;;&quot; character (ex: 69123d2958DF;38902375). Please do not include any uneeded chararacters or words (ex: USDOT&nbsp;<span style="font-size:14px;">69123d2958DF --&gt;&nbsp;<span style="font-size:14px;">69123d2958DF)</span></span></span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">sm:ResearchHub ID</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">This is for the ResearchHub Display ID</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Content Notes</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size: 14px;">This is for your Public Note/Content Note. This information is recorded as &quot;Technical Information,&quot; so it should be information about the object&#39;s record. It should not be the abstract.</span></td>
		</tr>
<tr>
<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Copyright Date</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size: 14px;">This column is contains the date the resource was put into copyright or public domain in 'YYYY-MM-DD' format.</span></td>
</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">ISSN</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">The ISSN field is for international Standard Series Numbers (ISSN) for that resource.&nbsp;</span></td>
		</tr>
<tr>
<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">TRIS</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">The TRIS field is for the Transportation Research Information Services (TRIS) Database Accession Number.</span></td>
</tr>
<tr>
<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">OCLC</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">The OCLC field is for OCLC Number of the resource.</span></td>
</tr>
<tr>
<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">ISBN</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">The ISBN field is for International Standard Book Number of the resource.</span></td>
</tr>
<tr>
<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Date Captured</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">The Data Captured field contains the date the resource was initially cataloged in the NTL Workroom System in 'YYYY-MM-DD' format.</span></td>
</tr>
<tr>
<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Date Modified</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">The Data Captured field contains the date the resource was last modified in the NTL Workroom System by NTL Staff in 'YYYY-MM-DD' format.</span></td>
</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Description</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">This is for the Abstract.</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Language</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">This is for the language of your item/resource</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Rights Statement</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">This field is where you would include any licensing and copyright information about the resource. For works that are covered using Creative Commons licenses, include the license URI in this field. For items in the public domain, use "Public Domain."</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Contracting Officer</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">This is the Contracting Officer for the resource. ORCIDs may be included here after a &quot;|&quot; pipe character.</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">sm:Edition</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">This field is for the edition/version of your item/resource</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">Series Name</span></td>
			<td class="ck_border" style="border: 2px solid rgb(221, 221, 221); padding: 10px;"><span style="font-size:14px;">This is where the item/resource&#39;s series information is recorded&nbsp;[must match series value in constants.py].</span></td>
		</tr>
	</tbody>
</table>
