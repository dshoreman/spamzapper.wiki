## Checking Ban Status

### By Email

```php
function isEmailDomainBanned($domain)
{
	$bans = Banlist::where('ban_email', '*@' . $domain)
			->where('(ban_end = 0 OR ban_end > NOW())');

	return count($bans) > 0;
}
```

### By Any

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
			$type = 'ban_ip';

			break;
		case 'email':
			$type = 'ban_email';

			if (count($banlist) == 0) throw new NoEmailsDefinedException();

			foreach ($banlist as $email) {
				$email = trim($email);
				if (!preg_match('#^.*?@*|(([a-z0-9\-]+\.)+([a-z]{2,3}))$#i', $email)) continue;
				if (strlen($email) > 100) continue;

				if (!in_array(email, $founders)) {
					$bans[] = $email;
				}
			}

			break;
		default:
			throw new NoModeException();
	}

	// Check current bans to prevent duplicates
	$current_bans = select($type)->from('phpbb3_banlist')
					->where($type, '!=', $type == 'ban_userid' ? 0 : '')
					->where('ban_exclude', (int) $ban_exclude);

	if ($current_bans) {
		$cbans = [];

		foreach ($current_bans as $cb) {
			switch ($mode) {
				case 'user': $cbans[] = $cb->ban_userid; break;
				case 'ip': $cbans[] = $cb->>ban_ip; break;
				case 'email': $cbans[] = $cb->ban_email; break;
			}
		}

		$bans = array_unique(array_diff($bans, $cbans));
		unset($cbans);
	}

	if (!count($bans)) {
		return false;
	}

	$realbans = [];

	foreach ($bans as $cur) {
		$realbans[] = [
			$type => $cur,
			'ban_start' => (int) $current_time,
			'ban_end' => (int) $ban_end,
			'ban_exclude' => (int) $ban_exclude,
			'ban_reason' => (string) $ban_reason,
			'ban_give_reason' => (string) $ban_give_reason,
		];
	}

	insert($realbans)->into('phpbb3_banlist');

	if (!$ban_exclude) {
		if ($mode == 'user') {
			whereIn('session_user_id', $bans);
		} elseif ($mode == 'ip') 
			whereIn('session_ip', $bans);
		} elseif ($mode == 'email') {
			$bans_sql = [];
		
			foreach ($bans as $cur) {
				$bans_sql[] = (string) str_replace('*', '%', $cur);
			}
		
			$sql_in = [];
			$results = select('user_id')->from('phpbb3_users')
					->whereIn('user_email', $f);
		
			if ($results) {
				foreach ($results as $row) {
					$sql_in[] = $row['user_id'];
				}
				
				$sql_where = whereIn('session_user_id', $sql_in);
			}
		}

		if ($sql_where) {
			delete($sql_where)->from('phpbb3_sessions');
			
			if ($mode == 'user') {
				from('phpbbe_sessions_keys')
					->delete(in_array('*', $bans) ? '' : whereIn('user_id', $bans);
			}
		}
	}
	
	// Update log
	$log_entry = $ban_exclude ? 'LOG_BAN_EXCLUDE_' : 'LOG_BAN_';

	// Add to mod+admin logs
	add_log('admin', $log_entry . strtoupper($mode), $ban_reason, $ban_list_log);
	add_log('mod', 0, 0, $log_entry . strtoupper($mode), $ban_reason, $ban_list_log);

	return true;
}
```


## Removing a Ban

```php
function user_unban($mode, $ban)
{
	delete('ban_end != 0 AND ban_end < NOW()')->from('phpbb3_banlist');

	$ban = is_array($ban) ? $ban : [$ban];
	$unban = array_map('intval', $ban);

	if (count($unban)) {
		$q = $mode == 'user'
		? select('u.username AS unban_info')
			->from('phpbb3_users u, phpbb3_banlist b')
			->whereIn('b.ban_id', $unban)
			->where('u.user_id = b.ban_userid')
		: select(($mode == 'email' ? 'ban_email' : 'ban_ip') . ' AS unban_info')
			->from('phpbb3_banlist')
			->whereIn('ban_id', $unban);
		
		$unban_list = [];
		foreach ($results as $row) {
			$unban_list[] = $row['unban_info'];
		}

		delete(whereIn('ban_id', $unban_list))->from('phpbb3_banlist');

		add_log('admin', 'LOG_UNBAN_' . strtoupper($mode), implode(', ', $unban_list));
		add_log('mod', 0, 0, 'LOG_UNBAN_' . strtoupper($mode), implode(', ', $unban_list));
	}
}
```