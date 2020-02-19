# Adding, Changing, or Removing an Application Field
Every hackathon has different needs.
We've tried to make the base application as minimal (but thorough) as possible, but changing it is super easy.

**WARNING: Changing models in production is ***highly*** discouraged.**
**It leads to undefined behavior, conflicts, and errors.**
**Figure out what questions you intend to have before launching.**

## Adding a Field
1. Decide on your answer format. [Django provides many kinds of fields to choose from](https://docs.djangoproject.com/en/3.0/ref/models/fields/#field-types), the question becomes which field fits your need best.
2. Head to [`hiss/application/models.py`](https://github.com/tamuhack-org/Ouroboros/blob/master/hiss/application/models.py), and find the `Application` class.
   1. Add your new field to the class! If it's not required, add [`null=True`](https://docs.djangoproject.com/en/3.0/ref/models/fields/#null) and [`blank=True`](https://docs.djangoproject.com/en/3.0/ref/models/fields/#blank) to the field.
   ```python
   # models.py
    class Application(models.Model):
        # ...
        my_new_field1 = models.BooleanField(# For yes/no questions
        my_new_field2 = models.CharField(# For short, simple text inputs
        my_new_field3 = models.TextField(# For longer, paragraph-y answers
        my_new_field4 = models.IntegerField(# For numbers
        # As many as you want
   ```
3. You've now changed the code, but you haven't changed the database. To change the database:
```bash
python3 manage.py makemigrations application
# This is a migration for development purposes. For migrating in production, go to "Launching to Production"
python3 manage.py migrate
```
4. Now that you've changed the database and the code, you have to tell Django to actually *use* the new field.
   1. Go to [`hiss/application/forms.py`](https://github.com/tamuhack-org/Ouroboros/blob/master/hiss/application/forms.py) and add your new field (as you defined it in the `Application`) to the `fields` list. Order matters! The order in the `fields` list is the order in which the questions get displayed to the applicant.
    ```python
    # forms.py
    class ApplicationModelForm(forms.ModelForm):
        # Other stuff
        fields = [
            # Other fields being displayed...
            "my_new_field1"
        ]
    ```
5. You're done! Your user should now see the new question on the application.


### What if I need an "Other" option with free-form text?
TODO

## Deleting a Field
1. Go to [`hiss/application/models.py`](https://github.com/tamuhack-org/Ouroboros/blob/master/hiss/application/models.py) and modify the `Application` class.
   1. Find the field you don't need anymore, and delete it.
   ```python
    # models.py

    # BEFORE
    class Application(models.Model):
        # ...
        resume = models.FileField("""...""")
    
    # AFTER
    class Application(models.Model):
        # ...
   ```
2. You've now changed the code, but you haven't changed the database. To change the database:
```bash
python3 manage.py makemigrations application
# This is a migration for development purposes. For migrating in production, go to "Launching to Production"
python3 manage.py migrate
```
3. If this field had an `_other` field associated with it, you should delete that field too.
```python
# models.py

# BEFORE
class Application(models.Model):
    # ...
    field_a = models.CharField(choices=FIELD_A_CHOICES, """...""")
    field_a_other = models.CharField("""...""")
    # ...

# AFTER
class Application(models.Model):
    # ...
```

## FAQs
#### Why are all of the tests broken now?
The tests were written using the base `Application` class. 
If you just added/changed/removed a required field, none of the tests reflect that change! 
Fixing this is pretty simple.
Just go to [`hiss/shared/test_case.py`](https://github.com/tamuhack-org/Ouroboros/blob/master/hiss/shared/test_case.py), find `self.application_fields`, and (depending on how you just changed the model) change `self.application_fields` accordingly.
If you:
- **Added a field**, then add the field to `self.application_fields`
```python
# test_case.py
# ...
class SharedTestCase(test.TestCase):
    def setUp(self) -> None:
        # ...
        self.application_fields = {
            # Other fields ...
            "my_new_field1": "", # A hard-coded value just so that tests pass. If your field is an IntegerField, give an int. If it's a FileField, give a file, etc.
        }
```
- **Deleted a field**, then delete the field from `self.application_fields`.
- **Changed a field**, then change the field so that it matches the new definition.

If you deleted or changed a field and tests are still failing, they most likely reference that field in some capacity. You can choose to update the tests so that they no longer fail (recommended in most cases), or remove the failing tests (not recommended).