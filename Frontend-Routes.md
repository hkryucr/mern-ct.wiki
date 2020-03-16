# Frontend Routes

Our components are organized as follows:
* `Root`
  * `App`
    * `Nav`
    * `Main`
    * `Footer`

The following routes, defined in `App`, will render components between `Nav` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

* `/users/:userId`
  * `ProfileComponent`

* `/users/new`
  * `UserForm`

* `/users/:userId/edit`
  * `UserForm`

* `/businesses/:businessId`
  * `BusinessShow`
  * `HourIndex`
  * `ReviewIndex`
  * `CategoryIndex`

* `/search`
  * `BusinessIndex`

* `/businessPhotos`
  * `BusinessIndex`

* `/writeReview`
  * `ReviewForm`