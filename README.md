# PowerShell commands to unlock downloaded files

Get-ChildItem "C:\Downloads" -File -Recurse |
  Unblock-File

**or**

Unblock-File -LiteralPath @(
  &#x20;   "C:\\Downloads\\plik1.zip",
  &#x20;   "C:\\Downloads\\plik2.exe",
  &#x20;   "C:\\Downloads\\plik3.pdf"
)
