<table width="100%" role="table">
<tbody><tr>
    <th width="35%">Permission node
    </th>
<th>Description
</th>
</tr>
<tr>
    <td><code>modifyworld.blocks.destroy.&lt;blockid&gt;</code></td>
    <td>Player can break <code>&lt;blockid&gt;</code>. It's also possible to specify <code>&lt;blockid&gt;</code> by name.  Example: <code>modifyworld.blocks.destroy.stone</code>
</td>
</tr>
<tr>
    <td><code>modifyworld.blocks.place.&lt;blockid&gt;</code></td>
    <td>Player can place <code>&lt;blockid&gt;</code>.  <b>NOTICE:</b> This permission requires <code>modifyworld.blocks.interact.&lt;blockid&gt;</code> to work properly.</td>
</tr>
<tr>
    <td><code>modifyworld.blocks.interact.&lt;blockid&gt;</code></td>
    <td>Player can interact with <code>&lt;blockid&gt;</code> (use levers, press buttons, etc.)</td>
</tr>
</tbody></table>