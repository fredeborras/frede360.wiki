# Welcome to the Frede360 wiki!

This app allows the user to login or register his profile and see a list of images and its' details.

## Technologies and Architecture Patterns
Frede360 is developed in Kotlin and the Architecture Patterns is MVVM (_Model-View-ViewModel_). Moreover it tries to simplify the way to create new features giving custom view components and an easy REST architecture.

## How Local Request works
Login and Register requests are mocked using local json:

**- Login:** _assets/backend/login.json_

**- Register:** _assets/backend/register.json_


### Params:
**- status:** _Defines if the request went success or KO_

**- messageError:** _Defines custom message when the request has failed_

**- username:** _Defines a name for the user_


### Example:
```json
{
  "status": "success",
  "messageError": "",
  "data": {
    "username": "fredeborras"
  }
}
```


## Pixabay values
_HomeViewModel_ builds _PixabayImagesIn_ model defining Pixabay params like _"key", "q", "imageType"_...


## ProGuard
Frede360 is ready to be compiled on Release. Before that, you have to change signing config values on _build.gradle (:app)_ class.