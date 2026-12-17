---
id: box-quotes
title: Quotes for 5,000 corrugated boxes in New Jersey
owner: dana
input:
  category: corrugated boxes
  region: NJ
  shortlist_size: 3
  quantity: 5,000 units
# Done means quotes in hand, not requests sent: at least three, each a real
# reply in the mailbox from the supplier it names.
done_when:
  - { check: count, path: quotes, min: 3 }
  - { check: matches_source, path: quotes, source: mail, query: replies, key: from, sample: 1 }
metric: qualified quotes received within two weeks
max_turns: 8
runs_reviewed_by_owner: 3
propose_play_after: 3
---
No play for this: an agent plans the work, Dana approves the plan, and the
agent does it in turns. After three runs that met the goal, VALOR proposes
saving the approach as a play.
