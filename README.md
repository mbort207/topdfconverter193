# topdfconverter193
This is a converter for different filetypes to pdf for cs193!

## The Problem
There have been so many times I wanted to quickly change different file formats into pdfs and to do it online becomes either very sketchy or expensive really quickly. Having something that can just be stored in a file on my computer, and run completely locally would be so helpful and probably a lot safer. 

## How It Works
This program reads the file type, then converts it to a pdf accordingly. Based on user input, it then decides to delete the original file or to keep both versions, then places the file back into the original folder.

![System diagram](documents/cs193projectdiagram.drawio.png)

## Tech Stack

- **Language:** Bash 
- **External tools:** LibreOffice, ImageMagick.

## Setup

1. clone the repository
```bash
git clone https://github.com/mbort207/topdfconverter193/
```
2. cd into the project (use pwd, cd, and ls to navigate)
```bash
cd topdfconverter193
```
3. run the commands to download needed dependencies
```bash
./install.sh
```
Note: `install.sh` uses `sudo`, so it will ask for your Linux password (the one you made during WSL or Linux setup.) As you type, no asterisks or dots appear, which is normal. Just type it and press enter.
Don't remember your WSL password? Open powershell in Windows and run `wsl -u root`, then type `exit`,  then reset it `passwd yourWSLusername`. You can find this with 'whoami'.

4. You are ready! Follow the usage below for best results!

## Usage
Here are some examples to help get started!!

```bash
./pdfconvert ~/file.txt true 
```
will return the txt file as a pdf, deleting the old file, and putting the new file in the same folder as the original one.

---
Either
```bash
./pdfconvert ~/file.docx false 
```
or
```bash
./pdfconvert ~/file.docx
```
will return the file as a pdf, keeping the old file, and putting the new file in the same folder as the original one.

---
```bash
./pdfconvert ~/file.docx false folder
```
will return the file as a pdf, keeping the old file, and putting the file in the specified folder.
**The folder can be a name or any path (relative to where you run the command, or absolute like ~/Documents), and it must already exist.**

---
If the filename already exists in a folder, the program will append a "(#)" to the end. For example, if you do `./pdfconvert file.png` and there is already a `file.pdf` in the folder, pdfconvert will put the file in as `file(1).pdf`.

**Supported file types:**
- **Photos:** .png, .jpeg, .jpg
- **Office Documents:** .docx, .pptx, .xlsx
- **Other:** .txt, .md
- ...all of these in uppercase and more to come!

## Roadmap
- [x] Allow markdown to pdf.
- [x] Add numbering to pdfs with the same name
- [x] Allow you to move it to a different folder when changing file type.
- [ ] Pdf back to other type.


## Author

Michelle Bortey, https://github.com/mbort207

## Demo
https://youtu.be/h3Sp9OEJt7g?is=TvVfymBcQfU-rvDL
