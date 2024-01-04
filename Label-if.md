# Label if
In this tag you need an attr called cond and it is equal to the JS conditions and you can also use tags that you created when comparing 

Example:
```html
<tag type="global" name="test"><textarea>Hey</textarea></tag>
<if cond="test == 'Hey'">
  <p>Hello!</p>
</if>
```

## Label else
This tag only works within an if and the tags placed after it will be executed if it is not equal to the if or elseIf condition.

Example:
```html
<tag type="global" name="test"><textarea>Hey</textarea></tag>
<if cond="test == 'Hey'">
  <p>Hello!</p>
  <else/>
  <p>No hello!</p>
</if>
```
## Label elseIf
This label is in case the main if does not match, but if you want to add another if of the same variable and this label can also be placed as many times as you want, unlike else, which can only be placed Can once that if the else goes to the end if it exists.

Example:
```html
<tag type="global" name="test"><textarea>Hey</textarea></tag>
<if cond="test == 'Hey'">
  <p>Hello!</p>
  <elseIf cond="test == 'no'"/>
  <p>No hello!</p>
</if>
```

### Example all together
```html
<tag type="global" name="test"><textarea>Hey</textarea></tag>
<if cond="test == 'Hey'">
  <p>Hello!</p>
  <elseIf cond="test == 'no'"/>
  <p>No hello!</p>
  <else/>
  <p>I have no idea ha ha</p>
</if>
```

Basically it's like JavaScript's if!