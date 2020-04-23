_I'm not a huge fan of the title of this page, but how else do you describe various odds and ends of editing things on the website?_

## [Research Consultation Form](https://www.lib.ua.edu/using-the-library/library-instruction/request-a-research-consultation/)

This [form](https://www.lib.ua.edu/using-the-library/library-instruction/request-a-research-consultation/) should be sent to the Head of GIS/Director of Branch Library Services. To edit who that form goes to, you'll need to change the value of this hidden input field:

```
<!-- Mandatory fields--><br /><input type=“hidden” name=“emailIDs” value=“[CHANGE_THIS_EMAIL]” />
```

Depending on who the form currently goes to, this value might be one or more email "IDs" separated by a comma. Using Caryl and Steven as an example it would look like this:

```
value="steven.j.turner,cewyatt"
```

The email address is tied to the staff directory database, so double check the [Staff Directory](https://www.lib.ua.edu/#/staffdir) page for the correct email ID.