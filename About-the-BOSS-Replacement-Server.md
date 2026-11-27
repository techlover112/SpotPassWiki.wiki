Enthusiasts (specifically Pretendo Network developers) have created a replacement [SpotPass server](../../../BOSS). I've tweaked it a bit. For this wiki, I will assume that you are using my version or a fork of it. Here's the basics of that replacement server. It uses gRPC to connect to a controlling computer. Once you have the server set up (as detailed in the repo), you can use the following commands:
# `app` Commands
Command | Action
--- | ---
`app ls [--json]` | List all known BOSS/SpotPass apps
`app view <App ID> [--json]` | List details (including known tasks) for given App ID

# `task` Commands
Command | Action
--- | ---
`task ls <App ID> [--json]` | List all tasks on server for a given App ID
`task view <App ID> <Task ID> [--json]` | Show files for specified task
`task create <App ID> --id <Task ID> --title-id <Title ID> [--status <open or close>] [--interval <Interval in seconds>] [--priority <NPPL Priority>] [--desc <Description>]` | Create task with given parameters
Still in progress