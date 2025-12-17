# Contact Sheets Generator

This LuaTeX document and script creates 6x7 contacts sheets from `./res` directory.

You just create `./res` directory root of this repository and place images there.

Then, execute below command

```sh
lualatex main.tex
```

You can also define title of the contact sheets by below command

```sh
lualatex "\def\sheetTitle{YOUR TITLE HERE} \input{main.tex}"
```