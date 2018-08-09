# How to compile?

This short guide shows how to use the image on Windows. Linux should be the same.

After pulling, we can start to compile documents.

Assuming the documents are in _'C:/Users/user/Documents/reStructedText'_ with a directory tree like this:

```
reStructedText> ls -Attributes Directory | select Name -ExpandProperty Name
├───AppNote-PTM
└───total

```

**Batch Build**

We can do a single build by issuing the command:

```
docker run --rm -it -v C:/Users/user/Documents/reStructedText/AppNote-PTM:C:/docs hieunghiemba/texlive-2017-windows
```

Or can do a batch build with the following command:

```
docker run --rm -it -v C:/Users/user/Documents/reStructedText:C:/docs hieunghiemba/texlive-2017-windows
```

**Build manually?**

And if your directory is mixed of levels of document source, you can build manually with the following steps:

```
docker run --rm -it -v C:/Users/user/Documents/reStructedText:C:/docs hieunghiemba/texlive-2017-windows powershell
```

You must have access to the Powershell with the working directory is 'C:/docs' which your documents mounted and stored.

Change to appropriate document directory, and start to build:

```
make clean html
```
```
make latex
```
```
cd build/latex
```
```
latexmk -pdfxe
```

After compiling done, you will get your PDF file in 'build/latex' directory.
