`Welcome to the Modules-tar wiki!`


`#!/bin/bash`

`# File containing the npm dependency tree in JSON format`
`JSON_FILE="npm-dependencies.json"`

`# Check if the JSON file exists`
`if [[ ! -f "$JSON_FILE" ]]; then`
    `echo "Error: $JSON_FILE not found. Please run 'npm ls --json > npm-dependencies.json' first."`
    `exit 1`
`fi`

`# Extract all tarball URLs from the JSON file`
`tarball_urls=$(grep -o '"resolved": "[^"]*' "$JSON_FILE" | awk -F'"' '{print }')`

`# Save URLs to a file`
`echo "$tarball_urls" > tarball-urls.txt`
`echo "Tarball URLs saved to tarball-urls.txt"`

`# Download each tarball using curl`
`while IFS= read -r url; do`
    `# Extract the file name from the URL`
    `file_name=$(basename "$url")`
    `echo "Downloading $file_name from $url"`

    `# Download the file`
    `curl -O "$url"`

    `if [[ $? -ne 0 ]]; then`
        `echo "Error downloading $url"`
    `else`
        `echo "Downloaded: $file_name"`
    `fi`
`done < tarball-urls.txt`





# UPDATE BASH
nano ~/.bashrc
export PATH=paththonodefolder:$PATH
source ~/.bashrc