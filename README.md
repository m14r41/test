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
