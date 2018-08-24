The workflow pulls tip data from the web application into SharePoint. It was developed using 'Nintex Workflow for Sharepoint 2013', a drag-and-drop workflow design tool integrated into MPD's Office365 account.

Nintex does not currently offer native JSON support. The app specifications, however, called for JSON. Thus, to make this work, we were forced to hack together a workaround using Regular Expressions. See https://community.nintex.com/thread/4194?commentID=22010#comment-22010*

The workflow consists of the following steps:

1. We use the 'Build Dictionary' action to create an 'auth_key' variable to hold the API's authorization key. The key is a password-strength string of random 64 alpha-numeric characters (generated at https://www.grc.com/passwords.html). Its purpose is to prevent the public from using the API. *Note: The key must match the 'AUTH' global variable we set in our Azure environment. If AUTH changes, then the workflow must be updated.*

2. We use the 'Call HTTP Web Service' action to send a GET request to the API (again, this request *must* include the authorization key). A successful request returns a JSON, which we store in the variable 'json'. Because Nintex does not support JSON objects, we must store the API response as an ordinary string. The string will always look something like this:

    ```
    {"0": {"timestamp": "2018-4-26 19:39:2", "category": "homicide", "when": "2018-04-26", "where": "123 SW 4 Street", "details": "Body buried in the backyard", "suspect_1": ", "suspect_2": ", "suspect_3": ", "suspect_4": ", "suspect_5": "},"1": {"timestamp": "2018-4-26 19:47:23", "category": "fugitive", "when": ", "where": ", "details": " ,"suspect_1": "Suspect is a dark-skinned middle-aged female. Her legal name is: Jane Doe. She is armed with a firearm. She wears glasses. She may be located at: 123 SW 4 St. There are dogs at that location.", "suspect_2": "Suspect is a light-skinned adult male. His face is clean-shaven. He is armed with a knife.", "suspect_3": ", "suspect_4": ", "suspect_5": "}}
    ```

3. We use the 'Regular Expression' action to *extract* all tips from the string. Each tip consists of ten key/value pairs: `timestamp`, `category`, `when`, `where`, `details`, `suspect_1`, `suspect_2`, `suspect_3`, `suspect_4`, and `suspect_5`. The regex pattern selects every instance of the substring 'timestamp', and then continues selecting characters until it hits a closing curly brace (which marks the end of that tip). Each string found in this manner is added to an array (Nintex calls it a "collection") named `tips`. Using the previous example, the contents of `tips` would look like this (*note: single quotes are used here for readability, but Nintex renders them as escaped double quotes*) :

    ```
    ["'timestamp': '2018-4-26 19:39:2', 'category': 'homicide', 'when': '2018-04-26', 'where': '123 SW 4 Street', 'details': 'Body buried in the backyard', 'suspect_1':' ', 'suspect_2': '', 'suspect_3': '', 'suspect_4': '', 'suspect_5': ''", "'timestamp': '2018-4-26 19:47:23', 'category': 'fugitive', 'when': '', 'where': '', 'details': '', 'suspect_1': 'Suspect is a dark-skinned middle-aged female. Her legal name is believed to be: Jane Doe. She is armed with a firearm. She wears glasses. She may be located at: 123 SW 4 St. There are dogs at this location.', 'suspect_2': 'Suspect is a light-skinned adult male. His face is clean-shaven. He is armed with a knife.', 'suspect_3': '', 'suspect_4': '', 'suspect_5': ''"]
    ```

4. We use the 'For Each' action to loop through the collection. Each item in the collection is represented by the `for_each` iterator. Continuing the previous example, the first item in `tip` looks like this:

    ```
    "timestamp": "2018-4-26 19:39:2", "category": "homicide", "when": "2018-04-26", "where": "123 SW 4 Street", "details": "Body buried in the backyard", "suspect_1": "", "suspect_2": "", "suspect_3": "", "suspect_4": "", "suspect_5": ""
    ```

5. At this point, we would ideally use regex to select each value individually and save it to a string variable, but Nintex does not support that, so we have to add a few steps. First, for `each_tip`, we use the 'Regular Expression' action to find all empty values (`''`) and insert a hyphen into them, like this: `'-'` (*note: this is necessary for the regex in step #6 to work properly*).

6. Now we use the 'Regular Expression' action to *extract* each value and add it to the `values` collection. The regex pattern finds every instance of a colon followed by a space and double quote, then selects everything *after* that, until it hits another double quote. Thus, continuing the previous example, `values` looks like this:

    ```
    ["2018-4-26 19:39:2", "homicide", "2018-04-26", "123 SW 4 Street", "Body buried in the backyard", "-", "-", "-", "-", "-"]
    ```

7. Because `values` always contains ten items in the same order, we use the "Get Item from Collection" action to select each item by its index and assign it to a variable. For example, `values[0]` is saved to the variable `timestamp`, which looks like this:

    `"2018-4-26 19:39:2"`

8. We use the "Create List Item" action to add these ten items to a Sharepoint List.

9. We use the "Query List" action to create a collection (`recipients`) with the emails of the personnel to be notified whenever a tip is added to the List.

10. We use the "For Each" action to loop through `recipients`.

11. For `each_recipient`, we use the "Send an Email" action to alert the recipient that a new tip has come in.