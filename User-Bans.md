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


## Banning a User

```php
/**
* Add a ban or ban exclusion to the banlist. Bans either a user, an IP or an email address
*
* @param string $mode Type of ban. One of the following: user, ip, email
* @param mixed $ban Banned entity. Either string or array with usernames, ips or email addresses
* @param int $ban_len Ban length in minutes
* @param string $ban_len_other Ban length as a date (YYYY-MM-DD)
* @param boolean $ban_exclude Exclude these entities from banning?
* @param string $ban_reason String describing the reason for this ban
* @return boolean
*/
function user_ban($mode, $ban, $ban_len, $ban_len_other, $ban_exclude, $ban_reason, $ban_give_reason = '')
{
	delete('ban_end < '.time().' AND ban_end != 0')->from('phpbb3_banlist');

	$banlist = is_array($ban) ? $ban : array_unique(explode("\n", $ban));
	$banlist_log = implode(', ', $banlist);

	if ($ban_len) {
		if ($ban_len != -1 || !$ban_len_other) {
			$ban_end = max($current_time, $current_time + $ban_len * 60);
		} else if (isDateYYYY-MM-DDFormat($ban_other) {
			$ban_other = explode('-', $ban_len_other);
			$ban_end = max($current_time, gmmktime(0, 0, 0, (int) $ban_other[1], (int) $ban_other[2], (int) $ban_other[0]));
		} else {
			throw new InvalidBanLengthException();
		}
	} else {
		$ban_end = 0;
	}

	// Whitelist founders
	$founders = $founder_names = [];
	if (!$ban_exclude) {
		$found = select('user_id, user_email, username_clean')
				 ->from('phpbb3_users')->where('user_type = '.USER_FOUNDER);

		foreach ($found as $founder) {
			$founders[$founder->user_id] = $founder->user_email;
			$founder_names[$founder->user_id] = $founder->username_clean;
		}
	}

	$bans = [];

	switch ($mode) {
		case 'user':
			// Banning by username does not support wildcards
			$type = 'ban_userid';

			// Prevent banning self
			$usernames = [];
			foreach ($banlist as $username) {
				$username = trim($username);
				if ($username != '' && !in_array($username, $founder_names)) {
					$usernames[] = $username;
				}
			}

			if (!count($usernames)) throw new NoUserException();

			$whitelist = array_merge(array_keys($founders), [$user_id]);

			$ban_users = select('user_id')->from('phpbb3_users')
						->whereIn('username_clean', $usernames)
						->whereNotIn('user_id', $whitelist);

			if (!$ban_users) {
				throw new NoUserException();
			}

			foreach ($ban_users as $bu) {
				$bans[] = (int) $bu->user_id;
			}

			break;
		case 'ip':

			break;
		case 'email':

			break;
	}
}
```