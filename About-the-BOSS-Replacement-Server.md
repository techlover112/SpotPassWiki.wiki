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
`task create <App ID> --id <Task ID> --title-id <Title ID> [--status <open or close>] [--interval <Interval in seconds>] [--priority <NPPL priority>] [--desc <description>]` | Create task with given parameters
`task delete <App ID> <Task ID>` | Delete given task

# `file` (Wii U) Commands
Command | Action
--- | ---
`file ls <App ID> <Task ID> [-c country] [-l language] [-a] [--json]` | List files for given task, country, and language. `-a` lists files for all countries and languages.
`file view <App ID> <Task ID> <Data ID> [--json]` | Show details for given file
`file download <App ID> <Task ID> <Data ID> [-d]` | Download given file. `-d` decrypts file before saving it.
`file create <App ID> <Task ID> --name <name> --type <Message or AppData> --file <input file path> [--country <countries>] [--lang <languages>] [--attribute1 <attribute1>] [--attribute2 <attribute2>] [--attribute3 <attribute3>] [--desc <description>] [--name-as-id] [--notify-new <target>] [--notify-led]` | Create file with given parameters
`file delete <App ID> <Task ID> <Data ID>` | Delete specified file

# `file-3ds` (3DS) Commands
Command | Action
--- | ---
`file ls <App ID> <Task ID> [-c country] [-l language] [-a] [--json]` | List files for given task, country, and language. `-a` lists files for all countries and languages.
`file view <App ID> <Task ID> <Data ID> [--json]` | Show details for given file
`file download <App ID> <Task ID> <Data ID> [-d]` | Download given file. `-d` decrypts file before saving it.
`file create <App ID> <Task ID> --name <Name> --title-id <Title ID> --content-datatype <type (a number)> --ns-Data-Id <number from file> --version <version> --file <input file path> [--country <countries>] [--lang <languages>] [--attribute1 <attribute1>] [--attribute2 <attribute2>] [--attribute3 <attribute3>] [--desc <description>] [-m] [-n]` | Create file with given parameters. `-m` notifies only privileged titles, `-n` creates file without contents.
`file delete <App ID> <Task ID> <Data ID>` | Delete specified file

# `import` Command
Command | Action
--- | ---
`import seed` | Fill database with existing XML task sheets in `seeding/tasksheets/` and matching files in `seeding/files/`.