This tag is the same as JavaScript's for!

Condition equals JavaScript, To establish the condition, the cond attr is necessary.

Example:
```html
<tag type="global" name="testf"><map><add><textarea>Hello!</textarea></add><add>Hello2!</add></map></tag>
<tag type="global" name="text"><textarea/></tag>
<for cond="var i in testf">
  <tagupdat name="text" logic="+="><testf/><map>i</map></tagupdat>
</for>
<!--text Returned "Hello!Hello2!"-->
```