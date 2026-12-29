# Missing accounts

Just connected and the account never appeared, with no role hint (e.g. an
Instagram profile not linked to a Page)? Hand over the `connect_account` card again and ask
the user to pick the profile's own login.

### The `hint` field is the diagnosis — read it sentence by sentence

`list_accounts` returns `accounts`, `next_cursor` and, whenever there is
something to diagnose, a `hint` — including on a full page of 25 rows with a
`next_cursor`. **Never say "you have no accounts" or "Porter cannot see that
account" while a hint is present.**

**The hint is ONE string that concatenates every diagnosis that applied.** Two
unrelated causes arrive glued into the same paragraph, so read each sentence on
its own and match it to its own fix below. Every sentence is scoped to ONE
authorization, never to the response: "… did not complete …, so the accounts
behind THAT authorization are missing — the accounts already listed above are
unaffected and usable" and "Re-authorization needed before MORE accounts can be
listed" both arrive next to rows you can use right now. **Answer with the rows
you got.** Sending the user through a consent flow they do not need, while
ignoring the accounts in the same response, is the failure this hint causes.
Only "so no accounts can be listed yet" — with no rows in `accounts` — means
there is nothing to work with.

**1. "N account row(s) were filtered out because they belong to a Porter
company where this user has no role."**

Those rows exist in Porter, but under **another Porter company**, and the
signed-in user holds no role there. The MCP only lists companies where the user
has a role. This is common in agencies: a teammate connected the account under
*their own* Porter company while everyone bills to one shared subscription — the
web app shows it, `list_accounts` will not.

What to do:

* Say exactly that: the account sits in another Porter company. It is not
  missing, not disconnected, and not a platform permissions problem.
* The fix is inside Porter: an admin grants the user a role in that company, or
  the account is re-connected under a company where the user already has one.
  Re-running `connect_account`, re-authorizing on Meta/Google, or retrying the
  call changes nothing.
* **Do not assume the filtered rows are the ones the user asked for.** Check the
  rows you DID get first — each carries `name`, `company_id`,
  `native_account_id` and `source_user_id`. Two traps: `source_user_email` is
  `null` on connected rows (the tool description promises it — do not rely on
  it), and `source_user_id` only sometimes ends in the connecting user's email;
  just as often it ends in a numeric platform id that names nobody.
  The same account name often exists under the user's own company too: search it
  with `list_accounts(query="<name>")` before escalating.
* The count in the hint is not the "Shared with me" count in the web app. The web
  app's owner filter is wider than Porter's role model, so the two disagree on
  purpose — a company *shared* with the user where they hold a role **is** listed
  here normally. Sharing and role are not the same thing.
* **The hint never names the company**, so you cannot look it up: say so, and
  have the user ask their team who connected that account (or open a support
  ticket) instead of implying you can resolve it from here.

**2. "Porter has no role assignments on file for this user …"** — no company
role at all, so nothing can be listed. Have them sign in at
app.portermetrics.com and finish onboarding (create or join a company).

**3. "Re-authorization needed … for: <slug>"** — the stored authorization is no
longer usable: `connect_account()` and give the user the
`authorization_url`.

**4. "Could not fetch the 3P-available accounts … (…)"** — partial result. The
`connected` rows are trustworthy, the `available` ones may be incomplete. Retry
once before reporting anything as missing.

### No hint and zero rows

Nothing is connected for that connector: offer `connect_account`.

`query` never widens the set — it only ranks what the user can already see, and
it **keeps near-misses on purpose**. Searching "Ferreyros" returns rows named
"Saronic Ferries" or "Torre Rosetta" with no empty-result signal, so do NOT read
"it returned rows" as "I found it": check `name` row by row and say "no account
by that name is visible to you" when none matches literally. Presenting the
top-ranked near-miss as the account is the failure mode this ranking creates.
