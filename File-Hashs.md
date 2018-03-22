# EXE Signing
As of 7.56.1.0 I have started signing the notepad++.exe that I am compiling. To verify that the store is doing the correct thing.. check that the exe in C:\Program Files\WindowsApps\NightRise.NotepadWrapped_<version>_x64__bahp16nyyek9m\ is signed by me, and the same as the one in GitHub. The SciLexer.dll remains signed by NotePad++ (re-using the original DLL).

## File Hash of exe distributed by the store:
Hashes gathered using PowerShell get-filehash
### SHA256: 
`E4E28E6F8C4D193C5CDFA75BC7FBC1CEBA3C464EB8AEECECFC96DDC710080F81` @ build 7.55.2.0
`53CE5276EB5DA93B92D2F8B5AD9888C93F9CA2B82E27FE6DED5C823E92ABB345` @ build 7.56.0.0
### Location: 
`C:\Program Files\WindowsApps\NightRise.NotepadWrapped_<version>_x64__bahp16nyyek9m\notepad++.exe`
## File hash of exe in GitHub
### SHA256: 
`E4E28E6F8C4D193C5CDFA75BC7FBC1CEBA3C464EB8AEECECFC96DDC710080F81` @ commit 29768fa05171823fc4838d8b6c4835dbbcce8ad1
`53CE5276EB5DA93B92D2F8B5AD9888C93F9CA2B82E27FE6DED5C823E92ABB345` @ commit 6a5685574086a239ce656ac6ebf3489e0b8b471f
### Location: 
`https://github.com/NightRi-se/notepad-plus-plus/blob/master/NightRise.NotepadWrapped/PackageFiles/notepad%2B%2B.exe`

