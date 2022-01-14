
## Basic Authentication

### Register

_Register for an account_

**_POST_** <code>/register</code>

Select form:

* **username**: The username of the user.
* **password**: The password of the user.

<details>
<summary>Example Response</summary>

<pre>
  Successfully Created User
</pre>

</details> <br>

### Login

_Login to your account_

**_POST_** <code>/login</code>

Select Basic Authentication:

<details>
<summary>Example Response</summary>

<pre>
  {
    "token": "random-token-will-be-generated-by-the-server"
}
</pre>

</details> <br>

> Now you can use the token in the Authorization header of all your requests. 
