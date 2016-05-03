## Status

* merged to master - 
* code complete - May 3, 2016
* development started - February 8, 2016

## History / Context

Customers and Basho product marketing have requested automated, background expiry of leveldb data.  These feature requests divide into two distinct categories:  defining object expiry and managing the expired data.  The two feature categories are independent, and different customers have requested a different mix of the two.

This branch contains only the most basic expiry feature infrastructure.  Future branches will contain the more Riak centric features based upon the requests.  Not all of the branches will be open sourced.  The non-open source branches, or portions of branches, will exist in the private basho/leveldb_ee repository ("ee" for enterprise edition).

At the time of this writing, portions of the basic infrastructure are not open sourced.  That is likely to change.  So the discussion here assumes all basic expiry code currently in two repositories will end up within the single, basho/leveldb open source repository.

### Branch features

Global expiry, a.k.a. Time To Live (TTL) expiry:  leveldb tracks the last write/update of a key.  This last write date is then compared to the m_ExpiryMinutes option setting.  If the key's last write time is older than m_ExpiryMinutes, leveldb will treat the key as if deleted.  leveldb's delete treatment is immediate for user requests for the key.  leveldb's physical removal of the key and its value from the .sst table files will occur some time later as part of leveldb's normal compaction processing.

Explicit expiry:  leveldb tracks an explicit expiry timestamp provide by the user.  leveldb treats the key as deleted once the timestamp is current.  Again, leveldb physically removes the key and its value some time later during normal compaction processing.

Whole file expiry:  The setting m_WholeFileExpiry enables leveldb to quickly erase entire .sst table files instead of executing a key by key compaction processing when all keys in the .sst table file expire.  _Note:_  Data that exists prior to expiry being enabled is assumed to be as old as the oldest tracked expiry key in the file.  If no key in a file contains an expiry time, the oldest tracked key in the database is used as a proxy for age of the file. 

### Expiry usage

Expiry is a modular component to leveldb.  This is to allow Basho to provide different feature sets between its open source and enterprise edition products.  The leveldb::Options object contains pointer to the default leveldb::Expiry object.  The options controlling expiry are within the leveldb::Options->leveldb::Expiry object.  The options are:

<table>
<tr><th>Option</th><th>Usage</th></tr>
<tr><td>m_ExpiryEnabled</td>
<td><b>true</b>:  enable expiry features, <br><b>false</b>:  disable expiry (which will cause expired keys that leveldb has not physically removed via compaction to appear again)</td></tr>
<tr><td>m_ExpiryMinutes</td>
<td><b>zero</b>:  no expiry based upon key age<br><b>number</b>: minutes after a key is last written that it expires (logically deletes)</td></tr>
<tr><td>m_WholeFileExpiry</td><td><b>false</b>:  expired keys only removed via normal leveldb compaction <i>(keys existing prior to m_ExpiryMinutes being set are not removed)</i><br>
<b>true</b>:  entire .sst table files deleted without key by key scan <i>(keys existing prior to m_ExpiryMinutes being set assumed to be expired)</i>
</table>

Also, one option within leveldb::Options overrules all expiry settings:

<table>
<tr><th>Option</th><th>Usage</th></tr>
<tr><td>is_internal_db</td><td><b>true:</b> all expiry options disabled<br>
<b>false:</b> expiry options function as described</td></tr>
</table>

is_internal_db is a Riak specific option.  Riak sets it true to mark leveldb databases that contain Riak's internal data.  Riak's internal databases must be independent of end user expiry settings.

### Design concept

Basho's expiry feature is a subtle enhancement to Google's original delete mechanism within leveldb.  Therefore it is helpful to first detail how Google's original delete mechanism functions.

The user passes leveldb a key and value for object for every object written into leveldb.  leveldb wraps the user's key with internal metadata, creating an "internal key".  leveldb formats the internal key as follows:

* user's key
* leveldb key sequence number
* leveldb key type byte

leveldb combines the sequence number and type byte into one 8 byte value directly following the key.  This allows leveldb to only have to track the size of the entire internal key.  The size of the user's key is implied by simple math:  internal key size minus 8 bytes.

Google's implementation only defines two types for the type byte:  Value and Delete.  An object that has a valid key and value is a Value type.  An object that the user deleted, has only the user's key and is a Delete type.  "Tombstone" is the common term used to describe a deleted object.

leveldb writes every update to a given user's key into the database (a Riak vnode), whether the update be a Value or a Delete.  leveldb considers only the the most recent update to key when returning the key's value to the user via a Get operation or iterator operation.  leveldb's compaction cycles gradually remove older updates (versions) of the same key.  If the most recent update is a "tombstone", the tombstone stays in the database until it gradually reaches the highest level within leveldb's .sst table files.  Only then may leveldb remove the tombstone without concern for an older update becoming available to Get and iterate operations.

Basho's expiry code makes the Value versus Delete distinction dynamic.  The type byte has two additional definitions:  WriteTime and ExplicitExpiry.  Get and iterator operations now look at the most recent update to a key and make the following decisions dynamically:

<table>
<tr><th>type byte</th><th>Get operation</th><th>iterator operation</th></tr>
<tr><td>Value</td><td>object's value</td><td>object's value</td></tr>
<tr><td>Delete</td><td>Not Found error</td><td>key skipped</td></tr>
<tr><td>WriteTime</td>
      <td>now &lt; (expiry date + expiry_minutes)<br>object's value<br>else Not Found error</td>
      <td>now &lt; (expiry date + expiry_minutes)<br>object's value<br>else key skipped</td></tr>
<tr><td>ExplicitExpiry</td>
      <td>now &lt; expiry date<br>object's value<br>else Not Found error</td>
      <td>now &lt; expiry date<br>object's value<br>else key skipped</td></tr>
</table>

Basho's expiry code therefore needs an expiry date value as part of the key.  The expiry date value is only present when the type byte is WriteTime or ExplicitExpiry.  The resulting leveldb internal key is therefore:

* user's key
* leveldb key sequence number
* maybe an 8 byte expiry date value
* leveldb key type byte

## Branch Description

### db/db_impl.cc / db/db_impl.h