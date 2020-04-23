Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

***

The following routes, defined in `App`, will render components from`NavBar`:

* `/`
  * `Splash`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/messages`
  * `MessageIndex`

* `/messages/:messageId`
  * `MessageShow`

* `/messages/new`
  * `MessageForm`

* `/messages/:messageId/edit`
  * `MessageForm`



The following routes, defined in `App`, will render components between `NavBar` and `Footer`:

* `/feed`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

