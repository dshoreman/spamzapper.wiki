As part of the removal process, a user's posts are either removed or retained. In the latter case, any records containing the `user_id` being removed should be updated to `1` - the anonymous user.


## Removing Posts

* Use `delete_posts` function from `includes/functions_admin.php`

```sql
SELECT topic_id, COUNT(post_id) AS total_posts
  FROM phpbb3_posts
 WHERE poster_id = $user_id
GROUP BY topic_id
```
```php
$topics = [];
foreach ($rows as $topic) {
  $topics[$topic->topic_id] = $topic->total_posts;
}

if (sizeof($topics)) {
  SELECT topic_id, topic_replies, topic_replies_real FROM phpbb3_topics
   WHERE topic_id IN ($topics)

  $del_topics = [];
  for ($results as $row) {
    if (max($row['topic_replies'], $row['topic_replies_real']) + 1 == $topics[$row['topic_id']]) {
      $del_topics[] = $row['topic_id'];
    }
  }

  if (sizeof($del_topics)) {
    DELETE FROM phpbb3_topics WHERE topic_id IN ($del_topics)
  }
}

delete_posts('poster_id', $user_id);
```


## Retaining Posts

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