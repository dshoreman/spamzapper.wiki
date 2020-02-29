## Dev Notes

### Deleting a User

* Find user (or return)
```sql
SELECT * FROM phpbb3_users WHERE user_id = $user_id
```
* Remove reports issued by user
* Delete avatar
```php
// Seems AVATAR_UPLOAD is defined as 1
if ($user->user_avatar && $user->user_avatar_type == AVATAR_UPLOAD) {
  avatar_delete('user', $user);
}
```
* Update or remove posts by user
  * Update sets user's ID to `ANONYMOUS` (`1`) on existing posts
* Cleanup
```sql
DELETE FROM phpbb3_users WHERE user_id = $user_id
DELETE FROM phpbb3_user_group WHERE user_id = $user_id
DELETE FROM phpbb3_topics_watch WHERE user_id = $user_id
DELETE FROM phpbb3_forums_watch WHERE user_id = $user_id
DELETE FROM phpbb3_acl_users WHERE user_id = $user_id
DELETE FROM phpbb3_topics_track WHERE user_id = $user_id
DELETE FROM phpbb3_topics_posted WHERE user_id = $user_id
DELETE FROM phpbb3_forums_track WHERE user_id = $user_id
DELETE FROM phpbb3_profile_fields_data WHERE user_id = $user_id
DELETE FROM phpbb3_moderator_cache WHERE user_id = $user_id
DELETE FROM phpbb3_drafts WHERE user_id = $user_id
DELETE FROM phpbb3_bookmarks WHERE user_id = $user_id
DELETE FROM phpbb3_sessions_keys WHERE user_id = $user_id
```
```php
$cache->destroy('sql', MODERATOR_CACHE_TABLE);
```
```sql
DELETE FROM phpbb3_banlist WHERE ban_userid = $user_id
DELETE FROM phpbb3_sessions WHERE session_userid = $user_id
```
* Remove undelivered PMs
```sql
SELECT msg_id, user_id
  FROM phpbb3_privmsgs
 WHERE author_id = $user_id
   AND folder_id = PRIVMSGS_NO_BOX
```
```php
foreach ($msgs as $msg) {
  $undelivered_msg[] = $msg->msg_id;
  $undelivered_user[$msg->user_id][] = true;
}
```
```sql
if ($undelivered_msg) {
  DELETE FROM phpbb3_privmsgs WHERE msg_id IN ($undelivered_msg)
}
```
* More cleanup
```sql
DELETE FROM phpbb3_privmsgs_to WHERE author_id = $user_id AND folder_id = PRIVMSGS_NO_BOX
DELETE FROM phpbb3_privmsgs_to WHERE user_id = $user_id
UPDATE phpbb3_privmsgs_to SET author_id = ANONYMOUS WHERE author_id = $user_id
UPDATE phpbb3_privmsgs SET author_id = ANONYMOUS WHERE author_id = $user_id

foreach ($undelivered_user as $u => $a) {
  if ($u == $user_id) continue

  UPDATE phpbb3_users
    SET user_new_privmsg = user_new_privmsg - sizeof($a),
        user_unread_privmsg = user_unread_privmsg - sieof($a)
   WHERE user_id = $u
}
```

#### Retaining Posts

```sql
UPDATE phpbb3_forums
SET forum_last_poster_id = ANONYMOUS,
    forum_last_poster_name = '$post_username',
    forum_last_poster_colour = ''
 WHERE forum_last_poster_id = $user_id

UPDATE phpbb3_posts
   SET poster_id = ANONYMOUS, post_username = '$post_username'
 WHERE poster_id = $user_id

UPDATE phpbb3_posts SET post_edit_user = $user_id WHERE post_edit_user = $user_id

UPDATE phpbb3_topics
   SET topic_poster = ANONYMOUS,
       topic_first_poster_name = '$post_username',
       topic_first_poster_colour = ''
 WHERE topic_poster = $user_id

UPDATE phpbb3_topics
   SET topic_last_poster_id = ANONYMOUS,
       topic_last_poster_name = '$post_username'
       topic_last_poster_colour = ''
 WHERE topic_last_poster_id = $user_id

// Update post count for anonymous user
// if $user->user_posts
UPDATE phpbb3_users SET user_posts = user_posts + $user->user_posts WHERE user_id = ANONYMOUS
```