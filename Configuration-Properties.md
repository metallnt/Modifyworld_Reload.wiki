<table width="100%" role="table">
<thead>
<tr>
  <th width="20%">Property</th>
<th>Default Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td>informPlayers</td>
  <td>false</td>
  <td>Informs players if/when their permissions change</td>
</tr>
<tr>
  <td>itemRestrictions</td>
  <td>false</td>
  <td>Enable/disable item restrictions. If this is enabled, items not configured to be allowed will be removed from the player's inventory if it's found.</td>
</tr>
<tr>
  <td>messages.prohibitedItem</td>
  <td>You have prohibited item "%s".</td>
  <td>Message sent to players who have disallowed item(s)</td>
</tr>
<tr>
  <td>messages.whitelist</td>
  <td>You are not allowed to join this server. Goodbye!</td>
  <td>Message sent to clients not on the whitelist</td>
</tr>
<tr>
  <td>messages.permissionDenied</td>
  <td>Sorry, you don't have enough permissions</td>
  <td>What is sent to players trying to do something they are not allowed to</td>
</tr>
<tr>
  <td>whitelist</td>
  <td>false</td>
  <td>Enable/disable the whitelisting feature</td>
</tr>
<tr>
  <td>drop-restricted-item</td>
  <td>false</td>
  <td>If true, restricted items will be "ejected" from the player as if they dropped the items.  If false, the items will just dissappear.</td>
</tr>
<tr>
    <td>item-use-check</td>
    <td>false</td>
    <td>If true, modifyworld will enable the modifyworld.item.use.&lt;itemid&gt;.on.block.&lt;blockid&gt; node and check for rights to use &lt;itemid&gt; on &lt;blockid&gt;.  Note that this basically replaces the modifyworld.interact.&lt;entityName&gt; checks.</td>
</tr>
</tbody>
</table>