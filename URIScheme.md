# Table of Contents
* [General Guidelines](general-guidelines)
* [Tanach Corpus](tanach-corpus)
* [Bavli Corpus](bavli-corpus)
* [Mishnetorah Corpus](mishnetorah-corpus)

# General Guidelines
* In the Jewish bookshelf (JBS) it is common to find a text that is being interpreted by many other texts. We refer to these texts as **primary texts** and **secondary texts**, respectively. Examples for primary texts are: tanach (תנ"ך), bavli (תלמוד בבלי), mishnetorah (משנה תורה להרמב"ם).
* Both primary and secondary texts have URIs, however the URI scheme of a secondary text is derived from the URI of the related primary text, as demonstrated below.
* The following prefix is defined for resources (inspired by DBpedia):  
PREFIX jbr: \< http://jbs.technion.ac.il/resource/ \>
* Each text has an id in **lowercase** English letters. In case a word separator is needed within an id, use an underscore (_). We try to aviod word separators.

# The Tanach Corpus (תנ"ך)

Property | Description
------------ | -------------
About | The corpus contains the *tanach* (תנ"ך) as primary text, and secondary texts that relate to it such as mefarshim (מפרשים)
Primary text id | tanach
Secondary text ids | see list in table below
Primary text URI | **jbr:tanach-x-y-z**, where x is number of the book, y number of the perek, z number of the pasuk
Primary text URI examples | **jbr:tanach-1-1-1** (בראשית פרק א פסוק א), **tanach-10-5-4** (מלכים א פרק ה פסוק ד)
Secondary text URI | **jbr:tanach-secondary-x-y-z**, where secondary is the id of the secondary text
Secondary text URI examples | **jbr:tanach-rashi-5-3-12** (פירוש רש"י לספר דברים פרק ג פסוק יב)

Note: previously we defined jbr:tanach-5-3-12#rashi but unfortunately it didn't work with Virtuoso queries.

## Secondary text ids
Name | ID
------------- | --------------
רש"י | rashi
רמב"ן | ramban
אור החיים | orhachaim
רבי אברהם אבן עזרא, ראב"ע | ibnezra
בעל הטורים | baalhaturim
תרגום אונקלוס | onkelos
ספורנו | sforno
כלי יקר | kliyekar
דעת זקנים | daatzkenim
מצודת דוד | metzudatdavid
מצודת ציון | metzudattzion
מלבי"ם ביאור העניין | malbiminyan
מלבי"ם ביאור המילות | malbimmilot
רלב"ג | ralbag

## URI scheme for Parashot
Property | Description
------------ | -------------
URI | jbr:parasha-x, x is the number of the parasha
URI example | jbr:parasha-1 (פרשת בראשית), jbr:parasha-3 (פרשת לך לך)

# The Mishna Corpus (משנה)

Property | Description
------------ | -------------
About | The mishna is divided into sections called "seder", divided into "masechet", divided into "perek", divided into "mishna". Therefore we have 4 parameters in the URI: x,y,z,w, respectively.
Primary text id | mishna
Secondary text ids | see list in table below
Primary text URI | **jbr:mishna-x-y-z-w**
Primary text URI examples | **jbr:mishna-1-1-1-1** (סדר זרעים, מסכת ברכות, פרק א, משנה א)
Secondary text URI | **jbr:mishna-x-y-z-w#secondary**, where secondary is the id of the secondary text

## Secondary texts

Name | ID
------------- | --------------
רבינו עובדיה מברטנורא | bartenura
עיקר תוספות יום טוב| yomtov

# The Bavli Corpus (תלמוד בבלי)

Property | Description
------------ | -------------
About | The corpus contains the *bavli* (תלמוד בבלי) as primary text, and secondary texts that relate to it such as mefarshim (מפרשים).
Primary text id | bavli
Secondary text ids | see list in table below
Primary text URI | **jbr:bavli-x-y-z**, where x is number of the masechet, y number of the daf, z number of the amud
Primary text URI examples | **jbr:bavli-1-2-1** (ברכות דף ב עמוד א)
Secondary text URI | **jbr:bavli-x-y-z#secondary**, where secondary is the id of the secondary text
Secondary text URI examples | **jbr:bavli-5-3-2#rashi** (פירוש רש"י למסכת שקלים דף ג עמוד ב)

## Secondary texts

Name | ID
------------- | --------------
רש"י | rashi
תוספות | tosafot

# The Mishnetorah Corpus (משנה תורה להרמב"ם)

Property | Description
------------ | -------------
About | Mishneorah consists of 14 books. Each book is divided into sections called "chativot halacha", divided into "prakim" and finally divided into "halachot". Therefore we have 4 parameters in the URI: x, y, z, w, respectively.
Primary text id | mishnetorah
Secondary text ids | see list in table below
Primary text URI | **jbr:mishnetorah-x-y-z-w**
Primary text URI examples | **jbr:mishnetorah-1-1-1-1** (ספר המדע, הלכות יסודי התורה, פרק א, הלכה א)
Secondary text URI | **jbr:mishnetorah-secondary-x-y-z-w**, where secondary is the id of the secondary text
Secondary text URI examples | **jbr:mishnetorah-kesefmishne-1-1-1-1**

## Secondary texts

Name | ID
------------- | --------------
כסף משנה | kesefmishne
לחם משנה | lechemmishne
מגיד משנה | megidmishne
ראב"ד | raavad

# Seferhamitzvot (ספר המצוות)

Property | Description
------------ | -------------
About | Sefer Hamitzvot has 4 parts. We are interested in parts 3,4 that detail all the Mitzvot.
text id | seferhamitzvot
text URI | **jbr:seferhamitzvot-x-y**, where x is number of the part (1-4), y number of the element within the part.
text URI examples | **jbr:seferhamitzvot-3-1** (מצוות עשה א)

* seferhamitzvot: http://www.toratemetfreeware.com/online/f_01550.html#HtmpReportNum0179_L2

# Midrashraba (מדרש רבה על התורה)

// TBD...

Property | Description
------------ | -------------
About | Sefer Hamitzvot has 4 parts. We are interested in parts 3,4 that detail all the Mitzvot.
text id | seferhamitzvot
text URI | **jbr:seferhamitzvot-x-y**, where x is number of the part (1-4), y number of the element within the part.
text URI examples | **jbr:seferhamitzvot-3-1** (מצוות עשה א)

