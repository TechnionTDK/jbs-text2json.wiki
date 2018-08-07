# How to create raw mefarshim files

## General guidelines
- All the mefarshim text is taken from the [Sefaria project](https://github.com/Sefaria/Sefaria-Export/tree/master/txt/Tanakh/Commentary).
- Choose one of the mefarshim that does not exist yet in [jbs-data/raw](https://github.com/TechnionTDK/jbs-data/tree/master/raw).
- Note that in Sefaria each perush has its own folder. However, in some cases the entire perush resides in a single text file (e.g., in "Chizkuni"). In other cases the perush is split between several different folders (e.g., in "Kli Yakar"). In the latter case you should merge all text files in the different folders into a single raw text file.
- In Sefaria, always look for the file *merged.txt* and copy from it (in both cases). It is much more easy to copy *merged.txt* when it is opened in the browser. If the file was opened in GitHub viewer, press on the "Raw" button to open it in the browser.

## An example: creating a raw file for "Chizkuni"
- That's the simpler case (one merge.txt file).
- Create a new text file in *jbs-data/raw/tanachmefarshim*. Give the text file a name as appears in Sefaria, but with lower case letters and no spaces (in our example *chizkuni.txt*)
- Open *chizkuni.txt* in Notepad++ (install this editor if you don't have it). Change text direction to RTL (View >> Text Direction RTL).
- **Change encoding to UTF-8!!** (Encoding >> Convert to UTF-8).
- Go to Sefaria. Open in the browser file merged.txt. Copy entire text and paste into *chizkuni.txt*.
- Edit the file *chizkuni.txt*:
  - Remove all lines until "בראשית" (and in general, until the name of the first Tanach book that appears).
  - Add as a first line in the file the name of the perush ("פירוש חזקוני"). Note to start with the word "פירוש".
  - Important: search for lines in the text that indicate the beginning of a new book (e.g., בראשית). Add the word ספר before it. That will help in the parsing. A tip: search for "Chapter 1" and the book name will appear before it. (Note: basically the word "ספר" is not required since we could implement the parser to match lines that begin with a Tanach book name and that have at most 3 words. By doing that, this editing step is not needed. If you go for it, change also the previously implemented parsers to match this naming scheme.)

That's all.

## An example: creating a raw file for "Kli Yakar"
- In this example the perush resides in several folders (according to the book of the Tanach).
- You should enter each folder, look for merged.txt and copy it to kliyakar.txt (in Notepad++). Note to remove the first lines in English etc.
- Although not required for the parser, it is better to copy the texts according to the book order in the Tanach. Here is the order:

Genesis  
Exodus  
Leviticus  
Numbers  
Deuteronomy  
Joshua  
Judges  
I Samuel  
II Samuel  
I Kings  
II Kings  
Isaiah  
Jeremiah  
Ezekiel  
Hosea  
Joel  
Amos  
Obadiah  
Jonah  
Micah  
Nahum  
Habakkuk  
Zephaniah  
Haggai  
Zechariah  
Malachi  
Psalms  
Proverbs  
Job  
Song of Songs  
Ruth  
Lamentations  
Ecclesiastes  
Esther  
Daniel  
Ezra  
Nehemiah  
I Chronicles  
II Chronicles  


