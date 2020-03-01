## Checking Ban Status

```php
// funcdef: check_ban($user_id = false, $user_ips = false, $user_email = false, $return = false)
$bans = select(['ban_ip', 'ban_userid', 'ban_email', 'ban_exclude', 'ban_give_reason', 'ban_end'])->from('phpbb3_banlist');

if ($user_email === false) $bans->where("ban_email = ''");
if ($user_ips === false) $bans->where("(ban_ip = 0 OR ban_exclude = 1)");

if ($user_id === false) $bans->where("(ban_userid = 0 OR ban_exclude = 1)");
else {
  $cache_ttl = ($user_id == ANONYMOUS) ? 3600 : 0;
  $sql = '';
  if ($user_email !== false) $sql .= " OR ban_email != ''";
  if ($user_ips !== false) $sql .= " OR ban_ip != ''";

  if ($sql != '') $bans->where("(ban_userid = {$user_id} {$sql})");
}

foreach ($bans as $ban) {
  if ($ban->ban_end && $ban->ban_end < time()) continue;

  $ipban = false;
  if (!empty($user_ips)) {
    if (!is_array($user_ips)) $user_ips = [$user_ips];

    foreach ($user_ips as $user_ip) {
      $match = preg_match('#^' . str_replace('\*', '.*?', preg_quote($ban->ban_ip, '#')) . '$#i', $user_ip);
      if ($match) {
        $ipban = true;
        break;
      }
    }
  }

  if ((!empty($ban->ban_userid) && intval($ban->ban_userid == $user_id) || $ipban || (
    !empty(ban->ban_email) && preg_match('#^' . str_replace('\*', '.*?', preg_quote($ban->ban_email, '#')) . '$#i', $user_email)
  )) {
    if (!empty($ban->ban_exclude)) {
      $banned = false;
      break;
    }

    // Don't return in case a later ban excludes
    $banned = true;
    $realban = $ban;
    $ban_triggered_by = (!empty($ban->ban_userid) && intval($ban->ban_userid) == $user_id)
                      ? 'user' : ($ipban ? 'ip' : 'email');
  }
}

if (!$banned) return false;

$ban = (object) [
  'data' => $realban,
  'type' => $realban->ban_end ? 'temporary' : 'permanent',
  'ends' => $realban->ban_end ? format_date($realban->ban_end) : 'never',
  'trig' => $ban_triggered_by,
];
```