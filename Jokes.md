# Jokes

### All Jokes

_Retrieves a list of jokes_

**_GET_** <code>/jokes</code>

<details>
<summary>Example Response</summary>

<pre>
[
  {
    "punchline": "Dam.",
    "setup": "What did the fish say when it hit the wall?",
    "type": "general"
  },
  {
    "punchline": "You put a little boogie on it.",
    "setup": "How do you make a tissue dance?",
    "type": "general"
  },
  ...
]
</pre>

</details> <br>

### Random Joke

_Retrieve a random jokes_

**_GET_** <code>/jokes/random</code>

<details>
<summary>Example Response</summary>

<pre>
[
  {
    "punchline": "They start coffin.",
    "setup": "How can you tell a vampire has a cold?",
    "type": "general"
  }
]
</pre>

</details> <br>

### n Random Jokes

_Retrieves a list of n random jokes where n is a whole number._

**_GET_** <code>/jokes/random/<n></code>

<details>
<summary>Example Response(`10` as <n\>)</summary>

<pre>
[
  {
    "punchline": "A stick.",
    "setup": "What's brown and sticky?",
    "type": "general"
  },
  {
    "punchline": "They mostly wrap.",
    "setup": "Have you ever heard of a music group called Cellophane?",
    "type": "general"
  },
  {
    "punchline": "A little shaken.",
    "setup": "How was the snow globe feeling after the storm?",
    "type": "general"
  },
  {
    "punchline": "A fowl smell!",
    "setup": "What do you get when you cross a chicken with a skunk?",
    "type": "general"
  },
  {
    "punchline": "A handful of them.",
    "setup": "How many bones are in the human hand?",
    "type": "general"
  },
  {
    "punchline": "Because they cantaloupe!",
    "setup": "Why did the melons plan a big wedding?",
    "type": "general"
  },
  {
    "punchline": "When they run out of patients.",
    "setup": "When do doctors get angry?",
    "type": "general"
  },
  {
    "punchline": "   Billy Jeans!",
    "setup": "What did Michael Jackson name his denim store?",
    "type": "general"
  },
  {
    "punchline": "Guilty",
    "setup": "Do I enjoy making courthouse puns?",
    "type": "general"
  },
  {
    "punchline": "Because they're so good at it.",
    "setup": "Why do you never see elephants hiding in trees?",
    "type": "general"
  }
]
</pre>

</details> <br>

### All Jokes by Type

_Retrieves a list of all jokes by type_

> The following types are available:
>
> - `general`
> - `programming`
> - `knock-knock`

**_GET_** <code>/jokes/<type></code>

<details>
<summary>Example Response(`programming` as type )</summary>

<pre>
[
  {
    "punchline": "Even if you're wrong, you're only off by a bit.",
    "setup": "What's the best thing about a Boolean?",
    "type": "programming"
  },
  {
    "punchline": "Inheritance",
    "setup": "What's the object-oriented way to become wealthy?",
    "type": "programming"
  },
  {
    "punchline": "The Foo Bar.",
    "setup": "Where do programmers like to hangout?",
    "type": "programming"
  },
  {
    "punchline": "Because he didn't get arrays.",
    "setup": "Why did the programmer quit his job?",
    "type": "programming"
  },
  {
    "punchline": "Because Oct 31 == Dec 25",
    "setup": "Why do programmers always mix up Halloween and Christmas?",
    "type": "programming"
  },
  {
    "punchline": "'Can I join you?'",
    "setup": "A SQL query walks into a bar, walks up to two tables and asks...",
    "type": "programming"
  },
  {
    "punchline": "None that's a hardware problem",
    "setup": "How many programmers does it take to change a lightbulb?",
    "type": "programming"
  },
  {
    "punchline": "the rest of them will write Perl",
    "setup": "If you put a million monkeys at a million keyboards, one of them will eventually write a Java program",
    "type": "programming"
  },
  {
    "punchline": "(hip hip array)",
    "setup": "['hip', 'hip']",
    "type": "programming"
  },
  {
    "punchline": "You must first understand what recursion is",
    "setup": "To understand what recursion is...",
    "type": "programming"
  },
  {
    "punchline": "Those who understand binary and those who don't",
    "setup": "There are 10 types of people in this world...",
    "type": "programming"
  },
  {
    "punchline": "Can't catch me - Avicii",
    "setup": "Which song would an exception sing?",
    "type": "programming"
  },
  {
    "punchline": "Because they don't C#",
    "setup": "Why do Java programmers wear glasses?",
    "type": "programming"
  },
  {
    "punchline": "Try it out on Internet Explorer",
    "setup": "How do you check if a webpage is HTML5?",
    "type": "programming"
  },
  {
    "punchline": "If you have to explain it then it is not that good.",
    "setup": "A user interface is like a joke.",
    "type": "programming"
  },
  {
    "punchline": "...but you might not get it.",
    "setup": "I was gonna tell you a joke about UDP...",
    "type": "programming"
  },
  {
    "punchline": "Do you know the problem with UDP jokes?",
    "setup": "The punchline often arrives before the set-up.",
    "type": "programming"
  },
  {
    "punchline": "Because they use a strongly typed language.",
    "setup": "Why do C# and Java developers keep breaking their keyboards?",
    "type": "programming"
  },
  {
    "punchline": "A race condition. Who is there?",
    "setup": "Knock-knock.",
    "type": "programming"
  },
  {
    "punchline": "I get to keep telling them until you get them.",
    "setup": "What's the best part about TCP jokes?",
    "type": "programming"
  },
  {
    "punchline": "A full one, in case he gets thirsty, and an empty one, in case he doesn’t.",
    "setup": "A programmer puts two glasses on his bedside table before going to sleep.",
    "type": "programming"
  },
  {
    "punchline": "Those who understand binary, those who don't, and those who weren't expecting a base 3 joke.",
    "setup": "There are 10 kinds of people in this world.",
    "type": "programming"
  },
  {
    "punchline": "It hurts when IP.",
    "setup": "What did the router say to the doctor?",
    "type": "programming"
  },
  {
    "punchline": "He goes nowhere.",
    "setup": "An IPv6 packet is walking out of the house.",
    "type": "programming"
  },
  {
    "punchline": "Bartender says, \"here, but I’ll need that back in an hour!\"",
    "setup": "A DHCP packet walks into a bar and asks for a beer.",
    "type": "programming"
  },
  {
    "punchline": "They couldn't find a table.",
    "setup": "3 SQL statements walk into a NoSQL bar. Soon, they walk out",
    "type": "programming"
  }
]
</pre>

</details> <br>

### Random Joke by Type

_Retrieve a random joke by a type_

> The following types are available:
>
> - `general`
> - `programming`
> - `knock-knock`

**_GET_** <code>/jokes/<type>/random</code>

<details>
<summary>Example Response(`programming` as type)</summary>

<pre>
{
  "punchline": "Those who understand binary and those who don't",
  "setup": "There are 10 types of people in this world...",
  "type": "programming"
}
</pre>

</details> <br>

### n random Jokes by Type

_Retrieves n random jokes by a type, where n is a whole number_

> The following types are available:
>
> - `general`
> - `programming`
> - `knock-knock`

**_GET_** <code>/jokes/<type>/random/<n></code>

<details>
<summary>Example Response(`10` as <n\>)</summary>

<pre>
[
  {
    "punchline": "(hip hip array)",
    "setup": "['hip', 'hip']",
    "type": "programming"
  },
  {
    "punchline": "The Foo Bar.",
    "setup": "Where do programmers like to hangout?",
    "type": "programming"
  },
  {
    "punchline": "You must first understand what recursion is",
    "setup": "To understand what recursion is...",
    "type": "programming"
  },
  {
    "punchline": "Because they don't C#",
    "setup": "Why do Java programmers wear glasses?",
    "type": "programming"
  },
  {
    "punchline": "None that's a hardware problem",
    "setup": "How many programmers does it take to change a lightbulb?",
    "type": "programming"
  },
  {
    "punchline": "Inheritance",
    "setup": "What's the object-oriented way to become wealthy?",
    "type": "programming"
  },
  {
    "punchline": "The Foo Bar.",
    "setup": "Where do programmers like to hangout?",
    "type": "programming"
  },
  {
    "punchline": "Bartender says, \"here, but I’ll need that back in an hour!\"",
    "setup": "A DHCP packet walks into a bar and asks for a beer.",
    "type": "programming"
  },
  {
    "punchline": "Bartender says, \"here, but I’ll need that back in an hour!\"",
    "setup": "A DHCP packet walks into a bar and asks for a beer.",
    "type": "programming"
  },
  {
    "punchline": "Even if you're wrong, you're only off by a bit.",
    "setup": "What's the best thing about a Boolean?",
    "type": "programming"
  }
]
</pre>

</details> <br>