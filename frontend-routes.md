## Frontend Routes

The components are organized as follows:
* `Root`
  * `App`
     * `NavBar`
     * Main Components
     * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/users/:userId`
  * `BookingIndex`
    * `BookingIndexItem`
  * `ReviewIndex`
    * `ReviewIndexItem`

* `/spots/:spotId`
  * `SpotShow`
  * `BookingForm`
  * `ReviewIndex`
    * `ReviewIndexItem`

* `/spots/:spotId`/reviews/:reviewId/edit`
  * `ReviewForm`

* `/spots/:spotId`/reviews/:reviewId/new`
  * `ReviewForm`

* `/spots`
  * `SpotIndex`
    * `SpotIndexItem`
  * `SpotMap`
  * `FilterForm`
    