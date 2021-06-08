# Quotes API Documentation

---

## 1. Glossary

- **Story**: A model in the database. It is a model for user's stories that they post in our app. Its fields are:
    - **id**: Story's id to be kept in the database.
    - **title**: Story's title with maximum char length 200
    - **story**: Story's content with maximum char length 1000
    - **name**: The user's name who posted the story. It has a maximum char length of 200.
    - **longitude**: Story's location's longitude.
    - **latitude**: Story's location's latitude.
    - **location**: Story's location name with maximum char length 200.
    - **tag**: Story's tag with maximum char length 200,
    - **date**: Story's post date.
    - **notifyAdmin**: Shows if a story needs to notify the admin or not.
- **Quote:** A model in the database. It is a model for liked quotes in the database which were requested by using a story in the database. Its fields are:
    - **id**: Quote's id in the [FavQS API]([https://favqs.com/](https://favqs.com/)).
    - **author**: Quote's owner's name with maximum char length 255.
    - **body**: Quote's content with maximum char length 2047.
    - **likes**: How many times the quote is liked.
- **quote_id**: Quote id as in FavQs API.
- **story_id**: Story id as in database.
- **FavQs API**: An API to get quotes on different topics by different people. One can use filters to get quotes with specific tag or word. 

## 2. API Reference

Quote API is a RESTful API used to get quotes that is tagged with a story's tag or contains its location name. If the quote is posted (liked), it is added to the database by increasing number of likes. 

It uses [FavQs API](https://favqs.com/api) as external API and sends requests according to the feature wanted by the Quotes API. The features to get a quote with tag and filter from FavQs are used. 

Quote API has a list URLs that it accepts which can be easily approached with the help of their functional name conventions and returns JSON-encoded responses as well as HTTP response codes. 

After running the dockerized practice-app, the API's base url is: [http://localhost:8000/api/](http://localhost:8000/api/)

## 3. Features

<details>
  <summary> Get Quote that is tagged with the story's tag</summary>

**Request:**

`GET` [http://localhost:8000/api/quote/](http://localhost:8000/api/quote/)

**Parameters:**

{

story_id = The id of the Story

}

**Response:**

```bash
[08/Jun/2021 13:57:21] "GET /api/quote/1 HTTP/1.1" 200 9893
```

**Data:**

```bash
{
'id': Quote['id'],
'Quote': Quote['body'],
'Author': Quote['author'],
'Likes': Quote['favorites_count']
}

```
</details>
<details>
  <summary> Get Quote that contains the Location name of the story </summary>

**Request:**

`GET` http://localhost:8000/api/quote/location/

**Parameters:**

{

story_id = The id of the Story

}

**Response:**
```bash
"GET /api/quote/location/2 HTTP/1.1" 200 9988
```

**Data:**

```bash
{
'id': Quote['id'],
'Quote': Quote['body'],
'Author': Quote['author'],
'Likes': Quote['favorites_count']
}

```
</details>

<details>
  <summary> Like a quote and add to Database</summary>

**Request:**

`POST` http://localhost:8000/api/postquote

**Parameters:**

{

quote_id = The id of the quote same as in FavQs API

}

**Response:** 
* GET not allowed:
``` bash
[08/Jun/2021 14:14:39] "GET /api/postquote/4 HTTP/1.1" 405 10181
```

* POST allowed:
```bash
"POST /api/postquote/4 HTTP/1.1" 200 10279
```

**Data:**

* GET not allowed:
```bash
{
"detail": "Method \"GET\" not allowed."
}
```
* POST allowed:
```bash
{
"id":Quote['id'],
"author": Quote['author'],
"body": Quote['body'],
"likes": Quote['favorites_count']+1
}

```
</details>

## 4. Example Successful Response Data

### GET /api/quote/\<valid story id in database\>

```bash
{
    "id": 57514,
    "Quote": "If one had but a single glance to give the world, one should gaze on Istanbul.",
    "Author": "Alphonse de Lamartine",
    "Likes": 0
}

```

### POST /api/postquote/\<valid quote id as in FavQs\>

```bash
{
    "id": 57514,
    "author": "Alphonse de Lamartine",
    "body": "If one had but a single glance to give the world, one should gaze on Istanbul.",
    "likes": 1
}

```

## 5. Authentication

The Quotes API doesn't require any keys for authentication. It uses [https://favqs.com/](https://favqs.com/) as the third party API which contains several quotes about different topics.

## 6. Errors and Successes

More information about the status codes can be found in: [https://httpstatuses.com/](https://httpstatuses.com/)
|Name	   |Meaning  |
|----------|---------|
|HTTP_200_OK|Successful Request|
|HTTP_201_CREATED|Successful POST request when Quote is not in the database|
|HTTP_400_BAD_REQUEST|Errors when Quote and Story with id doesn't exist in the database|
|HTTP_404_NOT_FOUND|Errors when no Quote with that id is in [FavQs](https://favqs.com/)|


## 7. Code Documenation