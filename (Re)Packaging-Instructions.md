## Build an appx from packed directory

`& 'C:\Program Files (x86)\Windows Kits\10\bin\x64\makeappx.exe'  pack -d "C:\Users\visse\source\repos\notepad-plus-plus\NightRise.NotepadWrapped\PackageFiles" -p "C:\Users\visse\source\repos\notepad-plus plus\NightRise.NotepadWrapped\NightRise.NotepadWrapped.appx" /l`

## Signing the appx

`& 'C:\Program Files (x86)\Windows Kits\10\bin\x64\signtool.exe' sign /a /v /fd SHA256 /f "C:\Users\visse\source\repos\notepad-plus-plus\NightRise.NotepadWrapped\auto-generated.pfx" /p "XXXXXXXXXXXXX" "C:\Users\visse\source\repos\notepad-plus-plus\NightRise.NotepadWrapped\NightRise.NotepadWrapped.appx"`