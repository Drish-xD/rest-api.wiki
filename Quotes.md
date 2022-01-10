# Quotes

### ALL Quotes

_Retrieves a list of quotes_

**_GET_** <code>/quotes</code>

<details>
<summary>Example Response</summary>

<pre>
[
  {
    "author": "Albert Einstein",
    "quote": "A person who never made a mistake never tried anything new."
  },
  {
    "author": "Ancient Indian Proverb",
    "quote": "Certain things catch your eye, but pursue only those that capture the heart."
  },
  ...
]
</pre>

</details> <br>

### Random Quote

_Retrieve a random quote_

**_GET_** <code>/quotes/random</code>

<details>
<summary>Example Response</summary>

<pre>
{
  "author": "Dalai Lama",
  "quote": "Happiness is not something readymade.  It comes from your own actions."
}
</pre>

</details> <br>

### n random Quotes

_Retrieves a list of n random quotes where n is a whole number._

**_GET_** <code>/quotes/random/<n></code>

<details>
<summary>Example Response(`10` as <n\>)</summary>

<pre>
[
  {
    "author": "Albert Einstein",
    "quote": "A person who never made a mistake never tried anything new."
  },
  {
    "author": "Benjamin Franklin",
    "quote": "Either write something worth reading or do something worth writing."
  },
  {
    "author": "Les Brown",
    "quote": "Too many of us are not living our dreams because we are living our fears."
  },
  {
    "author": "Aristotle",
    "quote": "There is only one way to avoid criticism: do nothing, say nothing, and be nothing."
  },
  {
    "author": "Chinese Proverb",
    "quote": "The person who says it cannot be done should not interrupt the person who is doing it."
  },
  {
    "author": "Latin Proverb",
    "quote": "If the wind will not serve, take to the oars."
  },
  {
    "author": "Booker T. Washington",
    "quote": "If you want to lift yourself up, lift up someone else."
  },
  {
    "author": "Wayne Gretzky",
    "quote": "You miss 100% of the shots you don’t take."
  },
  {
    "author": "Roger Staubach",
    "quote": "There are no traffic jams along the extra mile."
  },
  {
    "author": "Latin Proverb",
    "quote": "If the wind will not serve, take to the oars."
  }
]
</pre>

</details> <br>

### Random Quote by Author

_Retrieve a random quote by an Author's name_

**_GET_** <code>/quotes/author/<author-name></code>

<details>
<summary>Example Response(`Albert` as <author\>)</summary>

<pre>
[
  {
    "author": "Albert Einstein",
    "quote": "A person who never made a mistake never tried anything new."
  },
  {
    "author": "Albert Einstein",
    "quote": "Strive not to be a success, but rather to be of value."
  }
]
</pre>

</details> <br>