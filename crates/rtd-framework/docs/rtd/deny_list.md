---
title: Module `rtd::deny_list`
---

Defines the <code><a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a></code> type. The <code><a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a></code> shared object is used to restrict access to
instances of certain core types from being used as inputs by specified addresses in the deny
list.


-  [Struct `DenyList`](#rtd_deny_list_DenyList)
-  [Struct `ConfigWriteCap`](#rtd_deny_list_ConfigWriteCap)
-  [Struct `ConfigKey`](#rtd_deny_list_ConfigKey)
-  [Struct `AddressKey`](#rtd_deny_list_AddressKey)
-  [Struct `GlobalPauseKey`](#rtd_deny_list_GlobalPauseKey)
-  [Struct `MigratedKey`](#rtd_deny_list_MigratedKey)
-  [Struct `PerTypeConfigCreated`](#rtd_deny_list_PerTypeConfigCreated)
-  [Struct `PerTypeList`](#rtd_deny_list_PerTypeList)
-  [Constants](#@Constants_0)
-  [Function `v2_add`](#rtd_deny_list_v2_add)
-  [Function `v2_remove`](#rtd_deny_list_v2_remove)
-  [Function `v2_contains_current_epoch`](#rtd_deny_list_v2_contains_current_epoch)
-  [Function `v2_contains_next_epoch`](#rtd_deny_list_v2_contains_next_epoch)
-  [Function `v2_enable_global_pause`](#rtd_deny_list_v2_enable_global_pause)
-  [Function `v2_disable_global_pause`](#rtd_deny_list_v2_disable_global_pause)
-  [Function `v2_is_global_pause_enabled_current_epoch`](#rtd_deny_list_v2_is_global_pause_enabled_current_epoch)
-  [Function `v2_is_global_pause_enabled_next_epoch`](#rtd_deny_list_v2_is_global_pause_enabled_next_epoch)
-  [Function `v2_mark_migrated`](#rtd_deny_list_v2_mark_migrated)
-  [Function `v2_is_migrated`](#rtd_deny_list_v2_is_migrated)
-  [Function `migrate_v1_to_v2`](#rtd_deny_list_migrate_v1_to_v2)
-  [Function `add_per_type_config`](#rtd_deny_list_add_per_type_config)
-  [Function `borrow_per_type_config_mut`](#rtd_deny_list_borrow_per_type_config_mut)
-  [Function `borrow_per_type_config`](#rtd_deny_list_borrow_per_type_config)
-  [Function `per_type_exists`](#rtd_deny_list_per_type_exists)
-  [Macro function `per_type_config_entry`](#rtd_deny_list_per_type_config_entry)
-  [Function `v1_add`](#rtd_deny_list_v1_add)
-  [Function `v1_per_type_list_add`](#rtd_deny_list_v1_per_type_list_add)
-  [Function `v1_remove`](#rtd_deny_list_v1_remove)
-  [Function `v1_per_type_list_remove`](#rtd_deny_list_v1_per_type_list_remove)
-  [Function `v1_contains`](#rtd_deny_list_v1_contains)
-  [Function `v1_per_type_list_contains`](#rtd_deny_list_v1_per_type_list_contains)
-  [Function `create`](#rtd_deny_list_create)
-  [Function `per_type_list`](#rtd_deny_list_per_type_list)


<pre><code><b>use</b> <a href="../std/address.md#std_address">std::address</a>;
<b>use</b> <a href="../std/ascii.md#std_ascii">std::ascii</a>;
<b>use</b> <a href="../std/bcs.md#std_bcs">std::bcs</a>;
<b>use</b> <a href="../std/option.md#std_option">std::option</a>;
<b>use</b> <a href="../std/string.md#std_string">std::string</a>;
<b>use</b> <a href="../std/type_name.md#std_type_name">std::type_name</a>;
<b>use</b> <a href="../std/vector.md#std_vector">std::vector</a>;
<b>use</b> <a href="../rtd/accumulator.md#rtd_accumulator">rtd::accumulator</a>;
<b>use</b> <a href="../rtd/accumulator_settlement.md#rtd_accumulator_settlement">rtd::accumulator_settlement</a>;
<b>use</b> <a href="../rtd/address.md#rtd_address">rtd::address</a>;
<b>use</b> <a href="../rtd/bag.md#rtd_bag">rtd::bag</a>;
<b>use</b> <a href="../rtd/bcs.md#rtd_bcs">rtd::bcs</a>;
<b>use</b> <a href="../rtd/config.md#rtd_config">rtd::config</a>;
<b>use</b> <a href="../rtd/dynamic_field.md#rtd_dynamic_field">rtd::dynamic_field</a>;
<b>use</b> <a href="../rtd/dynamic_object_field.md#rtd_dynamic_object_field">rtd::dynamic_object_field</a>;
<b>use</b> <a href="../rtd/event.md#rtd_event">rtd::event</a>;
<b>use</b> <a href="../rtd/hash.md#rtd_hash">rtd::hash</a>;
<b>use</b> <a href="../rtd/hex.md#rtd_hex">rtd::hex</a>;
<b>use</b> <a href="../rtd/object.md#rtd_object">rtd::object</a>;
<b>use</b> <a href="../rtd/party.md#rtd_party">rtd::party</a>;
<b>use</b> <a href="../rtd/table.md#rtd_table">rtd::table</a>;
<b>use</b> <a href="../rtd/transfer.md#rtd_transfer">rtd::transfer</a>;
<b>use</b> <a href="../rtd/tx_context.md#rtd_tx_context">rtd::tx_context</a>;
<b>use</b> <a href="../rtd/vec_map.md#rtd_vec_map">rtd::vec_map</a>;
<b>use</b> <a href="../rtd/vec_set.md#rtd_vec_set">rtd::vec_set</a>;
</code></pre>



<a name="rtd_deny_list_DenyList"></a>

## Struct `DenyList`

A shared object that stores the addresses that are blocked for a given core type.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a> <b>has</b> key
</code></pre>



<details>
<summary>Fields</summary>


<dl>
<dt>
<code>id: <a href="../rtd/object.md#rtd_object_UID">rtd::object::UID</a></code>
</dt>
<dd>
</dd>
<dt>
<code>lists: <a href="../rtd/bag.md#rtd_bag_Bag">rtd::bag::Bag</a></code>
</dt>
<dd>
 The individual deny lists.
</dd>
</dl>


</details>

<a name="rtd_deny_list_ConfigWriteCap"></a>

## Struct `ConfigWriteCap`

The capability used to write to the deny list config. Ensures that the Configs for the
DenyList are modified only by this module.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">ConfigWriteCap</a> <b>has</b> drop
</code></pre>



<details>
<summary>Fields</summary>


<dl>
</dl>


</details>

<a name="rtd_deny_list_ConfigKey"></a>

## Struct `ConfigKey`

The dynamic object field key used to store the <code>Config</code> for a given type, essentially a
<code>(per_type_index, per_type_key)</code> pair.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/deny_list.md#rtd_deny_list_ConfigKey">ConfigKey</a> <b>has</b> <b>copy</b>, drop, store
</code></pre>



<details>
<summary>Fields</summary>


<dl>
<dt>
<code>per_type_index: u64</code>
</dt>
<dd>
</dd>
<dt>
<code>per_type_key: vector&lt;u8&gt;</code>
</dt>
<dd>
</dd>
</dl>


</details>

<a name="rtd_deny_list_AddressKey"></a>

## Struct `AddressKey`

The setting key used to store the deny list for a given address in the <code>Config</code>.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/deny_list.md#rtd_deny_list_AddressKey">AddressKey</a> <b>has</b> <b>copy</b>, drop, store
</code></pre>



<details>
<summary>Fields</summary>


<dl>
<dt>
<code>0: <b>address</b></code>
</dt>
<dd>
</dd>
</dl>


</details>

<a name="rtd_deny_list_GlobalPauseKey"></a>

## Struct `GlobalPauseKey`

The setting key used to store the global pause setting in the <code>Config</code>.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/deny_list.md#rtd_deny_list_GlobalPauseKey">GlobalPauseKey</a> <b>has</b> <b>copy</b>, drop, store
</code></pre>



<details>
<summary>Fields</summary>


<dl>
</dl>


</details>

<a name="rtd_deny_list_MigratedKey"></a>

## Struct `MigratedKey`

The dynamic field key on <code><a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a></code> marking a type's deny list as migrated to
<code><a href="../rtd/coin_regulation.md#rtd_coin_regulation">rtd::coin_regulation</a></code>. The field exists iff the type has migrated.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/deny_list.md#rtd_deny_list_MigratedKey">MigratedKey</a> <b>has</b> <b>copy</b>, drop, store
</code></pre>



<details>
<summary>Fields</summary>


<dl>
<dt>
<code>0: <a href="../rtd/deny_list.md#rtd_deny_list_ConfigKey">rtd::deny_list::ConfigKey</a></code>
</dt>
<dd>
</dd>
</dl>


</details>

<a name="rtd_deny_list_PerTypeConfigCreated"></a>

## Struct `PerTypeConfigCreated`

The event emitted when a new <code>Config</code> is created for a given type. This can be useful for
tracking the <code>ID</code> of a type's <code>Config</code> object.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/deny_list.md#rtd_deny_list_PerTypeConfigCreated">PerTypeConfigCreated</a> <b>has</b> <b>copy</b>, drop, store
</code></pre>



<details>
<summary>Fields</summary>


<dl>
<dt>
<code>key: <a href="../rtd/deny_list.md#rtd_deny_list_ConfigKey">rtd::deny_list::ConfigKey</a></code>
</dt>
<dd>
</dd>
<dt>
<code>config_id: <a href="../rtd/object.md#rtd_object_ID">rtd::object::ID</a></code>
</dt>
<dd>
</dd>
</dl>


</details>

<a name="rtd_deny_list_PerTypeList"></a>

## Struct `PerTypeList`

Stores the addresses that are denied for a given core type.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">PerTypeList</a> <b>has</b> key, store
</code></pre>



<details>
<summary>Fields</summary>


<dl>
<dt>
<code>id: <a href="../rtd/object.md#rtd_object_UID">rtd::object::UID</a></code>
</dt>
<dd>
</dd>
<dt>
<code>denied_count: <a href="../rtd/table.md#rtd_table_Table">rtd::table::Table</a>&lt;<b>address</b>, u64&gt;</code>
</dt>
<dd>
 Number of object types that have been banned for a given address.
 Used to quickly skip checks for most addresses.
</dd>
<dt>
<code>denied_addresses: <a href="../rtd/table.md#rtd_table_Table">rtd::table::Table</a>&lt;vector&lt;u8&gt;, <a href="../rtd/vec_set.md#rtd_vec_set_VecSet">rtd::vec_set::VecSet</a>&lt;<b>address</b>&gt;&gt;</code>
</dt>
<dd>
 Set of addresses that are banned for a given type.
 For example with <code><a href="../rtd/coin.md#rtd_coin_Coin">rtd::coin::Coin</a></code>: If addresses A and B are banned from using
 "0...0123::my_coin::MY_COIN", this will be "0...0123::my_coin::MY_COIN" -> {A, B}.
</dd>
</dl>


</details>

<a name="@Constants_0"></a>

## Constants


<a name="rtd_deny_list_ENotSystemAddress"></a>

Trying to create a deny list object when not called by the system address.


<pre><code><b>const</b> <a href="../rtd/deny_list.md#rtd_deny_list_ENotSystemAddress">ENotSystemAddress</a>: u64 = 0;
</code></pre>



<a name="rtd_deny_list_ENotDenied"></a>

The specified address to be removed is not already in the deny list.


<pre><code><b>const</b> <a href="../rtd/deny_list.md#rtd_deny_list_ENotDenied">ENotDenied</a>: u64 = 1;
</code></pre>



<a name="rtd_deny_list_EInvalidAddress"></a>

The specified address cannot be added to the deny list.


<pre><code><b>const</b> <a href="../rtd/deny_list.md#rtd_deny_list_EInvalidAddress">EInvalidAddress</a>: u64 = 1;
</code></pre>



<a name="rtd_deny_list_COIN_INDEX"></a>

The index into the deny list vector for the <code><a href="../rtd/coin.md#rtd_coin_Coin">rtd::coin::Coin</a></code> type.


<pre><code><b>const</b> <a href="../rtd/deny_list.md#rtd_deny_list_COIN_INDEX">COIN_INDEX</a>: u64 = 0;
</code></pre>



<a name="rtd_deny_list_RESERVED"></a>

These addresses are reserved and cannot be added to the deny list.
The addresses listed are well known package and object addresses. So it would be
meaningless to add them to the deny list.


<pre><code><b>const</b> <a href="../rtd/deny_list.md#rtd_deny_list_RESERVED">RESERVED</a>: vector&lt;<b>address</b>&gt; = vector[0x0, 0x1, 0x2, 0x3, 0x4, 0x5, 0x6, 0x7, 0x8, 0x9, 0xa, 0xb, 0xc, 0xd, 0xe, 0xf, 0x403, 0xdee9];
</code></pre>



<a name="rtd_deny_list_v2_add"></a>

## Function `v2_add`



<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_add">v2_add</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;, addr: <b>address</b>, ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_add">v2_add</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
    addr: <b>address</b>,
    ctx: &<b>mut</b> TxContext,
) {
    <b>let</b> per_type_config = <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_per_type_config_entry">per_type_config_entry</a>!(per_type_index, per_type_key, ctx);
    <b>let</b> setting_name = <a href="../rtd/deny_list.md#rtd_deny_list_AddressKey">AddressKey</a>(addr);
    <b>let</b> next_epoch_entry = per_type_config.<b>entry</b>!&lt;_, <a href="../rtd/deny_list.md#rtd_deny_list_AddressKey">AddressKey</a>, bool&gt;(
        &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">ConfigWriteCap</a>(),
        setting_name,
        |_deny_list, _cap, _ctx| <b>true</b>,
        ctx,
    );
    *next_epoch_entry = <b>true</b>;
}
</code></pre>



</details>

<a name="rtd_deny_list_v2_remove"></a>

## Function `v2_remove`



<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_remove">v2_remove</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;, addr: <b>address</b>, ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_remove">v2_remove</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
    addr: <b>address</b>,
    ctx: &<b>mut</b> TxContext,
) {
    <b>let</b> per_type_config = <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_per_type_config_entry">per_type_config_entry</a>!(per_type_index, per_type_key, ctx);
    <b>let</b> setting_name = <a href="../rtd/deny_list.md#rtd_deny_list_AddressKey">AddressKey</a>(addr);
    per_type_config.remove_for_next_epoch&lt;_, <a href="../rtd/deny_list.md#rtd_deny_list_AddressKey">AddressKey</a>, bool&gt;(
        &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">ConfigWriteCap</a>(),
        setting_name,
        ctx,
    );
}
</code></pre>



</details>

<a name="rtd_deny_list_v2_contains_current_epoch"></a>

## Function `v2_contains_current_epoch`



<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_contains_current_epoch">v2_contains_current_epoch</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;, addr: <b>address</b>, ctx: &<a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>): bool
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_contains_current_epoch">v2_contains_current_epoch</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
    addr: <b>address</b>,
    ctx: &TxContext,
): bool {
    <b>if</b> (!<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_per_type_exists">per_type_exists</a>(per_type_index, per_type_key)) <b>return</b> <b>false</b>;
    <b>let</b> per_type_config = <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_borrow_per_type_config">borrow_per_type_config</a>(per_type_index, per_type_key);
    <b>let</b> setting_name = <a href="../rtd/deny_list.md#rtd_deny_list_AddressKey">AddressKey</a>(addr);
    <a href="../rtd/config.md#rtd_config_read_setting">config::read_setting</a>(<a href="../rtd/object.md#rtd_object_id">object::id</a>(per_type_config), setting_name, ctx).destroy_or!(<b>false</b>)
}
</code></pre>



</details>

<a name="rtd_deny_list_v2_contains_next_epoch"></a>

## Function `v2_contains_next_epoch`



<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_contains_next_epoch">v2_contains_next_epoch</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;, addr: <b>address</b>): bool
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_contains_next_epoch">v2_contains_next_epoch</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
    addr: <b>address</b>,
): bool {
    <b>if</b> (!<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_per_type_exists">per_type_exists</a>(per_type_index, per_type_key)) <b>return</b> <b>false</b>;
    <b>let</b> per_type_config = <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_borrow_per_type_config">borrow_per_type_config</a>(per_type_index, per_type_key);
    <b>let</b> setting_name = <a href="../rtd/deny_list.md#rtd_deny_list_AddressKey">AddressKey</a>(addr);
    per_type_config.read_setting_for_next_epoch(setting_name).destroy_or!(<b>false</b>)
}
</code></pre>



</details>

<a name="rtd_deny_list_v2_enable_global_pause"></a>

## Function `v2_enable_global_pause`



<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_enable_global_pause">v2_enable_global_pause</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;, ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_enable_global_pause">v2_enable_global_pause</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
    ctx: &<b>mut</b> TxContext,
) {
    <b>let</b> per_type_config = <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_per_type_config_entry">per_type_config_entry</a>!(per_type_index, per_type_key, ctx);
    <b>let</b> setting_name = <a href="../rtd/deny_list.md#rtd_deny_list_GlobalPauseKey">GlobalPauseKey</a>();
    <b>let</b> next_epoch_entry = per_type_config.<b>entry</b>!&lt;_, <a href="../rtd/deny_list.md#rtd_deny_list_GlobalPauseKey">GlobalPauseKey</a>, bool&gt;(
        &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">ConfigWriteCap</a>(),
        setting_name,
        |_deny_list, _cap, _ctx| <b>true</b>,
        ctx,
    );
    *next_epoch_entry = <b>true</b>;
}
</code></pre>



</details>

<a name="rtd_deny_list_v2_disable_global_pause"></a>

## Function `v2_disable_global_pause`



<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_disable_global_pause">v2_disable_global_pause</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;, ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_disable_global_pause">v2_disable_global_pause</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
    ctx: &<b>mut</b> TxContext,
) {
    <b>let</b> per_type_config = <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_per_type_config_entry">per_type_config_entry</a>!(per_type_index, per_type_key, ctx);
    <b>let</b> setting_name = <a href="../rtd/deny_list.md#rtd_deny_list_GlobalPauseKey">GlobalPauseKey</a>();
    per_type_config.remove_for_next_epoch&lt;_, <a href="../rtd/deny_list.md#rtd_deny_list_GlobalPauseKey">GlobalPauseKey</a>, bool&gt;(
        &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">ConfigWriteCap</a>(),
        setting_name,
        ctx,
    );
}
</code></pre>



</details>

<a name="rtd_deny_list_v2_is_global_pause_enabled_current_epoch"></a>

## Function `v2_is_global_pause_enabled_current_epoch`



<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_is_global_pause_enabled_current_epoch">v2_is_global_pause_enabled_current_epoch</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;, ctx: &<a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>): bool
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_is_global_pause_enabled_current_epoch">v2_is_global_pause_enabled_current_epoch</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
    ctx: &TxContext,
): bool {
    <b>if</b> (!<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_per_type_exists">per_type_exists</a>(per_type_index, per_type_key)) <b>return</b> <b>false</b>;
    <b>let</b> per_type_config = <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_borrow_per_type_config">borrow_per_type_config</a>(per_type_index, per_type_key);
    <b>let</b> setting_name = <a href="../rtd/deny_list.md#rtd_deny_list_GlobalPauseKey">GlobalPauseKey</a>();
    <a href="../rtd/config.md#rtd_config_read_setting">config::read_setting</a>(<a href="../rtd/object.md#rtd_object_id">object::id</a>(per_type_config), setting_name, ctx).destroy_or!(<b>false</b>)
}
</code></pre>



</details>

<a name="rtd_deny_list_v2_is_global_pause_enabled_next_epoch"></a>

## Function `v2_is_global_pause_enabled_next_epoch`



<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_is_global_pause_enabled_next_epoch">v2_is_global_pause_enabled_next_epoch</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;): bool
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_is_global_pause_enabled_next_epoch">v2_is_global_pause_enabled_next_epoch</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
): bool {
    <b>if</b> (!<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_per_type_exists">per_type_exists</a>(per_type_index, per_type_key)) <b>return</b> <b>false</b>;
    <b>let</b> per_type_config = <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_borrow_per_type_config">borrow_per_type_config</a>(per_type_index, per_type_key);
    <b>let</b> setting_name = <a href="../rtd/deny_list.md#rtd_deny_list_GlobalPauseKey">GlobalPauseKey</a>();
    per_type_config.read_setting_for_next_epoch(setting_name).destroy_or!(<b>false</b>)
}
</code></pre>



</details>

<a name="rtd_deny_list_v2_mark_migrated"></a>

## Function `v2_mark_migrated`

Mark the type as migrated to <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation">rtd::coin_regulation</a></code>. Aborts if it is already marked.


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_mark_migrated">v2_mark_migrated</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_mark_migrated">v2_mark_migrated</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
) {
    df::add(&<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.id, <a href="../rtd/deny_list.md#rtd_deny_list_MigratedKey">MigratedKey</a>(<a href="../rtd/deny_list.md#rtd_deny_list_ConfigKey">ConfigKey</a> { per_type_index, per_type_key }), <b>true</b>);
}
</code></pre>



</details>

<a name="rtd_deny_list_v2_is_migrated"></a>

## Function `v2_is_migrated`



<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_is_migrated">v2_is_migrated</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;): bool
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v2_is_migrated">v2_is_migrated</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
): bool {
    df::exists(&<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.id, <a href="../rtd/deny_list.md#rtd_deny_list_MigratedKey">MigratedKey</a>(<a href="../rtd/deny_list.md#rtd_deny_list_ConfigKey">ConfigKey</a> { per_type_index, per_type_key }))
}
</code></pre>



</details>

<a name="rtd_deny_list_migrate_v1_to_v2"></a>

## Function `migrate_v1_to_v2`



<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_migrate_v1_to_v2">migrate_v1_to_v2</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;, ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_migrate_v1_to_v2">migrate_v1_to_v2</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
    ctx: &<b>mut</b> TxContext,
) {
    <b>let</b> bag_entry: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">PerTypeList</a> = &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.lists[per_type_index];
    <b>let</b> elements = <b>if</b> (!bag_entry.denied_addresses.contains(per_type_key)) vector[] <b>else</b> bag_entry
        .denied_addresses
        .remove(per_type_key)
        .into_keys();
    elements.do_ref!(|addr| {
        <b>let</b> addr = *addr;
        <b>let</b> denied_count = &<b>mut</b> bag_entry.denied_count[addr];
        *denied_count = *denied_count - 1;
        <b>if</b> (*denied_count == 0) {
            bag_entry.denied_count.remove(addr);
        }
    });
    <b>let</b> per_type_config = <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_per_type_config_entry">per_type_config_entry</a>!(per_type_index, per_type_key, ctx);
    elements.do!(|addr| {
        <b>let</b> setting_name = <a href="../rtd/deny_list.md#rtd_deny_list_AddressKey">AddressKey</a>(addr);
        <b>let</b> next_epoch_entry = per_type_config.<b>entry</b>!&lt;_, <a href="../rtd/deny_list.md#rtd_deny_list_AddressKey">AddressKey</a>, bool&gt;(
            &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">ConfigWriteCap</a>(),
            setting_name,
            |_deny_list, _cap, _ctx| <b>true</b>,
            ctx,
        );
        *next_epoch_entry = <b>true</b>;
    });
}
</code></pre>



</details>

<a name="rtd_deny_list_add_per_type_config"></a>

## Function `add_per_type_config`



<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_add_per_type_config">add_per_type_config</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;, ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_add_per_type_config">add_per_type_config</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
    ctx: &<b>mut</b> TxContext,
) {
    <b>let</b> key = <a href="../rtd/deny_list.md#rtd_deny_list_ConfigKey">ConfigKey</a> { per_type_index, per_type_key };
    <b>let</b> <a href="../rtd/config.md#rtd_config">config</a> = <a href="../rtd/config.md#rtd_config_new">config::new</a>(&<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">ConfigWriteCap</a>(), ctx);
    <b>let</b> config_id = <a href="../rtd/object.md#rtd_object_id">object::id</a>(&<a href="../rtd/config.md#rtd_config">config</a>);
    ofield::internal_add(&<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.id, key, <a href="../rtd/config.md#rtd_config">config</a>);
    <a href="../rtd/event.md#rtd_event_emit">rtd::event::emit</a>(<a href="../rtd/deny_list.md#rtd_deny_list_PerTypeConfigCreated">PerTypeConfigCreated</a> { key, config_id });
}
</code></pre>



</details>

<a name="rtd_deny_list_borrow_per_type_config_mut"></a>

## Function `borrow_per_type_config_mut`



<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_borrow_per_type_config_mut">borrow_per_type_config_mut</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;): &<b>mut</b> <a href="../rtd/config.md#rtd_config_Config">rtd::config::Config</a>&lt;<a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">rtd::deny_list::ConfigWriteCap</a>&gt;
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_borrow_per_type_config_mut">borrow_per_type_config_mut</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
): &<b>mut</b> Config&lt;<a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">ConfigWriteCap</a>&gt; {
    <b>let</b> key = <a href="../rtd/deny_list.md#rtd_deny_list_ConfigKey">ConfigKey</a> { per_type_index, per_type_key };
    ofield::internal_borrow_mut(&<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.id, key)
}
</code></pre>



</details>

<a name="rtd_deny_list_borrow_per_type_config"></a>

## Function `borrow_per_type_config`



<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_borrow_per_type_config">borrow_per_type_config</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;): &<a href="../rtd/config.md#rtd_config_Config">rtd::config::Config</a>&lt;<a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">rtd::deny_list::ConfigWriteCap</a>&gt;
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_borrow_per_type_config">borrow_per_type_config</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    per_type_key: vector&lt;u8&gt;,
): &Config&lt;<a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">ConfigWriteCap</a>&gt; {
    <b>let</b> key = <a href="../rtd/deny_list.md#rtd_deny_list_ConfigKey">ConfigKey</a> { per_type_index, per_type_key };
    ofield::internal_borrow(&<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.id, key)
}
</code></pre>



</details>

<a name="rtd_deny_list_per_type_exists"></a>

## Function `per_type_exists`



<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_per_type_exists">per_type_exists</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;): bool
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_per_type_exists">per_type_exists</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>, per_type_index: u64, per_type_key: vector&lt;u8&gt;): bool {
    <b>let</b> key = <a href="../rtd/deny_list.md#rtd_deny_list_ConfigKey">ConfigKey</a> { per_type_index, per_type_key };
    ofield::exists(&<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.id, key)
}
</code></pre>



</details>

<a name="rtd_deny_list_per_type_config_entry"></a>

## Macro function `per_type_config_entry`



<pre><code><b>macro</b> <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_per_type_config_entry">per_type_config_entry</a>($<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, $per_type_index: u64, $per_type_key: vector&lt;u8&gt;, $ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>): &<b>mut</b> <a href="../rtd/config.md#rtd_config_Config">rtd::config::Config</a>&lt;<a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">rtd::deny_list::ConfigWriteCap</a>&gt;
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>macro</b> <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_per_type_config_entry">per_type_config_entry</a>(
    $<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    $per_type_index: u64,
    $per_type_key: vector&lt;u8&gt;,
    $ctx: &<b>mut</b> TxContext,
): &<b>mut</b> Config&lt;<a href="../rtd/deny_list.md#rtd_deny_list_ConfigWriteCap">ConfigWriteCap</a>&gt; {
    <b>let</b> <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a> = $<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>;
    <b>let</b> per_type_index = $per_type_index;
    <b>let</b> per_type_key = $per_type_key;
    <b>let</b> ctx = $ctx;
    <b>if</b> (!<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_per_type_exists">per_type_exists</a>(per_type_index, per_type_key)) {
        <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_add_per_type_config">add_per_type_config</a>(per_type_index, per_type_key, ctx);
    };
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.<a href="../rtd/deny_list.md#rtd_deny_list_borrow_per_type_config_mut">borrow_per_type_config_mut</a>(per_type_index, per_type_key)
}
</code></pre>



</details>

<a name="rtd_deny_list_v1_add"></a>

## Function `v1_add`

Adds the given address to the deny list of the specified type, preventing it
from interacting with instances of that type as an input to a transaction. For coins,
the type specified is the type of the coin, not the coin type itself. For example,
"00...0123::my_coin::MY_COIN" would be the type, not "00...02::coin::Coin".


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v1_add">v1_add</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, type: vector&lt;u8&gt;, addr: <b>address</b>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v1_add">v1_add</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    `type`: vector&lt;u8&gt;,
    addr: <b>address</b>,
) {
    <b>let</b> reserved = <a href="../rtd/deny_list.md#rtd_deny_list_RESERVED">RESERVED</a>;
    <b>assert</b>!(!reserved.contains(&addr), <a href="../rtd/deny_list.md#rtd_deny_list_EInvalidAddress">EInvalidAddress</a>);
    <b>let</b> bag_entry: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">PerTypeList</a> = &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.lists[per_type_index];
    bag_entry.<a href="../rtd/deny_list.md#rtd_deny_list_v1_per_type_list_add">v1_per_type_list_add</a>(`type`, addr)
}
</code></pre>



</details>

<a name="rtd_deny_list_v1_per_type_list_add"></a>

## Function `v1_per_type_list_add`



<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v1_per_type_list_add">v1_per_type_list_add</a>(list: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">rtd::deny_list::PerTypeList</a>, type: vector&lt;u8&gt;, addr: <b>address</b>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v1_per_type_list_add">v1_per_type_list_add</a>(list: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">PerTypeList</a>, `type`: vector&lt;u8&gt;, addr: <b>address</b>) {
    <b>if</b> (!list.denied_addresses.contains(`type`)) {
        list.denied_addresses.add(`type`, <a href="../rtd/vec_set.md#rtd_vec_set_empty">vec_set::empty</a>());
    };
    <b>let</b> denied_addresses = &<b>mut</b> list.denied_addresses[`type`];
    <b>let</b> already_denied = denied_addresses.contains(&addr);
    <b>if</b> (already_denied) <b>return</b>;
    denied_addresses.insert(addr);
    <b>if</b> (!list.denied_count.contains(addr)) {
        list.denied_count.add(addr, 0);
    };
    <b>let</b> denied_count = &<b>mut</b> list.denied_count[addr];
    *denied_count = *denied_count + 1;
}
</code></pre>



</details>

<a name="rtd_deny_list_v1_remove"></a>

## Function `v1_remove`

Removes a previously denied address from the list.
Aborts with <code><a href="../rtd/deny_list.md#rtd_deny_list_ENotDenied">ENotDenied</a></code> if the address is not on the list.


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v1_remove">v1_remove</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, type: vector&lt;u8&gt;, addr: <b>address</b>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v1_remove">v1_remove</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    `type`: vector&lt;u8&gt;,
    addr: <b>address</b>,
) {
    <b>let</b> reserved = <a href="../rtd/deny_list.md#rtd_deny_list_RESERVED">RESERVED</a>;
    <b>assert</b>!(!reserved.contains(&addr), <a href="../rtd/deny_list.md#rtd_deny_list_EInvalidAddress">EInvalidAddress</a>);
    <b>let</b> bag_entry: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">PerTypeList</a> = &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.lists[per_type_index];
    bag_entry.<a href="../rtd/deny_list.md#rtd_deny_list_v1_per_type_list_remove">v1_per_type_list_remove</a>(`type`, addr)
}
</code></pre>



</details>

<a name="rtd_deny_list_v1_per_type_list_remove"></a>

## Function `v1_per_type_list_remove`



<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v1_per_type_list_remove">v1_per_type_list_remove</a>(list: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">rtd::deny_list::PerTypeList</a>, type: vector&lt;u8&gt;, addr: <b>address</b>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v1_per_type_list_remove">v1_per_type_list_remove</a>(list: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">PerTypeList</a>, `type`: vector&lt;u8&gt;, addr: <b>address</b>) {
    <b>let</b> denied_addresses = &<b>mut</b> list.denied_addresses[`type`];
    <b>assert</b>!(denied_addresses.contains(&addr), <a href="../rtd/deny_list.md#rtd_deny_list_ENotDenied">ENotDenied</a>);
    denied_addresses.remove(&addr);
    <b>let</b> denied_count = &<b>mut</b> list.denied_count[addr];
    *denied_count = *denied_count - 1;
    <b>if</b> (*denied_count == 0) {
        list.denied_count.remove(addr);
    }
}
</code></pre>



</details>

<a name="rtd_deny_list_v1_contains"></a>

## Function `v1_contains`

Returns true iff the given address is denied for the given type.


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v1_contains">v1_contains</a>(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, per_type_index: u64, type: vector&lt;u8&gt;, addr: <b>address</b>): bool
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v1_contains">v1_contains</a>(
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a>,
    per_type_index: u64,
    `type`: vector&lt;u8&gt;,
    addr: <b>address</b>,
): bool {
    <b>let</b> reserved = <a href="../rtd/deny_list.md#rtd_deny_list_RESERVED">RESERVED</a>;
    <b>if</b> (reserved.contains(&addr)) <b>return</b> <b>false</b>;
    <b>let</b> bag_entry: &<a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">PerTypeList</a> = &<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>.lists[per_type_index];
    bag_entry.<a href="../rtd/deny_list.md#rtd_deny_list_v1_per_type_list_contains">v1_per_type_list_contains</a>(`type`, addr)
}
</code></pre>



</details>

<a name="rtd_deny_list_v1_per_type_list_contains"></a>

## Function `v1_per_type_list_contains`



<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v1_per_type_list_contains">v1_per_type_list_contains</a>(list: &<a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">rtd::deny_list::PerTypeList</a>, type: vector&lt;u8&gt;, addr: <b>address</b>): bool
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_v1_per_type_list_contains">v1_per_type_list_contains</a>(list: &<a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">PerTypeList</a>, `type`: vector&lt;u8&gt;, addr: <b>address</b>): bool {
    <b>if</b> (!list.denied_count.contains(addr)) <b>return</b> <b>false</b>;
    <b>let</b> denied_count = &list.denied_count[addr];
    <b>if</b> (*denied_count == 0) <b>return</b> <b>false</b>;
    <b>if</b> (!list.denied_addresses.contains(`type`)) <b>return</b> <b>false</b>;
    <b>let</b> denied_addresses = &list.denied_addresses[`type`];
    denied_addresses.contains(&addr)
}
</code></pre>



</details>

<a name="rtd_deny_list_create"></a>

## Function `create`

Creation of the deny list object is restricted to the system address
via a system transaction.


<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_create">create</a>(ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_create">create</a>(ctx: &<b>mut</b> TxContext) {
    <b>assert</b>!(ctx.sender() == @0x0, <a href="../rtd/deny_list.md#rtd_deny_list_ENotSystemAddress">ENotSystemAddress</a>);
    <b>let</b> <b>mut</b> lists = <a href="../rtd/bag.md#rtd_bag_new">bag::new</a>(ctx);
    lists.add(<a href="../rtd/deny_list.md#rtd_deny_list_COIN_INDEX">COIN_INDEX</a>, <a href="../rtd/deny_list.md#rtd_deny_list_per_type_list">per_type_list</a>(ctx));
    <b>let</b> deny_list_object = <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">DenyList</a> {
        id: <a href="../rtd/object.md#rtd_object_rtd_deny_list_object_id">object::rtd_deny_list_object_id</a>(),
        lists,
    };
    <a href="../rtd/transfer.md#rtd_transfer_share_object">transfer::share_object</a>(deny_list_object);
}
</code></pre>



</details>

<a name="rtd_deny_list_per_type_list"></a>

## Function `per_type_list`



<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_per_type_list">per_type_list</a>(ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>): <a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">rtd::deny_list::PerTypeList</a>
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/deny_list.md#rtd_deny_list_per_type_list">per_type_list</a>(ctx: &<b>mut</b> TxContext): <a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">PerTypeList</a> {
    <a href="../rtd/deny_list.md#rtd_deny_list_PerTypeList">PerTypeList</a> {
        id: <a href="../rtd/object.md#rtd_object_new">object::new</a>(ctx),
        denied_count: <a href="../rtd/table.md#rtd_table_new">table::new</a>(ctx),
        denied_addresses: <a href="../rtd/table.md#rtd_table_new">table::new</a>(ctx),
    }
}
</code></pre>



</details>
