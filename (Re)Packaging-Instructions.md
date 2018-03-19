## Build an appx from packed directory

`& 'C:\Program Files (x86)\Windows Kits\10\bin\x64\makeappx.exe'  pack -d "C:\Users\visse\source\repos\notepad-plus-plus\NightRise.NotepadWrapped\PackageFiles" -p "C:\Users\visse\source\repos\notepad-plus plus\NightRise.NotepadWrapped\NightRise.NotepadWrapped.appx" /l`

## Signing the appx

`& 'C:\Program Files (x86)\Windows Kits\10\bin\x64\signtool.exe' sign /a /v /fd SHA256 /f "C:\Users\visse\source\repos\notepad-plus-plus\NightRise.NotepadWrapped\auto-generated.pfx" /p "XXXXXXXXXXXXX" "C:\Users\visse\source\repos\notepad-plus-plus\NightRise.NotepadWrapped\NightRise.NotepadWrapped.appx"`

## Creating from scratch

`DesktopAppConverter.exe -Installer C:\Users\visse\source\npp.7.5.5.bin.x64\ -AppExecutable notepad++.exe -Destination C:\Users\visse\source\repos\notepad-plus-plus -PackageName "NightRise.NotepadWrapped" -AppID "NotepadWrapped" -Publisher "CN=3600D6FE-CEE8-459A-BFB7-3E2538BB25F5" -PackagePublisherDisplayName "NightRise" -PackageDisplayName "NotePad PlusPlus" -AppDisplayName "NotePad++" -AppDescription "Notepad++ is a free (as in free speech and also as in free beer) source code editor and Notepad replacement that supports several languages. Running in the MS Windows environment, its use is governed by GPL License." -Version 7.55.0.0 -MakeAppx -Sign -Verbose -Verify`