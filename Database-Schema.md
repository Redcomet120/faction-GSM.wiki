<h3>Users</h3>
<ul><li>uid: number</li>
<li>username: string</li>
<li>password: hash</li>
<li>modified: Date time</li>
<li>date created: Date time</li>
</ul>
<h3>Server</h3>
<ul><li>uid: number not null</li>
<li>manifest: string not null unique</li>
<li>name: string not null unique</li>
<li>mods: [mods] </li>
<li>client : string </li>
<li>game: string not null</li>
<li>desc: string </li>
<li>gameVer: string</li>
<li>lastRun: Date time </li>
<li>created: Date time not null</li>
<li>lastBackup: Date time</li></ul>
<h3>mod</h3>
<ul><li>mid: number</li>
<li>name: string</li>
<li>version: string</li>
<li> mcversion: string</li>
<li>file: string</li>

	}
	comments: {
		?
	}
