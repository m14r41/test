do{$f=$false;Get-ChildItem -Recurse -Filter *.zip|%{$d=Join-Path $_.DirectoryName $_.BaseName;if(!(Test-Path $d)){Expand-Archive $_.FullName -DestinationPath $d -Force;$f=$true;Write-Host "Extracted: $($_.FullName)"}}}while($f);Write-Host "Done"


do {
    $found = $false

    Get-ChildItem -Recurse -Filter *.zip | ForEach-Object {
        $dest = Join-Path $_.DirectoryName $_.BaseName

        if (!(Test-Path $dest)) {
            Expand-Archive -LiteralPath $_.FullName -DestinationPath $dest -Force
            Write-Host "Extracted: $($_.FullName)"
            $found = $true
        }
    }

} while ($found)

Write-Host "Done"



##### remove all java and other files
```bash
# Get the current folder
$currentFolder = Get-Location
$currentName = Split-Path $currentFolder -Leaf
$parentFolder = Split-Path $currentFolder -Parent

# Create destination folder
$destination = Join-Path $parentFolder "${currentName}_v2"

if (Test-Path $destination) {
    Write-Host "Destination already exists: $destination" -ForegroundColor Yellow
    exit
}

New-Item -ItemType Directory -Path $destination | Out-Null

# Extensions to exclude
$excludeExtensions = @(
    ".java",
    ".jar",
    ".war",
    ".ear",
    ".class",
    ".exe",
    ".dll",
    ".so",
    ".dylib",
    ".o",
    ".obj",
    ".a",
    ".lib",
    ".pdb",
    ".zip",
    ".7z",
    ".rar",
    ".tar",
    ".gz",
    ".tgz",
    ".iso"
)

# Folders to exclude
$excludeFolders = @(
    "target",
    "build",
    "out",
    "bin",
    ".gradle",
    ".mvn",
    ".git",
    ".idea",
    ".settings",
    "node_modules",
    "__pycache__"
)

Get-ChildItem -Path $currentFolder -Recurse -Force | Where-Object {
    $excludeFolders -notcontains $_.Name
} | ForEach-Object {

    $relativePath = $_.FullName.Substring($currentFolder.Path.Length).TrimStart('\')
    $destPath = Join-Path $destination $relativePath

    # Skip anything inside excluded folders
    if ($excludeFolders | Where-Object { $relativePath -match "(^|\\)$($_)(\\|$)" }) {
        return
    }

    if ($_.PSIsContainer) {
        New-Item -ItemType Directory -Path $destPath -Force | Out-Null
    }
    elseif ($excludeExtensions -notcontains $_.Extension.ToLower()) {
        Copy-Item $_.FullName -Destination $destPath -Force
    }
}

Write-Host "`nDone!" -ForegroundColor Green
Write-Host "Created: $destination"

```
