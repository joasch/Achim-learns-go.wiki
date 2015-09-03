* Find the place where the profile is: $GitProf=[regex]::matches([environment]::commandline,"(?<=-File )(('.+')|("".+"")|(\S+))").value
* notepad $Gitpprof
* add last line: cd $env:GitDir
* make a user env variable: setx GitDir "H:\Restore- Eigene Daten\Programmierung\git" 