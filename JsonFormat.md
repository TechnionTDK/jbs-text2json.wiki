# JBS JSON Formats
Most of the modules in the project use the JSON format for input and output. In case you are unfamiliar with the JSON format, start by reading this tutorial http://www.w3schools.com/js/js_json_intro.asp.

A typical JBS JSON file has a top-level object containing an array of **subjects**:

{ "subjects" :  
**[**{first subject...},  
{second subject...},  
...  
{last subject...}**]**  
}

The internal structure of each subject depends on the specific text it comes from.

# Json attributes relevant to all objects

**NOTES**:
* For team text2json: When specifying any URI, no prefix is needed, just the identifier, that is: "tanach-1-1-1" and not "jbr:tanach-1-1-1"
* The column "Related RDF Triplet" is meant for the json23plet team.

Attribute | Value | Comments | Related RDF Triplet
------------ | ------------- | ------------ | ----------------
"uri" | the subject's URI, e.g., "tanach-1-1-1", "tanach-rashi-1-1-1" | | "jbr" prefix should be added all resources
"text" | The text corresponding to the subject | | uri, jbo:text, "The text..."
"titles" | an array holding one or more titles describing the subject | Make it simple to add more titles. By default, take the title that exists in the text | For each title: "uri", "rdfs:label", "The Title..."
"sefer" | the URI of the containing sefer, e.g., "tanach-1" | | "uri", "jbo:container", "sefer-uri"

# Additional Json attributes for the Tanach & Mefarshim

* Notes to json23plet team:
 * Each pasuk should have rdf:type jbo:Pasuk
 * Each perush should have rdf:type jbo:Perush

Attribute | Value | Comments | Related RDF Triplet
------------ | ------------- | ------------ | ------------
"parasha" | the URI of the containing parasha, e.g., "parasha-1" | | "uri", "jbo:container", "parasha-uri"
"perek" | the URI of the containing perek, e.g., "tanach-1-1" | | "uri", "jbo:container", "perek-uri"
"interprets" | the URI of the pasuk being interpreted, e.g., "tanach-1-1-1" | relevant only for mefarshim | "uri", "jbo:interprets", "pasuk-uri"
"positionInPerek" | the serial number of the element within the perek, e.g., 5 | | "uri", jbo:positionInPerek, 5
"positionInParasha" | the serial number of the element within the parasha, e.g., 110 | | "uri", jbo:positionInParasha, 110

# Additional Json attributes for SeferHamitzvot

* Notes to json23plet team:
 * Each mitzva should have rdf:type jbo:Mitzva


Attribute | Value | Comments | Related RDF Triplet
------------ | ------------- | ------------ | --------------
"mitzvaType" | can be either "MitzvatAse" or "MitzvatLoTaase" | "MitzvatAse" is relevant for the mitzvot in part 3, and "MitzvatLoTaase" for those in part 4. | "uri", rdf:type, mitzvaType (with jbo prefix)


# About the tags attribute
The *tags* array is not relevant for text2json but for the teams working on the taggers.

Attribute (Name) | Value | Required?
------------ | ------------- | ------------
"tags" | an array holding one or more tags attached on the subject's text | No

## An Example JSON
The following json holds the first 3 psukim of the tanach. The objects within that json do not have **tags**. The **tags** element is illustrated afterwards.

{ "subjects" :  
[{"uri": "jbr:tanach-1-1-1", "text": "בְּרֵאשִׁית בָּרָא אֱלֹהִים אֵת הַשָּׁמַיִם וְאֵת הָאָרֶץ", "titles": [{"title": "בראשית א א"}, {"title": "בראשית פרק א פסוק א"}]},  
{"uri": "jbr:tanach-1-1-2", "text": "וְהָאָרֶץ הָיְתָה תֹהוּ וָבֹהוּ וְחֹשֶׁךְ עַל פְּנֵי תְהוֹם, וְרוּחַ אֱלֹהִים מְרַחֶפֶת עַל פְּנֵי הַמָּיִם", "titles": [{"title": "בראשית א ב"}, {"title": "בראשית פרק א פסוק ב"}]},  
{"uri": "jbr:tanach-1-1-3", "text": "וַיֹּאמֶר אֱלֹהִים: יְהִי אוֹר, וַיְהִי אוֹר", "titles": [{"title": "בראשית א ג"}, {"title": "בראשית פרק א פסוק ג"}]}]  
}

The **tags** array holds the output of a tagging process, e.g., one that identifies psukim from the tanach. Each element in the array is a **tag** object. A **tag** object maps between a sequence of words within the text (that we call **span**) to a **uri**. An example:

{ "subjects" :  
[  
{"uri": "jbr:bavli-1-2-1", "tags": [{"span": "120-125", "uri" : "tanach-1-1-5"}, {"span": "50-53", "uri" : "tanach-5-1-5"}]}  
]    
}

Explanation:
* What we see here is an array of *subjects* with one element. That element corresponds to "daf gmara" from the talmud bavli. Within that object we see an array of *tags* with two elements. The first element says that a *uri* tanach-1-1-5 is attached to words 120-125 in the text.








