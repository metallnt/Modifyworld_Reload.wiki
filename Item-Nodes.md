**See [Materials](https://minecraft-ru.gamepedia.com/1.16) for <itemid> values.**

<table width="100%" role="table">
<tbody><tr>
    <th width="35%">Permission node
    </th>
<th>Description
</th>
</tr>
<tr>
    <td><code>modifyworld.items.craft.&lt;itemid&gt;</code></td>
    <td>Player can craft <code>&lt;itemid&gt;</code>.</td>
</tr>
<tr>
    <td><code>modifyworld.items.drop.&lt;itemid&gt;</code></td>
    <td>Player can drop <code>&lt;itemid&gt;</code>.</td>
</tr>
<tr>
    <td><code>modifyworld.items.enchant.&lt;itemid&gt;</code></td>
    <td>Player can enchant <code>&lt;itemid&gt;</code>.</td>
</tr>
<tr>
    <td><code>modifyworld.items.have.&lt;itemid&gt;</code></td>
    <td>Player can have <code>&lt;itemid&gt;</code> in their inventory.  <code>itemRestrictions: true</code> need to be set for this to work.</td>
</tr>
<tr>
    <td><code>modifyworld.items.hold.&lt;itemid&gt;</code></td>
    <td>Player can have <code>&lt;itemid&gt;</code> in their hand.  <code>itemRestrictions: true</code> need to be set for this to work.</td>
</tr>
<tr>
    <td><code>modifyworld.items.pickup.&lt;itemid&gt;</code></td>
    <td>Player can pickup <code>&lt;itemid&gt;</code>. Also it's possible to specify <code>&lt;itemid&gt;</code> by name, example: <code>modifyworld.items.pickup.diamondpickaxe</code>
</td>
</tr>
<tr>
    <td><code>modifyworld.item.left.&lt;itemid&gt;.on.block.&lt;blockid&gt;</code></td>
    <td>Player can use left click &lt;itemid&gt; on block &lt;blockid&gt;.  <code>item-use-check: true</code> need to be set for this to work and is check in addition to the modifyworld.interact.&lt;entityName&gt; checks</td>
</tr>
<tr>
    <td><code>modifyworld.item.right.&lt;itemid&gt;.on.block.&lt;blockid&gt;</code></td>
    <td>Player can use right click &lt;itemid&gt; on block &lt;blockid&gt;.  <code>item-use-check: true</code> need to be set for this to work and is check in addition to the modifyworld.interact.&lt;entityName&gt; checks</td>
</tr>
<tr>
    <td><code>modifyworld.items.throw.&lt;itemid&gt;</code></td>
    <td>Player may throw eggs, snowballs, splash potions or experience bottles. Potion metadata excludes splash flag: <code>potion:34</code> will match a Splash Potion of Swiftness II.</td>
</tr>
<tr>
    <td><code>modifyworld.items.take.&lt;itemid&gt;.of.&lt;container&gt;</code></td>
    <td>Player may take items from containers, such as chests.</td>
</tr>
<tr>
    <td><code>modifyworld.items.put.&lt;itemid&gt;.of.&lt;container&gt;</code></td>
    <td>Player may put items in containers, such as chests.</td>
</tr>
</tbody></table>