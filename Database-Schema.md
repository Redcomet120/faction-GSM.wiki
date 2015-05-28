Data:
	user: {
		uid: number
username: string
		password: hash
modified: Date time
date created: Date time
	}
	server: {
		sid: number not null
		manifest: string not null unique
		name: string not null unique
		mods: [mods] 
		client : string 
		game: string not null
		desc: string 
		gameVer: string
		lastRun: Date time 
		created: Date time not null
		lastBackup: Date time
	}
	mod: {
		mid: number
		name: string
		version: string
		mcversion: string
		file: string
		wiki: string
	}
	comments: {
		?
	}
