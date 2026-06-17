Thu. 18.06.2026:
	- install github CLI wiht apt install gh
	- gh auth login then open browser to login :D
	- gh repos list to view all my repos displayed in json in the console
	- gh repos list \| awk '{print $1}' to show only the first column
	- gh repo list \| awk '{print $1}' \| while read RepoName do; gh repo edit $RepoName -visibility private; done to automatically turn all repos to private repos
	- gh create NewRepoName --public to create new repo
	- gh repo --help to view subcommands and flags
	- gh repo view $(gh repo list --json nameWithOwner --jq '.[0].nameWithOwner')
