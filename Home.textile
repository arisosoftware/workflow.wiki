Welcome to the workflow wiki!


$previousNetstatOutput = ""
while ($true) {
    $datetime = Get-Date
    $currentNetstatOutput = netstat -n | Select-String ".25:"
    $netstatDiff = Compare-Object -ReferenceObject $previousNetstatOutput -DifferenceObject $currentNetstatOutput -IncludeEqual
    $previousNetstatOutput = $currentNetstatOutput
    foreach ($line in $netstatDiff) {
        if ($line.SideIndicator -eq "=>") {
            Write-Output "$datetime : New connection established: $line.InputObject"
        }
        elseif ($line.SideIndicator -eq "<=") {
            Write-Output "$datetime : Connection closed: $line.InputObject"
        }
    }
    Start-Sleep -Milliseconds 500
}