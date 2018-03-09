# How to use cloc with .clocignore
`cloc --exclude-dir=$(tr '\n' ',' < .clocignore) .`