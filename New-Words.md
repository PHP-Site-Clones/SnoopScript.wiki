# New Words in SnoopScript
This is written for version 1.0, if this is outdated let the owners know.<br/>
SnoopScript uses str_ireplace() and 2 arrays to detect words!<br/>
Heres an example script:<br/>
```php
function Text($text){
  $Detect = array("What's up", "Hi!");
  $Replace = array("What's crackalackin'", "Wsp mf.");
  str_ireplace($Detect, $Replace, $text);
  return $text;
}
```
To actually make this work, you need a <i>Textarea and input submit button</i>.<br/>
You can do this by creating 2 html elements.<br/>
```html
<form method="POST">
  <textarea placeholder="Non-Snoop text here!" name="translatetext"><?=$result;?></textarea>
  <input type="submit" name="translate"/>
</form>
```
Now lets make our post request.
```php
if($_POST["translate"]){
  $result = Text($_POST["translatetext"]);
}
```
You should have a new working translator!