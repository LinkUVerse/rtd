---
title: Module `rtd::coin_regulation`
---

Protocol-level address freezing, coin pausing, and seizing for regulated coins.

Seizing from an address is allowed only in an epoch after it was frozen. An address can be
unfrozen only in an epoch after the last <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a></code> for it was destroyed.


-  [Struct `FreezeList`](#rtd_coin_regulation_FreezeList)
-  [Struct `ComplianceCap`](#rtd_coin_regulation_ComplianceCap)
-  [Struct `SeizeAuth`](#rtd_coin_regulation_SeizeAuth)
-  [Struct `CoinTypeKey`](#rtd_coin_regulation_CoinTypeKey)
-  [Struct `CoinTypeState`](#rtd_coin_regulation_CoinTypeState)
-  [Struct `FrozenAddressKey`](#rtd_coin_regulation_FrozenAddressKey)
-  [Struct `FrozenAddressState`](#rtd_coin_regulation_FrozenAddressState)
-  [Struct `FreezeCountKey`](#rtd_coin_regulation_FreezeCountKey)
-  [Struct `AddressFrozen`](#rtd_coin_regulation_AddressFrozen)
-  [Struct `AddressUnfrozen`](#rtd_coin_regulation_AddressUnfrozen)
-  [Struct `AddressPermanentlyFrozen`](#rtd_coin_regulation_AddressPermanentlyFrozen)
-  [Struct `SeizeAuthIssued`](#rtd_coin_regulation_SeizeAuthIssued)
-  [Struct `SeizeAuthDestroyed`](#rtd_coin_regulation_SeizeAuthDestroyed)
-  [Struct `CoinTypePaused`](#rtd_coin_regulation_CoinTypePaused)
-  [Struct `CoinTypeUnpaused`](#rtd_coin_regulation_CoinTypeUnpaused)
-  [Struct `DenyCapMigrated`](#rtd_coin_regulation_DenyCapMigrated)
-  [Enum `UnfreezeLock`](#rtd_coin_regulation_UnfreezeLock)
-  [Constants](#@Constants_0)
-  [Function `freeze_address`](#rtd_coin_regulation_freeze_address)
-  [Function `unfreeze_address`](#rtd_coin_regulation_unfreeze_address)
-  [Function `permanently_freeze_address`](#rtd_coin_regulation_permanently_freeze_address)
-  [Function `issue_seize_auth`](#rtd_coin_regulation_issue_seize_auth)
-  [Function `destroy_seize_auth`](#rtd_coin_regulation_destroy_seize_auth)
-  [Function `transfer_seize_auth`](#rtd_coin_regulation_transfer_seize_auth)
-  [Function `enable_global_pause`](#rtd_coin_regulation_enable_global_pause)
-  [Function `disable_global_pause`](#rtd_coin_regulation_disable_global_pause)
-  [Function `is_frozen`](#rtd_coin_regulation_is_frozen)
-  [Function `is_permanently_frozen`](#rtd_coin_regulation_is_permanently_frozen)
-  [Function `is_global_pause_enabled`](#rtd_coin_regulation_is_global_pause_enabled)
-  [Function `seize_auths`](#rtd_coin_regulation_seize_auths)
-  [Function `compliance_cap_allow_global_pause`](#rtd_coin_regulation_compliance_cap_allow_global_pause)
-  [Function `seize_auth_frozen_address`](#rtd_coin_regulation_seize_auth_frozen_address)
-  [Function `seize_auth_frozen_epoch`](#rtd_coin_regulation_seize_auth_frozen_epoch)
-  [Function `new_compliance_cap`](#rtd_coin_regulation_new_compliance_cap)
-  [Function `migrate_from_deny_list`](#rtd_coin_regulation_migrate_from_deny_list)
-  [Function `create`](#rtd_coin_regulation_create)
-  [Function `add_frozen_address`](#rtd_coin_regulation_add_frozen_address)
-  [Function `count_freeze`](#rtd_coin_regulation_count_freeze)
-  [Function `coin_type_state_mut_or_add`](#rtd_coin_regulation_coin_type_state_mut_or_add)


<pre><code><b>use</b> <a href="../rtd/accumulator.md#rtd_accumulator">rtd::accumulator</a>;
<b>use</b> <a href="../rtd/accumulator_settlement.md#rtd_accumulator_settlement">rtd::accumulator_settlement</a>;
<b>use</b> <a href="../rtd/address.md#rtd_address">rtd::address</a>;
<b>use</b> <a href="../rtd/bag.md#rtd_bag">rtd::bag</a>;
<b>use</b> <a href="../rtd/balance.md#rtd_balance">rtd::balance</a>;
<b>use</b> <a href="../rtd/bcs.md#rtd_bcs">rtd::bcs</a>;
<b>use</b> <a href="../rtd/coin.md#rtd_coin">rtd::coin</a>;
<b>use</b> <a href="../rtd/config.md#rtd_config">rtd::config</a>;
<b>use</b> <a href="../rtd/deny_list.md#rtd_deny_list">rtd::deny_list</a>;
<b>use</b> <a href="../rtd/dynamic_field.md#rtd_dynamic_field">rtd::dynamic_field</a>;
<b>use</b> <a href="../rtd/dynamic_object_field.md#rtd_dynamic_object_field">rtd::dynamic_object_field</a>;
<b>use</b> <a href="../rtd/event.md#rtd_event">rtd::event</a>;
<b>use</b> <a href="../rtd/funds_accumulator.md#rtd_funds_accumulator">rtd::funds_accumulator</a>;
<b>use</b> <a href="../rtd/hash.md#rtd_hash">rtd::hash</a>;
<b>use</b> <a href="../rtd/hex.md#rtd_hex">rtd::hex</a>;
<b>use</b> <a href="../rtd/object.md#rtd_object">rtd::object</a>;
<b>use</b> <a href="../rtd/party.md#rtd_party">rtd::party</a>;
<b>use</b> <a href="../rtd/protocol_config.md#rtd_protocol_config">rtd::protocol_config</a>;
<b>use</b> <a href="../rtd/scratch.md#rtd_scratch">rtd::scratch</a>;
<b>use</b> <a href="../rtd/table.md#rtd_table">rtd::table</a>;
<b>use</b> <a href="../rtd/transfer.md#rtd_transfer">rtd::transfer</a>;
<b>use</b> <a href="../rtd/tx_context.md#rtd_tx_context">rtd::tx_context</a>;
<b>use</b> <a href="../rtd/types.md#rtd_types">rtd::types</a>;
<b>use</b> <a href="../rtd/url.md#rtd_url">rtd::url</a>;
<b>use</b> <a href="../rtd/vec_map.md#rtd_vec_map">rtd::vec_map</a>;
<b>use</b> <a href="../rtd/vec_set.md#rtd_vec_set">rtd::vec_set</a>;
<b>use</b> <a href="../std/address.md#std_address">std::address</a>;
<b>use</b> <a href="../std/ascii.md#std_ascii">std::ascii</a>;
<b>use</b> <a href="../std/bcs.md#std_bcs">std::bcs</a>;
<b>use</b> <a href="../std/internal.md#std_internal">std::internal</a>;
<b>use</b> <a href="../std/option.md#std_option">std::option</a>;
<b>use</b> <a href="../std/string.md#std_string">std::string</a>;
<b>use</b> <a href="../std/type_name.md#std_type_name">std::type_name</a>;
<b>use</b> <a href="../std/u128.md#std_u128">std::u128</a>;
<b>use</b> <a href="../std/vector.md#std_vector">std::vector</a>;
</code></pre>



<a name="rtd_coin_regulation_FreezeList"></a>

## Struct `FreezeList`

Singleton shared object holding the freeze and pause state of regulated coins.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a> <b>has</b> key
</code></pre>



<details>
<summary>Fields</summary>


<dl>
<dt>
<code>id: <a href="../rtd/object.md#rtd_object_UID">rtd::object::UID</a></code>
</dt>
<dd>
</dd>
</dl>


</details>

<a name="rtd_coin_regulation_ComplianceCap"></a>

## Struct `ComplianceCap`

Authorizes freezing, seizing, and pausing coin type <code>T</code>. A cap migrated from a <code>DenyCapV2</code>
keeps its object ID.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a>&lt;<b>phantom</b> T&gt; <b>has</b> key, store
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
<code>allow_global_pause: bool</code>
</dt>
<dd>
 Whether this cap may globally pause <code>T</code>.
</dd>
</dl>


</details>

<a name="rtd_coin_regulation_SeizeAuth"></a>

## Struct `SeizeAuth`

Authorizes seizing coin type <code>T</code> from <code>frozen_address</code>.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a>&lt;<b>phantom</b> T&gt; <b>has</b> key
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
<code>frozen_address: <b>address</b></code>
</dt>
<dd>
 The address this authorizes seizing from.
</dd>
<dt>
<code>frozen_epoch: u64</code>
</dt>
<dd>
 The epoch in which <code>frozen_address</code> was frozen.
</dd>
</dl>


</details>

<a name="rtd_coin_regulation_CoinTypeKey"></a>

## Struct `CoinTypeKey`

Dynamic field key on <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a></code>. A missing key means <code>T</code> is not paused and has no frozen
addresses.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeKey">CoinTypeKey</a>&lt;<b>phantom</b> T&gt; <b>has</b> <b>copy</b>, drop, store
</code></pre>



<details>
<summary>Fields</summary>


<dl>
</dl>


</details>

<a name="rtd_coin_regulation_CoinTypeState"></a>

## Struct `CoinTypeState`

The value under <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeKey">CoinTypeKey</a>&lt;T&gt;</code>: the freeze and pause state of <code>T</code>.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeState">CoinTypeState</a> <b>has</b> store
</code></pre>



<details>
<summary>Fields</summary>


<dl>
<dt>
<code>paused: bool</code>
</dt>
<dd>
 Whether every transaction touching <code>T</code> is rejected.
</dd>
<dt>
<code>num_frozen_addresses: u64</code>
</dt>
<dd>
 The number of addresses frozen for <code>T</code>.
</dd>
</dl>


</details>

<a name="rtd_coin_regulation_FrozenAddressKey"></a>

## Struct `FrozenAddressKey`

Dynamic field key on <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a></code>, holding the frozen address. Exists iff that address is
frozen for <code>T</code>.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressKey">FrozenAddressKey</a>&lt;<b>phantom</b> T&gt; <b>has</b> <b>copy</b>, drop, store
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

<a name="rtd_coin_regulation_FrozenAddressState"></a>

## Struct `FrozenAddressState`

The value under <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressKey">FrozenAddressKey</a>&lt;T&gt;</code>: the state of one frozen address.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressState">FrozenAddressState</a> <b>has</b> store
</code></pre>



<details>
<summary>Fields</summary>


<dl>
<dt>
<code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auths">seize_auths</a>: <a href="../rtd/vec_set.md#rtd_vec_set_VecSet">rtd::vec_set::VecSet</a>&lt;<a href="../rtd/object.md#rtd_object_ID">rtd::object::ID</a>&gt;</code>
</dt>
<dd>
 The IDs of the outstanding <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a></code>s for this address.
</dd>
<dt>
<code>frozen_epoch: u64</code>
</dt>
<dd>
 The epoch in which this address was frozen.
</dd>
<dt>
<code>unfreeze_lock: <a href="../rtd/coin_regulation.md#rtd_coin_regulation_UnfreezeLock">rtd::coin_regulation::UnfreezeLock</a></code>
</dt>
<dd>
 The restriction on unfreezing this address.
</dd>
</dl>


</details>

<a name="rtd_coin_regulation_FreezeCountKey"></a>

## Struct `FreezeCountKey`

Scratch key counting the addresses newly frozen in the current transaction.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeCountKey">FreezeCountKey</a> <b>has</b> <b>copy</b>, drop
</code></pre>



<details>
<summary>Fields</summary>


<dl>
</dl>


</details>

<a name="rtd_coin_regulation_AddressFrozen"></a>

## Struct `AddressFrozen`

Event: the address was frozen for <code>T</code>.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_AddressFrozen">AddressFrozen</a>&lt;<b>phantom</b> T&gt; <b>has</b> <b>copy</b>, drop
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

<a name="rtd_coin_regulation_AddressUnfrozen"></a>

## Struct `AddressUnfrozen`

Event: the address was unfrozen for <code>T</code>.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_AddressUnfrozen">AddressUnfrozen</a>&lt;<b>phantom</b> T&gt; <b>has</b> <b>copy</b>, drop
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

<a name="rtd_coin_regulation_AddressPermanentlyFrozen"></a>

## Struct `AddressPermanentlyFrozen`

Event: the address was permanently frozen for <code>T</code>.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_AddressPermanentlyFrozen">AddressPermanentlyFrozen</a>&lt;<b>phantom</b> T&gt; <b>has</b> <b>copy</b>, drop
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

<a name="rtd_coin_regulation_SeizeAuthIssued"></a>

## Struct `SeizeAuthIssued`

Event: a <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a>&lt;T&gt;</code> was issued for <code>frozen_address</code>.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuthIssued">SeizeAuthIssued</a>&lt;<b>phantom</b> T&gt; <b>has</b> <b>copy</b>, drop
</code></pre>



<details>
<summary>Fields</summary>


<dl>
<dt>
<code>id: <a href="../rtd/object.md#rtd_object_ID">rtd::object::ID</a></code>
</dt>
<dd>
 The ID of the issued <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a></code>.
</dd>
<dt>
<code>frozen_address: <b>address</b></code>
</dt>
<dd>
 The address it authorizes seizing from.
</dd>
</dl>


</details>

<a name="rtd_coin_regulation_SeizeAuthDestroyed"></a>

## Struct `SeizeAuthDestroyed`

Event: a <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a>&lt;T&gt;</code> for <code>frozen_address</code> was destroyed.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuthDestroyed">SeizeAuthDestroyed</a>&lt;<b>phantom</b> T&gt; <b>has</b> <b>copy</b>, drop
</code></pre>



<details>
<summary>Fields</summary>


<dl>
<dt>
<code>id: <a href="../rtd/object.md#rtd_object_ID">rtd::object::ID</a></code>
</dt>
<dd>
 The ID of the destroyed <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a></code>.
</dd>
<dt>
<code>frozen_address: <b>address</b></code>
</dt>
<dd>
 The address it authorized seizing from.
</dd>
</dl>


</details>

<a name="rtd_coin_regulation_CoinTypePaused"></a>

## Struct `CoinTypePaused`

Event: <code>T</code> was globally paused.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypePaused">CoinTypePaused</a>&lt;<b>phantom</b> T&gt; <b>has</b> <b>copy</b>, drop
</code></pre>



<details>
<summary>Fields</summary>


<dl>
</dl>


</details>

<a name="rtd_coin_regulation_CoinTypeUnpaused"></a>

## Struct `CoinTypeUnpaused`

Event: the global pause of <code>T</code> was lifted.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeUnpaused">CoinTypeUnpaused</a>&lt;<b>phantom</b> T&gt; <b>has</b> <b>copy</b>, drop
</code></pre>



<details>
<summary>Fields</summary>


<dl>
</dl>


</details>

<a name="rtd_coin_regulation_DenyCapMigrated"></a>

## Struct `DenyCapMigrated`

Event: the <code>DenyCapV2</code> for <code>T</code> was replaced by the <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a></code> <code>cap</code>, keeping its ID.


<pre><code><b>public</b> <b>struct</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_DenyCapMigrated">DenyCapMigrated</a>&lt;<b>phantom</b> T&gt; <b>has</b> <b>copy</b>, drop
</code></pre>



<details>
<summary>Fields</summary>


<dl>
<dt>
<code>cap: <a href="../rtd/object.md#rtd_object_ID">rtd::object::ID</a></code>
</dt>
<dd>
 The ID of the <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a></code>, which is also the ID of the replaced <code>DenyCapV2</code>.
</dd>
</dl>


</details>

<a name="rtd_coin_regulation_UnfreezeLock"></a>

## Enum `UnfreezeLock`

A restriction on unfreezing an address, in addition to its outstanding <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a></code>s.


<pre><code><b>public</b> <b>enum</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_UnfreezeLock">UnfreezeLock</a> <b>has</b> <b>copy</b>, drop, store
</code></pre>



<details>
<summary>Variants</summary>


<dl>
<dt>
Variant <code>None</code>
</dt>
<dd>
 No restriction.
</dd>
<dt>
Variant <code>UntilEpoch</code>
</dt>
<dd>
 Unfreezing is allowed only from this epoch on, the epoch after the last
 <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_destroy_seize_auth">destroy_seize_auth</a></code>.
</dd>

<dl>
<dt>
<code>0: u64</code>
</dt>
<dd>
</dd>
</dl>

<dt>
Variant <code>Permanent</code>
</dt>
<dd>
 The address can never be unfrozen.
</dd>
</dl>


</details>

<a name="@Constants_0"></a>

## Constants


<a name="rtd_coin_regulation_ENotSystemAddress"></a>



<pre><code>#[error]
<b>const</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ENotSystemAddress">ENotSystemAddress</a>: vector&lt;u8&gt; = b"Only the system can <a href="../rtd/coin_regulation.md#rtd_coin_regulation_create">create</a> the <b>freeze</b> list.";
</code></pre>



<a name="rtd_coin_regulation_EAlreadyFrozen"></a>



<pre><code>#[error]
<b>const</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_EAlreadyFrozen">EAlreadyFrozen</a>: vector&lt;u8&gt; = b"The <b>address</b> is already frozen <b>for</b> this <a href="../rtd/coin.md#rtd_coin">coin</a> type.";
</code></pre>



<a name="rtd_coin_regulation_ENotFrozen"></a>



<pre><code>#[error]
<b>const</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ENotFrozen">ENotFrozen</a>: vector&lt;u8&gt; = b"The <b>address</b> is not frozen <b>for</b> this <a href="../rtd/coin.md#rtd_coin">coin</a> type.";
</code></pre>



<a name="rtd_coin_regulation_ESeizeAuthsOutstanding"></a>



<pre><code>#[error]
<b>const</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ESeizeAuthsOutstanding">ESeizeAuthsOutstanding</a>: vector&lt;u8&gt; = b"The <b>address</b> cannot be unfrozen <b>while</b> any <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a> <b>for</b> it exists.";
</code></pre>



<a name="rtd_coin_regulation_EPermanentlyFrozen"></a>



<pre><code>#[error]
<b>const</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_EPermanentlyFrozen">EPermanentlyFrozen</a>: vector&lt;u8&gt; = b"The <b>address</b> is permanently frozen <b>for</b> this <a href="../rtd/coin.md#rtd_coin">coin</a> type.";
</code></pre>



<a name="rtd_coin_regulation_EGlobalPauseNotAllowed"></a>



<pre><code>#[error]
<b>const</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_EGlobalPauseNotAllowed">EGlobalPauseNotAllowed</a>: vector&lt;u8&gt; = b"The <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a> does not allow global pause.";
</code></pre>



<a name="rtd_coin_regulation_EUnfreezeTooEarly"></a>



<pre><code>#[error]
<b>const</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_EUnfreezeTooEarly">EUnfreezeTooEarly</a>: vector&lt;u8&gt; = b"The <b>address</b> cannot be unfrozen until the epoch after its last <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a> was destroyed.";
</code></pre>



<a name="rtd_coin_regulation_ECoinTypeStateExists"></a>



<pre><code>#[error]
<b>const</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ECoinTypeStateExists">ECoinTypeStateExists</a>: vector&lt;u8&gt; = b"The <a href="../rtd/coin.md#rtd_coin">coin</a> type already <b>has</b> <b>freeze</b> list state.";
</code></pre>



<a name="rtd_coin_regulation_ETooManyFreezes"></a>



<pre><code>#[error]
<b>const</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ETooManyFreezes">ETooManyFreezes</a>: vector&lt;u8&gt; = b"Too many addresses frozen in this transaction.";
</code></pre>



<a name="rtd_coin_regulation_MAX_FREEZES_PER_TRANSACTION"></a>

The maximum number of addresses newly frozen by <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_freeze_address">freeze_address</a></code> or <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_permanently_freeze_address">permanently_freeze_address</a></code>
in one transaction.


<pre><code><b>const</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_MAX_FREEZES_PER_TRANSACTION">MAX_FREEZES_PER_TRANSACTION</a>: u64 = 8;
</code></pre>



<a name="rtd_coin_regulation_freeze_address"></a>

## Function `freeze_address`

Freeze <code>addr</code> for <code>T</code>.
Aborts if <code>addr</code> is already frozen.
Aborts if the transaction already froze <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_MAX_FREEZES_PER_TRANSACTION">MAX_FREEZES_PER_TRANSACTION</a></code> addresses.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_freeze_address">freeze_address</a>&lt;T&gt;(list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>, _cap: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">rtd::coin_regulation::ComplianceCap</a>&lt;T&gt;, addr: <b>address</b>, ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_freeze_address">freeze_address</a>&lt;T&gt;(
    list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>,
    _cap: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a>&lt;T&gt;,
    addr: <b>address</b>,
    ctx: &<b>mut</b> TxContext,
) {
    <a href="../rtd/coin_regulation.md#rtd_coin_regulation_count_freeze">count_freeze</a>(ctx);
    list.<a href="../rtd/coin_regulation.md#rtd_coin_regulation_add_frozen_address">add_frozen_address</a>&lt;T&gt;(addr, UnfreezeLock::None, ctx);
}
</code></pre>



</details>

<a name="rtd_coin_regulation_unfreeze_address"></a>

## Function `unfreeze_address`

Unfreeze <code>addr</code> for <code>T</code>. Aborts unless <code>addr</code> is frozen, not permanently, has no outstanding
<code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a></code>, and the current epoch is later than that of its last <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a></code> destroy, if any.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_unfreeze_address">unfreeze_address</a>&lt;T&gt;(list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>, _cap: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">rtd::coin_regulation::ComplianceCap</a>&lt;T&gt;, addr: <b>address</b>, ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_unfreeze_address">unfreeze_address</a>&lt;T&gt;(
    list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>,
    _cap: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a>&lt;T&gt;,
    addr: <b>address</b>,
    ctx: &<b>mut</b> TxContext,
) {
    <b>let</b> key = <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressKey">FrozenAddressKey</a>&lt;T&gt;(addr);
    <b>assert</b>!(df::exists(&list.id, key), <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ENotFrozen">ENotFrozen</a>);
    <b>let</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressState">FrozenAddressState</a> { <a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auths">seize_auths</a>, frozen_epoch: _, unfreeze_lock } = df::remove(
        &<b>mut</b> list.id,
        key,
    );
    <b>assert</b>!(<a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auths">seize_auths</a>.is_empty(), <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ESeizeAuthsOutstanding">ESeizeAuthsOutstanding</a>);
    match (unfreeze_lock) {
        UnfreezeLock::None =&gt; (),
        UnfreezeLock::UntilEpoch(epoch) =&gt; <b>assert</b>!(ctx.epoch() &gt;= epoch, <a href="../rtd/coin_regulation.md#rtd_coin_regulation_EUnfreezeTooEarly">EUnfreezeTooEarly</a>),
        UnfreezeLock::Permanent =&gt; <b>abort</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_EPermanentlyFrozen">EPermanentlyFrozen</a>,
    };
    <b>let</b> state: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeState">CoinTypeState</a> = df::borrow_mut(&<b>mut</b> list.id, <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeKey">CoinTypeKey</a>&lt;T&gt;());
    state.num_frozen_addresses = state.num_frozen_addresses - 1;
    <a href="../rtd/event.md#rtd_event_emit">event::emit</a>(<a href="../rtd/coin_regulation.md#rtd_coin_regulation_AddressUnfrozen">AddressUnfrozen</a>&lt;T&gt;(addr));
}
</code></pre>



</details>

<a name="rtd_coin_regulation_permanently_freeze_address"></a>

## Function `permanently_freeze_address`

Freeze <code>addr</code> for <code>T</code> if it is not frozen, and prevent it from ever being unfrozen.
Aborts if <code>addr</code> is newly frozen and the transaction already froze
<code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_MAX_FREEZES_PER_TRANSACTION">MAX_FREEZES_PER_TRANSACTION</a></code> addresses.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_permanently_freeze_address">permanently_freeze_address</a>&lt;T&gt;(list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>, _cap: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">rtd::coin_regulation::ComplianceCap</a>&lt;T&gt;, addr: <b>address</b>, ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_permanently_freeze_address">permanently_freeze_address</a>&lt;T&gt;(
    list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>,
    _cap: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a>&lt;T&gt;,
    addr: <b>address</b>,
    ctx: &<b>mut</b> TxContext,
) {
    <b>let</b> key = <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressKey">FrozenAddressKey</a>&lt;T&gt;(addr);
    <b>if</b> (df::exists(&list.id, key)) {
        <b>let</b> state: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressState">FrozenAddressState</a> = df::borrow_mut(&<b>mut</b> list.id, key);
        state.unfreeze_lock = UnfreezeLock::Permanent;
    } <b>else</b> {
        <a href="../rtd/coin_regulation.md#rtd_coin_regulation_count_freeze">count_freeze</a>(ctx);
        list.<a href="../rtd/coin_regulation.md#rtd_coin_regulation_add_frozen_address">add_frozen_address</a>&lt;T&gt;(addr, UnfreezeLock::Permanent, ctx);
    };
    <a href="../rtd/event.md#rtd_event_emit">event::emit</a>(<a href="../rtd/coin_regulation.md#rtd_coin_regulation_AddressPermanentlyFrozen">AddressPermanentlyFrozen</a>&lt;T&gt;(addr));
}
</code></pre>



</details>

<a name="rtd_coin_regulation_issue_seize_auth"></a>

## Function `issue_seize_auth`

Issue a <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a></code> for the frozen <code>addr</code>. Aborts if <code>addr</code> is not frozen.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_issue_seize_auth">issue_seize_auth</a>&lt;T&gt;(list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>, _cap: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">rtd::coin_regulation::ComplianceCap</a>&lt;T&gt;, addr: <b>address</b>, ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>): <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">rtd::coin_regulation::SeizeAuth</a>&lt;T&gt;
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_issue_seize_auth">issue_seize_auth</a>&lt;T&gt;(
    list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>,
    _cap: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a>&lt;T&gt;,
    addr: <b>address</b>,
    ctx: &<b>mut</b> TxContext,
): <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a>&lt;T&gt; {
    <b>let</b> key = <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressKey">FrozenAddressKey</a>&lt;T&gt;(addr);
    <b>assert</b>!(df::exists(&list.id, key), <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ENotFrozen">ENotFrozen</a>);
    <b>let</b> state: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressState">FrozenAddressState</a> = df::borrow_mut(&<b>mut</b> list.id, key);
    <b>let</b> auth = <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a>&lt;T&gt; {
        id: <a href="../rtd/object.md#rtd_object_new">object::new</a>(ctx),
        frozen_address: addr,
        frozen_epoch: state.frozen_epoch,
    };
    <b>let</b> id = <a href="../rtd/object.md#rtd_object_id">object::id</a>(&auth);
    state.<a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auths">seize_auths</a>.insert(id);
    <a href="../rtd/event.md#rtd_event_emit">event::emit</a>(<a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuthIssued">SeizeAuthIssued</a>&lt;T&gt; { id, frozen_address: addr });
    auth
}
</code></pre>



</details>

<a name="rtd_coin_regulation_destroy_seize_auth"></a>

## Function `destroy_seize_auth`

Destroy <code>auth</code> and remove it from its address's outstanding <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a></code>s.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_destroy_seize_auth">destroy_seize_auth</a>&lt;T&gt;(list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>, auth: <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">rtd::coin_regulation::SeizeAuth</a>&lt;T&gt;, ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_destroy_seize_auth">destroy_seize_auth</a>&lt;T&gt;(list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>, auth: <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a>&lt;T&gt;, ctx: &<b>mut</b> TxContext) {
    <b>let</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a> { id, frozen_address, frozen_epoch: _ } = auth;
    <b>let</b> auth_id = id.to_inner();
    <b>let</b> state: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressState">FrozenAddressState</a> = df::borrow_mut(
        &<b>mut</b> list.id,
        <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressKey">FrozenAddressKey</a>&lt;T&gt;(frozen_address),
    );
    state.<a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auths">seize_auths</a>.remove(&auth_id);
    <b>if</b> (state.unfreeze_lock != UnfreezeLock::Permanent) {
        state.unfreeze_lock = UnfreezeLock::UntilEpoch(ctx.epoch() + 1);
    };
    id.delete();
    <a href="../rtd/event.md#rtd_event_emit">event::emit</a>(<a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuthDestroyed">SeizeAuthDestroyed</a>&lt;T&gt; { id: auth_id, frozen_address });
}
</code></pre>



</details>

<a name="rtd_coin_regulation_transfer_seize_auth"></a>

## Function `transfer_seize_auth`

Transfer <code>auth</code> to <code>recipient</code>.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_transfer_seize_auth">transfer_seize_auth</a>&lt;T&gt;(auth: <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">rtd::coin_regulation::SeizeAuth</a>&lt;T&gt;, recipient: <b>address</b>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_transfer_seize_auth">transfer_seize_auth</a>&lt;T&gt;(auth: <a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a>&lt;T&gt;, recipient: <b>address</b>) {
    <a href="../rtd/transfer.md#rtd_transfer_transfer">transfer::transfer</a>(auth, recipient)
}
</code></pre>



</details>

<a name="rtd_coin_regulation_enable_global_pause"></a>

## Function `enable_global_pause`

Globally pause <code>T</code>. Aborts if <code>cap</code> does not allow global pause.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_enable_global_pause">enable_global_pause</a>&lt;T&gt;(list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>, cap: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">rtd::coin_regulation::ComplianceCap</a>&lt;T&gt;, _ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_enable_global_pause">enable_global_pause</a>&lt;T&gt;(
    list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>,
    cap: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a>&lt;T&gt;,
    _ctx: &<b>mut</b> TxContext,
) {
    <b>assert</b>!(cap.allow_global_pause, <a href="../rtd/coin_regulation.md#rtd_coin_regulation_EGlobalPauseNotAllowed">EGlobalPauseNotAllowed</a>);
    list.<a href="../rtd/coin_regulation.md#rtd_coin_regulation_coin_type_state_mut_or_add">coin_type_state_mut_or_add</a>&lt;T&gt;().paused = <b>true</b>;
    <a href="../rtd/event.md#rtd_event_emit">event::emit</a>(<a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypePaused">CoinTypePaused</a>&lt;T&gt;());
}
</code></pre>



</details>

<a name="rtd_coin_regulation_disable_global_pause"></a>

## Function `disable_global_pause`

Lift the global pause of <code>T</code>. Aborts if <code>cap</code> does not allow global pause.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_disable_global_pause">disable_global_pause</a>&lt;T&gt;(list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>, cap: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">rtd::coin_regulation::ComplianceCap</a>&lt;T&gt;, _ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_disable_global_pause">disable_global_pause</a>&lt;T&gt;(
    list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>,
    cap: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a>&lt;T&gt;,
    _ctx: &<b>mut</b> TxContext,
) {
    <b>assert</b>!(cap.allow_global_pause, <a href="../rtd/coin_regulation.md#rtd_coin_regulation_EGlobalPauseNotAllowed">EGlobalPauseNotAllowed</a>);
    df::get_mut_do!(&<b>mut</b> list.id, <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeKey">CoinTypeKey</a>&lt;T&gt;(), |state: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeState">CoinTypeState</a>| {
        state.paused = <b>false</b>
    });
    <a href="../rtd/event.md#rtd_event_emit">event::emit</a>(<a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeUnpaused">CoinTypeUnpaused</a>&lt;T&gt;());
}
</code></pre>



</details>

<a name="rtd_coin_regulation_is_frozen"></a>

## Function `is_frozen`

Whether <code>addr</code> is frozen for <code>T</code>.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_is_frozen">is_frozen</a>&lt;T&gt;(list: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>, addr: <b>address</b>): bool
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_is_frozen">is_frozen</a>&lt;T&gt;(list: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>, addr: <b>address</b>): bool {
    df::exists(&list.id, <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressKey">FrozenAddressKey</a>&lt;T&gt;(addr))
}
</code></pre>



</details>

<a name="rtd_coin_regulation_is_permanently_frozen"></a>

## Function `is_permanently_frozen`

Whether <code>addr</code> is permanently frozen for <code>T</code>.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_is_permanently_frozen">is_permanently_frozen</a>&lt;T&gt;(list: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>, addr: <b>address</b>): bool
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_is_permanently_frozen">is_permanently_frozen</a>&lt;T&gt;(list: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>, addr: <b>address</b>): bool {
    df::get_fold!(
        &list.id,
        <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressKey">FrozenAddressKey</a>&lt;T&gt;(addr),
        <b>false</b>,
        |state: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressState">FrozenAddressState</a>| state.unfreeze_lock == UnfreezeLock::Permanent,
    )
}
</code></pre>



</details>

<a name="rtd_coin_regulation_is_global_pause_enabled"></a>

## Function `is_global_pause_enabled`

Whether <code>T</code> is globally paused.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_is_global_pause_enabled">is_global_pause_enabled</a>&lt;T&gt;(list: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>): bool
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_is_global_pause_enabled">is_global_pause_enabled</a>&lt;T&gt;(list: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>): bool {
    df::get_fold!(&list.id, <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeKey">CoinTypeKey</a>&lt;T&gt;(), <b>false</b>, |state: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeState">CoinTypeState</a>| state.paused)
}
</code></pre>



</details>

<a name="rtd_coin_regulation_seize_auths"></a>

## Function `seize_auths`

The IDs of the outstanding <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a></code>s for <code>addr</code>, empty if <code>addr</code> is not frozen.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auths">seize_auths</a>&lt;T&gt;(list: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>, addr: <b>address</b>): vector&lt;<a href="../rtd/object.md#rtd_object_ID">rtd::object::ID</a>&gt;
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auths">seize_auths</a>&lt;T&gt;(list: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>, addr: <b>address</b>): vector&lt;ID&gt; {
    df::get_fold!(
        &list.id,
        <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressKey">FrozenAddressKey</a>&lt;T&gt;(addr),
        vector[],
        |state: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressState">FrozenAddressState</a>| *state.<a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auths">seize_auths</a>.keys(),
    )
}
</code></pre>



</details>

<a name="rtd_coin_regulation_compliance_cap_allow_global_pause"></a>

## Function `compliance_cap_allow_global_pause`

Whether <code>cap</code> may globally pause <code>T</code>.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_compliance_cap_allow_global_pause">compliance_cap_allow_global_pause</a>&lt;T&gt;(cap: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">rtd::coin_regulation::ComplianceCap</a>&lt;T&gt;): bool
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_compliance_cap_allow_global_pause">compliance_cap_allow_global_pause</a>&lt;T&gt;(cap: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a>&lt;T&gt;): bool {
    cap.allow_global_pause
}
</code></pre>



</details>

<a name="rtd_coin_regulation_seize_auth_frozen_address"></a>

## Function `seize_auth_frozen_address`

The address <code>auth</code> authorizes seizing from.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auth_frozen_address">seize_auth_frozen_address</a>&lt;T&gt;(auth: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">rtd::coin_regulation::SeizeAuth</a>&lt;T&gt;): <b>address</b>
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auth_frozen_address">seize_auth_frozen_address</a>&lt;T&gt;(auth: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a>&lt;T&gt;): <b>address</b> {
    auth.frozen_address
}
</code></pre>



</details>

<a name="rtd_coin_regulation_seize_auth_frozen_epoch"></a>

## Function `seize_auth_frozen_epoch`

The epoch in which <code>frozen_address</code> was frozen. Seizing is only allowed in a later epoch.


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auth_frozen_epoch">seize_auth_frozen_epoch</a>&lt;T&gt;(auth: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">rtd::coin_regulation::SeizeAuth</a>&lt;T&gt;): u64
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b> <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auth_frozen_epoch">seize_auth_frozen_epoch</a>&lt;T&gt;(auth: &<a href="../rtd/coin_regulation.md#rtd_coin_regulation_SeizeAuth">SeizeAuth</a>&lt;T&gt;): u64 {
    auth.frozen_epoch
}
</code></pre>



</details>

<a name="rtd_coin_regulation_new_compliance_cap"></a>

## Function `new_compliance_cap`

A new <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a></code> for <code>T</code>, for a coin created through the coin registry.


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_new_compliance_cap">new_compliance_cap</a>&lt;T&gt;(allow_global_pause: bool, ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>): <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">rtd::coin_regulation::ComplianceCap</a>&lt;T&gt;
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_new_compliance_cap">new_compliance_cap</a>&lt;T&gt;(
    allow_global_pause: bool,
    ctx: &<b>mut</b> TxContext,
): <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a>&lt;T&gt; {
    <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a> { id: <a href="../rtd/object.md#rtd_object_new">object::new</a>(ctx), allow_global_pause }
}
</code></pre>



</details>

<a name="rtd_coin_regulation_migrate_from_deny_list"></a>

## Function `migrate_from_deny_list`

Replace <code>cap</code> with a <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a></code> that keeps its object ID, carrying over <code>T</code>'s legacy
next-epoch global pause and freezing each of <code>frozen_addresses</code> denied in the legacy next-epoch
list.


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_migrate_from_deny_list">migrate_from_deny_list</a>&lt;T&gt;(list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>, <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> <a href="../rtd/deny_list.md#rtd_deny_list_DenyList">rtd::deny_list::DenyList</a>, cap: <a href="../rtd/coin.md#rtd_coin_DenyCapV2">rtd::coin::DenyCapV2</a>&lt;T&gt;, frozen_addresses: vector&lt;<b>address</b>&gt;, ctx: &<a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>): <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">rtd::coin_regulation::ComplianceCap</a>&lt;T&gt;
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>public</b>(<a href="../rtd/package.md#rtd_package">package</a>) <b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_migrate_from_deny_list">migrate_from_deny_list</a>&lt;T&gt;(
    list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>,
    <a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>: &<b>mut</b> DenyList,
    cap: DenyCapV2&lt;T&gt;,
    frozen_addresses: vector&lt;<b>address</b>&gt;,
    ctx: &TxContext,
): <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a>&lt;T&gt; {
    <b>let</b> key = <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeKey">CoinTypeKey</a>&lt;T&gt;();
    <b>assert</b>!(!df::exists(&list.id, key), <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ECoinTypeStateExists">ECoinTypeStateExists</a>);
    <b>let</b> paused = <a href="../rtd/coin.md#rtd_coin_deny_list_v2_is_global_pause_enabled_next_epoch">coin::deny_list_v2_is_global_pause_enabled_next_epoch</a>&lt;T&gt;(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>);
    df::add(&<b>mut</b> list.id, key, <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeState">CoinTypeState</a> { paused, num_frozen_addresses: 0 });
    <b>let</b> (id, allow_global_pause) = <a href="../rtd/coin.md#rtd_coin_destroy_deny_cap_v2">coin::destroy_deny_cap_v2</a>(cap);
    <b>let</b> cap = <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ComplianceCap">ComplianceCap</a>&lt;T&gt; { id, allow_global_pause };
    frozen_addresses.do!(|addr| {
        <b>if</b> (
            <a href="../rtd/coin.md#rtd_coin_deny_list_v2_contains_next_epoch">coin::deny_list_v2_contains_next_epoch</a>&lt;T&gt;(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>, addr)
                && !list.<a href="../rtd/coin_regulation.md#rtd_coin_regulation_is_frozen">is_frozen</a>&lt;T&gt;(addr)
        ) list.<a href="../rtd/coin_regulation.md#rtd_coin_regulation_add_frozen_address">add_frozen_address</a>&lt;T&gt;(addr, UnfreezeLock::None, ctx)
    });
    <a href="../rtd/coin.md#rtd_coin_deny_list_v2_mark_migrated">coin::deny_list_v2_mark_migrated</a>&lt;T&gt;(<a href="../rtd/deny_list.md#rtd_deny_list">deny_list</a>);
    <a href="../rtd/event.md#rtd_event_emit">event::emit</a>(<a href="../rtd/coin_regulation.md#rtd_coin_regulation_DenyCapMigrated">DenyCapMigrated</a>&lt;T&gt; { cap: <a href="../rtd/object.md#rtd_object_id">object::id</a>(&cap) });
    cap
}
</code></pre>



</details>

<a name="rtd_coin_regulation_create"></a>

## Function `create`

Create and share the <code><a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a></code>. Only callable by genesis or change_epoch transactions.


<pre><code><b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_create">create</a>(ctx: &<a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_create">create</a>(ctx: &TxContext) {
    <b>assert</b>!(ctx.sender() == @0x0, <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ENotSystemAddress">ENotSystemAddress</a>);
    <a href="../rtd/transfer.md#rtd_transfer_share_object">transfer::share_object</a>(<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a> { id: <a href="../rtd/object.md#rtd_object_freeze_list">object::freeze_list</a>() });
}
</code></pre>



</details>

<a name="rtd_coin_regulation_add_frozen_address"></a>

## Function `add_frozen_address`

Freeze <code>addr</code> for <code>T</code> and count it in <code>T</code>'s state. Aborts if <code>addr</code> is already frozen.


<pre><code><b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_add_frozen_address">add_frozen_address</a>&lt;T&gt;(list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>, addr: <b>address</b>, unfreeze_lock: <a href="../rtd/coin_regulation.md#rtd_coin_regulation_UnfreezeLock">rtd::coin_regulation::UnfreezeLock</a>, ctx: &<a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_add_frozen_address">add_frozen_address</a>&lt;T&gt;(
    list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>,
    addr: <b>address</b>,
    unfreeze_lock: <a href="../rtd/coin_regulation.md#rtd_coin_regulation_UnfreezeLock">UnfreezeLock</a>,
    ctx: &TxContext,
) {
    <b>let</b> key = <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressKey">FrozenAddressKey</a>&lt;T&gt;(addr);
    <b>assert</b>!(!df::exists(&list.id, key), <a href="../rtd/coin_regulation.md#rtd_coin_regulation_EAlreadyFrozen">EAlreadyFrozen</a>);
    <b>let</b> state = list.<a href="../rtd/coin_regulation.md#rtd_coin_regulation_coin_type_state_mut_or_add">coin_type_state_mut_or_add</a>&lt;T&gt;();
    state.num_frozen_addresses = state.num_frozen_addresses + 1;
    df::add(
        &<b>mut</b> list.id,
        key,
        <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FrozenAddressState">FrozenAddressState</a> {
            <a href="../rtd/coin_regulation.md#rtd_coin_regulation_seize_auths">seize_auths</a>: <a href="../rtd/vec_set.md#rtd_vec_set_empty">vec_set::empty</a>(),
            frozen_epoch: ctx.epoch(),
            unfreeze_lock,
        },
    );
    <a href="../rtd/event.md#rtd_event_emit">event::emit</a>(<a href="../rtd/coin_regulation.md#rtd_coin_regulation_AddressFrozen">AddressFrozen</a>&lt;T&gt;(addr));
}
</code></pre>



</details>

<a name="rtd_coin_regulation_count_freeze"></a>

## Function `count_freeze`

Count a newly frozen address against this transaction's limit.


<pre><code><b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_count_freeze">count_freeze</a>(ctx: &<b>mut</b> <a href="../rtd/tx_context.md#rtd_tx_context_TxContext">rtd::tx_context::TxContext</a>)
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_count_freeze">count_freeze</a>(ctx: &<b>mut</b> TxContext) {
    <b>let</b> count = ctx
        .scratch_internal_remove_opt!&lt;<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeCountKey">FreezeCountKey</a>, u64&gt;(<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeCountKey">FreezeCountKey</a>())
        .destroy_with_default(0);
    <b>assert</b>!(count &lt; <a href="../rtd/coin_regulation.md#rtd_coin_regulation_MAX_FREEZES_PER_TRANSACTION">MAX_FREEZES_PER_TRANSACTION</a>, <a href="../rtd/coin_regulation.md#rtd_coin_regulation_ETooManyFreezes">ETooManyFreezes</a>);
    ctx.scratch_internal_add!(<a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeCountKey">FreezeCountKey</a>(), count + 1);
}
</code></pre>



</details>

<a name="rtd_coin_regulation_coin_type_state_mut_or_add"></a>

## Function `coin_type_state_mut_or_add`

The state of <code>T</code>, added if <code>T</code> has none.


<pre><code><b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_coin_type_state_mut_or_add">coin_type_state_mut_or_add</a>&lt;T&gt;(list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">rtd::coin_regulation::FreezeList</a>): &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeState">rtd::coin_regulation::CoinTypeState</a>
</code></pre>



<details>
<summary>Implementation</summary>


<pre><code><b>fun</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_coin_type_state_mut_or_add">coin_type_state_mut_or_add</a>&lt;T&gt;(list: &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_FreezeList">FreezeList</a>): &<b>mut</b> <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeState">CoinTypeState</a> {
    df::borrow_mut_or_add!(
        &<b>mut</b> list.id,
        <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeKey">CoinTypeKey</a>&lt;T&gt;(),
        <a href="../rtd/coin_regulation.md#rtd_coin_regulation_CoinTypeState">CoinTypeState</a> { paused: <b>false</b>, num_frozen_addresses: 0 },
    )
}
</code></pre>



</details>
