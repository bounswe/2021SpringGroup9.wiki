# Story API Documentation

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
    - **notifyAdmin**: Thi shows if a story needs to notify the admin or not.

## 3. How to Use Story API

<details> <summary> Get Location of All Stories </summary> 

This returns Location objects. It consists of stories' id, formatted address, longitude, and latitude.

#### Request:

* `GET` [http://3.129.194.233/api/location/](http://3.129.194.233/api/location/)

#### Parameters:

* No parameters are needed for this.

#### Response:

* `"GET /api/location/ HTTP/1.1" 200`

#### Data:

```bash

```

</details>

<details> <summary> Get Location of a Specific Story </summary> 

This returns a Location object. It consists of a specific story's id, formatted address, longitude, and latitude.

#### Request:

* `GET` [http://3.129.194.233/api/location/<int:story_id>/](http://3.129.194.233/api/location/1/)

#### Parameters:

```bash
{
    story_id = The id of the story
}
```

#### Response:

* `"GET /api/location/1/ HTTP/1.1" 200`

#### Data:

```bash

```
</details>

<details> <summary> Get Location of a Specific Story (MAP) </summary> 

This returns an image of a map. A marker is put on the location of the story.

#### Request:

* `GET` [http://3.129.194.233/api/location/map/<int:story_id>/](http://3.129.194.233/api/location/map/1/)

#### Parameters:

```bash
{
    story_id = The id of the story
}
```

#### Response:

* `"GET /api/location/map/1/ HTTP/1.1" 200`

#### Data:

<p align="center">
<img src="http://3.129.194.233/api/location/map/1/">
</p>
<p align="center">Figure 1: Location of the Story with ID 1</p>

</details>


## 3. Errors and Successes

* Location API returns HTTP_200_OK if the request is successful. 

* If there is no such story with the given id, then it returns HTTP_404_NOT_FOUND.


## 4. Code Documentation

<details> <summary> Models Used in Location API </summary>


```python

class Story(models.Model):
    title = models.CharField(max_length=200)
    story = models.CharField(max_length=1000)
    name = models.CharField(max_length=200)
    longitude = models.FloatField()
    latitude = models.FloatField()
    location = models.CharField(max_length=200)
    tag = models.CharField(max_length=200)
    date = models.DateTimeField(auto_now_add=True)
    notifyAdmin = models.BooleanField(default=False)

    def __str__(self):
        return self.title

```

</details>

<details> <summary> Views </summary> 

```python


```
</details>

<details> <summary> Tests </summary> 

* Story model is tested to see whether it is created correctly.

```python
class TestModels(TestCase):

    def setUp(self):
        self.mock_data = view_locationAPI.Story.objects.create(title = "Çay",
                               story="Çay keyfi",
                               name ="emre",
                               longitude=10,
                               latitude=20,
                               location="Beşiktaş",
                               tag="mutlu")

    def test_story_model(self):
        self.assertNotEqual(self.mock_data.id, None)
        self.assertEqual(self.mock_data.id, 1)
        
```
</details>