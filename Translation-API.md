# Translation API Documentation

---

## 1. Glossary

- **Story**: A model for stories that users will publish :
    - **id**: Story's id for identification
    - **title**: Title of the story with maximum char length 200.
    - **story**: Main content of the story with maximum char length 1000. It will be referred to as "body" to avoid ambiguity.
    - **name**: A nickname for the user who posts the story.
    - **longitude**: Longitude of story location.
    - **latitude**: Latitude of story location.
    - **location**: Location of a story, expressed as in everyday language.
    - **tag**:  A semantic tag that gives information about the main topic of a story.
    - **date**: The date the story was published.
    - **notifyAdmin**: A marker that identifies if the admin should be notified about the content story.

- **Translation**: A model to store translation of title and body of a story. :
    - **story_id**: Story's id for identification, a foreign key from Story model.
    - **language**: The language to which the story was translated. Stored as a language code such as "tr", "fr", "ne"
    - **title_trans**: Translated version of the title.
    - **story_trans**: Translated version of the body.


- **IBMTranslator**: An external API that can translate texts. The full name of the API is "IBM Watson Language Translator API". 
   For documentation of IBMTranslator, [click here](https://cloud.ibm.com/apidocs/language-translator). 

## 2. API Reference
Translation API is a REST API that supports translating a story's title and body to another language. 

The API sends requests to IBMTranslator to retrieve translations. IBMTranslator can automatically detect the source language of a text unless it is too short. For this reason, Translation API does not allow translation of a story if it has any of the following:
* Title shorter than 2 words.
* Title shorter than 6 characters.
* Body shorter than 2 words.   
* Body shorter than 10 characters. 

If a translation is already present in the database, the translation is retrieved from the database without sending a request to IBMTranslator.
