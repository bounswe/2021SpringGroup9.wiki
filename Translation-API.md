# Translation API Documentation

---

## 1. Glossary

- **Story**: A model for stories that will be published by users. :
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
    - **language**: The language which the story was translated to. Stored as a language code such as "tr", "fr", "ne"
    - **title_trans**: Translated version of the title.
    - **story_trans**: Translated version of the body.
  


- **Translator API**: An external API that can translate texts. Full name of the API is ["IBM Watson Language Translator API"](https://cloud.ibm.com/apidocs/language-translator) 