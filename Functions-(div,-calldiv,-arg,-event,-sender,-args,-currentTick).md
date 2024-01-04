The functions and event registration is the div tag and to call functions is the calldiv examples:
```html
<!--in create Tags-->
<tag type="global" name="testdiv"><div>
<server func json="getLogger().info">hey!</server><endline/>
</div>
</tag>

<!--Independent-->
<div id="testdiv1">
<server func json="getLogger().info">hey test!</server><endline/>
</div>

<!--With arguments works on tag and standalone-->
<div args="arg1, arg2">
<server func json="getLogger().info"><arg id="arg1"/></server><endline/>
</div>

<!--Log a server event example:-->
<div event="PlayerJoinEvent">
<!--Label to obtain event information-->
<event func json="getPlayer().sendMessage"><textarea>hey event</textarea></event>
</div>

<!--command:-->
<div id="exclusiveCommand" command>
  <p>hey</p>
  <sender func json="sendMessage"><textarea>hey<include><args/><map>0</map></include></textarea></sender>
</div>

<!--tasks:-->
<div id="tasktest" task>
<!--Code....-->
</div>
```