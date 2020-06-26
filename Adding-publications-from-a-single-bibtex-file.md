To speed up the process of adding your publications you can use ['academic'](https://pypi.org/project/academic/) package. `academic` is a special tool that allows you to add all your publications at once from a single BibTeX file. To install and use `academic` follow the following steps. 

- Open your Terminal and install `academic`:
```
pip3 install -U academic
```
- Use the cd command to navigate to your website folder in the terminal.
- Import publications:
```
academic import --bibtex my_publications.bib
```

Publications usually use the author's name with middle name initials ("John A. Smith"). To have a correct link to the author's personal page the name in publication's index.md file must contain only name and surname ("John Smith") or be a username (john_smith). To remove middle name initials from all index.md files in /content/publication/ folder you can run provided python script:
```
cd publication/
python3 ./fix_middle_initials.py
```
