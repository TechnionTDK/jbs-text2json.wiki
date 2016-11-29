# Initial description for Sprint 1

There is no need for a library, but a single well-written Java project.

* The code should reside within a Gradle project.

* Producing jsons for the following texts:

All texts should be taken from the site [Torat Emet](http://www.toratemetfreeware.com/online/a_root.html).

* See URI scheme at https://github.com/TechnionTDK/jbs-core/wiki/URIScheme
* See JSON output format at...

HIGH:

Text | URI and JSON
------------ | -------------
תנ"ך + מפרשים | TBD
משנה | TBD
תלמוד בבלי + מפרשים | TBD
ספר המצוות | TBD
משנה תורה להרמב"ם | TBD

MEDIUM:

Text | URI and JSON
------------ | -------------
מדרש רבה על התורה | TBD
משנה תורה להרמב"ם: מפרשים | TBD
שולחן ערוך + מפרשים | TBD
מדרש תנחומא על התורה | TBD
מדרש רבה על חמש מגילות | TBD
ליקוטי מוהר"ן | TBD


* Raw text may reside in this repo.

* Output json should reside in a separate repo called **jbs-text**. The repo should have a well-organized directory structure that we should define together with Oren.

* Testing - a comprehensive set of automatic JUnit tests should be developed to verify the correctness of the parsers.

* Modularity - each parser should be defined in a separate unit of code (class).

* Reusability - common parsing (and testing) functionality should be shared among the parsers.
 * You should define a common superclass for all parsers.
 * The superclass should contain common functions and utils.
 * The superclass should define a uniform structure for the parsers (abstract methods).

* Extensibility - it should be easy to add another parser for a different raw text.