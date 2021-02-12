Currently we have twenty roles on the server. 

The roles are stored in a database, which is updated once a user gains or loses a role. Roles can be gained by 
* ``,collect`` which has a cooldown of 12 hours
* buying other users roles ``,buy amount @User "Role"``

Roles can also be lost by
* ``,sell Role`` which sells the role to the server
* Accepting a users purchase request

Roles can be gained and lost by trading
* ,trade "Your Role" @User "Their Role"

| Command       | Alias                | Parameters                                | Description                                                 | Example                                  |
|---------------|----------------------|-------------------------------------------|-------------------------------------------------------------|------------------------------------------|
| ,collect      | None                 | None                                      | Collect a random colour role, 12 hour cooldown              | ,collect                                 |
| ,activate     | None                 | String text                               | Activate a collect colour role as your colour               | ,activate "Dodo Red"                     |
| ,trade        | None                 | String your_role, @user, String user_role | Trade your role with another user                           | ,trade "Dodo Red" @Amander "Dodo Purple" |
| ,myroles      | None                 | None                                      | Display a list and quantity of the roles you have collected | ,myroles                                 |