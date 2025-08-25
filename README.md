# Simple Windows Password Generator

This repository contains a simple batch script for Windows that generates a strong, random password and copies it directly to your clipboard. It's a quick and easy way to create a secure password without needing to install any third-party software.

The password generated is 18 characters long and includes a mix of uppercase letters, lowercase letters, numbers, and special characters.

## 🚀 How to Use

1.  **Create a file** on your desktop or in a convenient folder.
2.  **Rename the file** with a `.bat` extension, for example: `passgen.bat`.
3.  **Open the file** with a text editor (like Notepad).
4.  **Copy and paste the code** below into the file.
5.  **Save and close** the file.

Now, whenever you need a new password, simply double-click the `passgen.bat` file. A command window will briefly appear, and your new password will be ready to paste (`Ctrl + V`).

## 💻 The Code

```batch
@echo off
setlocal
set "set[1]=ABCDEFGHIJKLMNOPQRSTUVWXYZ"  &  set "len[1]=26"  &  set "num[1]=0"
set "set[2]=abcdefghijklmnopqrstuvwxyz"  &  set "len[2]=26"  &  set "num[2]=0"
set "set[3]=0123456789"                  &  set "len[3]=10"  &  set "num[3]=0"
set "set[4]=!@#$%^&*()_+|?>"<!@#$%^&*:\'!@#$%^&*;.,!@#$%^&*`~"   &  set "len[4]=25"   &  set "num[4]=0"
setlocal EnableDelayedExpansion
set "list="
for /L %%i in (1,1,18) do (
   set /A rnd=!random! %% 4 + 1
   set "list=!list!!rnd! "
   set /A num[!rnd!]+=1
)
:checkList
set /A mul=num[1]*num[2]*num[3]*num[4]
if %mul% neq 0 goto listOK
   set /A num[%list:~0,1%]-=1
   set "list=%list:~2%"
   set /A rnd=%random% %% 4 + 1
   set "list=%list%%rnd% "
   set /A num[%rnd%]+=1
:listOK
set "Eito="
for %%a in (%list%) do (
   set /A rnd=!random! %% len[%%a]
   for %%r in (!rnd!) do set "Eito=!Eito!!set[%%a]:~%%r,1!"
)
echo !Eito!|clip
