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
   

## 2. API Reference
Translation API is a REST API that supports translating a story's title and body to another language. 

The API sends requests to IBMTranslator to retrieve translations. For documentation of IBMTranslator, [click here](https://cloud.ibm.com/apidocs/language-translator). IBMTranslator can automatically detect the source language of a text unless it is too short. For this reason, Translation API does not allow translation of a story if it has any of the following:
* Title shorter than 2 words.
* Title shorter than 6 characters.
* Body shorter than 2 words.   
* Body shorter than 10 characters. 


## 3. Features

The API only supports GET requests, but superusers can store translations to the database.
If a translated story is already present in the database, the translation is retrieved from the database without sending a request to IBMTranslator.

<details>
  <summary> Get a story with the title and body translated to a specific language. </summary>

   
**Request:**

`GET /api/story/<int:id>/translate_<str:target>/ `

**Explanation of parameters:**

`id: The id of the Story`

`target: Target language for translation. Specified as a language code such as "tr", "fr", "it" `
</details>

## 4. Example Requests and Responses
<details>
  <summary> Successful Request </summary>
   Request:

  `` GET http://3.129.194.233/api/story/1/translate_ita/ ``
  
   Response:
```
{
    "id": 1,
    "date": "2021-06-10T10:26:00.117830+03:00",
    "name": "zcanfes",
    "location": "Rome",
    "tag": "happy",
    "title": "Primo giorno a Roma",
    "story": "Questo è stato il mio primo giorno a Roma dopo essersi trasferito. Sono uscito da casa e ho iniziato a camminare verso il centro città. Ovunque ci sono edifici da vedere e ammirare. Solo essere in città può riprenderti in tempo per sperimentare la vecchia Roma. Oggi ho intenzione di visitare il Colosseo e non vedo l'ora di vedere uno dei monumenti più importanti di Roma. Mi prenderò un sacco di foto e condividerò la mia storia qui.",
    "notifyAdmin": false,
    "latitude": 41.9027835,
    "longitude": 12.4963655
}
```
   Status Code: 200 OK

</details>

<details>
  <summary> Send Wrong Request Method </summary>
   Request:

  `` POST http://3.129.194.233/api/story/1/translate_de/ ``
  
   Response:
```
{
    "detail": "Method \"POST\" not allowed."
}
```
   Status Code: 405 Method Not Allowed

</details>
<details>
  <summary> Request Translation of Non-Existent Story </summary>
   Request:

  `` GET http://3.129.194.233/api/story/65421/translate_tr/ ``
  
   Response:

`` "Story does not exist." ``
   
Status Code: 404 Not Found

</details>

## 5. Authentication

Translation API does not require any authentication, but IBMTranslator has a key for authentication. The key is stored in an environment file and it can be managed from the corresponding IBM Cloud account.


