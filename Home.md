# NHL-Utils

## fetch-live-game
    
    ./fetch-live-game --help
    Fetch an NHL report bouquet, with live snapshots if requested.
    Usage: ./fetch-live-game -h|--help | -V|--version | [ -v|--verbose | -d|--debug ] [ --live ] [--sleep SLEEP] GAME-ID
    Options:
        -h|--help                Print this message and exit
        -V|--version             Print the version
        -v|--verbose             sets verbosity on
        -d|--debug               sets debug mode on (turns set -x on)
        -l|--live                continuously download files as in "live broadcast"
        -s|--sleep SLEEP         sleep SLEEP seconds before polling again (default 5)
    Arguments:
        GAME-ID                  NHL game ID (4-digit season, 2-digit stage, 4-digit game id)
